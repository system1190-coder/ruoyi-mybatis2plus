# RuoYi MyBatis-Plus Migration Guide

## 1. Inspect First

Collect these facts before editing:

- Project flavor: classic RuoYi, RuoYi-Vue, RuoYi-Cloud, or derivative.
- Spring Boot version and dependency management style.
- Current MyBatis dependencies: `mybatis-spring-boot-starter`, `mybatis`, `mybatis-spring`, PageHelper, Druid, dynamic datasource, custom plugins.
- Mapper XML locations and aliases in `application.yml` or `application-druid.yml`.
- Entity base classes: usually `BaseEntity`, sometimes `TreeEntity`.
- Existing logical-delete, optimistic-lock, tenant, data-scope, and fill-field conventions.

Use repository search for:

```text
org.apache.ibatis.annotations.Mapper
tk.mybatis
mybatis.mapper-locations
SqlSessionFactory
MapperScan
BaseMapper
IService
ServiceImpl
startPage()
select.*ById
insert.*(
update.*(
delete.*ByIds
```

## 2. Dependencies

Replace plain MyBatis starter with the MyBatis-Plus starter that matches the Spring Boot generation.

Typical Spring Boot 2.x:

```xml
<dependency>
    <groupId>com.baomidou</groupId>
    <artifactId>mybatis-plus-boot-starter</artifactId>
    <version>${mybatis-plus.version}</version>
</dependency>
```

For Spring Boot 3.x projects, use the MyBatis-Plus Spring Boot 3 starter if the project already uses Jakarta/Spring Boot 3 APIs.

Keep PageHelper if the project still relies on RuoYi `BaseController.startPage()`. Do not add the MyBatis-Plus pagination interceptor at the same time unless the code is changed to use MyBatis-Plus pagination APIs and duplicate pagination has been ruled out.

## 3. Configuration

Keep existing mapper XML locations when custom XML remains:

```yaml
mybatis-plus:
  type-aliases-package: com.ruoyi.**.domain
  mapper-locations: classpath*:mapper/**/*Mapper.xml
  configuration:
    map-underscore-to-camel-case: true
```

If the original project used `mybatis:` keys, move compatible settings under `mybatis-plus:`. Preserve custom `config-location`, type handlers, enum handlers, and mapper locations.

If a configuration class creates `SqlSessionFactory`, update it to `MybatisSqlSessionFactoryBean` from MyBatis-Plus and copy existing plugins, aliases, handlers, global config, and mapper locations.

## 4. Entities

Annotate only what is needed:

```java
@TableName("sys_user")
public class SysUser extends BaseEntity {
    @TableId(value = "user_id", type = IdType.AUTO)
    private Long userId;

    @TableField("user_name")
    private String userName;
}
```

Rules:

- Add `@TableName` when table naming is not trivially inferred.
- Add `@TableId` for every entity used with `BaseMapper` CRUD.
- Use `IdType.AUTO` for auto-increment IDs. Use `INPUT` for externally assigned IDs. Use `ASSIGN_ID` only if that is already the project convention.
- Mark non-table fields with `@TableField(exist = false)`, especially query helper fields inherited or added for UI filters.
- For `BaseEntity.params`, `searchValue`, `createBy`, `createTime`, `updateBy`, `updateTime`, verify whether the columns exist on each table before using auto-fill.

## 5. Mapper Interfaces

Convert simple mapper interfaces:

```java
public interface SysConfigMapper extends BaseMapper<SysConfig> {
}
```

Keep custom methods where SQL remains in XML:

```java
public interface SysUserMapper extends BaseMapper<SysUser> {
    List<SysUser> selectAllocatedList(SysUser user);
    List<SysUser> selectUnallocatedList(SysUser user);
}
```

Remove XML CRUD statements only after all callers are migrated or the equivalent MyBatis-Plus method is proven.

## 6. Services

Convert service interfaces:

```java
public interface ISysConfigService extends IService<SysConfig> {
    String selectConfigByKey(String configKey);
}
```

Convert implementations:

```java
@Service
public class SysConfigServiceImpl
        extends ServiceImpl<SysConfigMapper, SysConfig>
        implements ISysConfigService {
}
```

Inside services:

- Replace `mapper.selectXxxById(id)` with `getById(id)` or `baseMapper.selectById(id)`.
- Replace simple `insertXxx(entity)` with `save(entity)`.
- Replace simple `updateXxx(entity)` with `updateById(entity)`.
- Replace simple `deleteXxxByIds(ids)` with `removeByIds(Arrays.asList(ids))` when input conversion is safe.
- Keep service methods that perform validation, cache refresh, password handling, role/dept joins, config refresh, or transactional multi-table updates.

## 7. Query Wrapper Patterns

Prefer lambda wrappers:

```java
LambdaQueryWrapper<SysConfig> query = Wrappers.lambdaQuery(SysConfig.class)
    .eq(StringUtils.isNotBlank(config.getConfigName()), SysConfig::getConfigName, config.getConfigName())
    .eq(StringUtils.isNotBlank(config.getConfigType()), SysConfig::getConfigType, config.getConfigType())
    .like(StringUtils.isNotBlank(config.getConfigKey()), SysConfig::getConfigKey, config.getConfigKey())
    .orderByAsc(SysConfig::getConfigId);
return list(query);
```

For date-range params from RuoYi `BaseEntity.params`:

```java
Map<String, Object> params = entity.getParams();
query.ge(params.get("beginTime") != null, Entity::getCreateTime, params.get("beginTime"));
query.le(params.get("endTime") != null, Entity::getCreateTime, params.get("endTime"));
```

Use `QueryWrapper` with string columns only when columns are dynamic, joined aliases are involved, or lambda references cannot express the query.

## 8. Controllers and Pagination

Classic RuoYi controllers often do:

```java
startPage();
List<Entity> list = service.selectEntityList(entity);
return getDataTable(list);
```

This can remain valid if the service method still returns a `List` and PageHelper is retained. When converting to wrappers, keep the method signature and return type to reduce controller churn.

Only switch to `Page<T>` and MyBatis-Plus pagination when the project is consistently migrated and the pagination interceptor is configured.

## 9. XML Cleanup

Safe to remove XML statements when all are true:

- The method is simple CRUD by primary key or single-table condition.
- Equivalent wrapper or built-in method exists.
- No custom result map, SQL fragment, join, permission condition, dynamic table, database function, or order expression is involved.
- Tests or manual checks confirm the generated SQL returns the same shape.

Keep XML for:

- `@DataScope` SQL fragments and aliases.
- Multi-table joins and allocation/unallocation user-role queries.
- Tree queries and recursive behavior.
- Export/report SQL.
- Vendor-specific functions.
- Custom `ResultMap` mappings.

## 10. Generator Templates

If `ruoyi-generator` is present, update templates after manual migration patterns are stable.

Typical changes:

- Mapper template extends `BaseMapper<${ClassName}>`.
- Service template extends `IService<${ClassName}>` or keeps custom method signatures and adds wrappers.
- Service implementation extends `ServiceImpl<${ClassName}Mapper, ${ClassName}>`.
- Entity template adds `@TableName` and `@TableId`.
- XML template emits only custom SQL, or is omitted for simple CRUD modules.
- Generated imports include MyBatis-Plus annotations and service classes.

Regenerate or create one sample module to verify templates compile.

## 11. Verification

At minimum, verify:

- Project compiles.
- Application starts and mapper scanning succeeds.
- CRUD pages list/create/update/delete records.
- Pagination totals remain correct.
- Export endpoints still work.
- Login, permissions, roles, dept data scope, dict/config cache behavior, and scheduled jobs still work if touched.
- SQL logs do not show duplicate pagination or missing table/column aliases.
