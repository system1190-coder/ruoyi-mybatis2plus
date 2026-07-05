# Migration Checklist

## Before Editing

- Identify RuoYi flavor and Spring Boot version.
- Locate parent and module dependency management.
- Locate mapper scan configuration and XML mapper paths.
- Inventory mapper methods and XML statements.
- Mark custom SQL that must be preserved.

## Dependencies and Configuration

- Replace MyBatis starter with compatible MyBatis-Plus starter.
- Keep PageHelper if using RuoYi `startPage()`.
- Move `mybatis:` settings to `mybatis-plus:` when appropriate.
- Preserve aliases, type handlers, enum handlers, plugins, and XML mapper locations.
- Use `MybatisSqlSessionFactoryBean` if the project has a custom SQL session factory.

## Entity Layer

- Add `@TableName` for mapped tables.
- Add correct `@TableId` and `IdType`.
- Add `@TableField(exist = false)` for query-only/UI-only fields.
- Verify inherited base fields exist before using insert/update fill.
- Add logical delete or optimistic lock annotations only when schema supports them.

## Mapper Layer

- Extend `BaseMapper<Entity>`.
- Keep custom mapper methods needed by XML.
- Remove unused CRUD methods from interfaces after caller migration.
- Delete XML CRUD statements only after verification.

## Service Layer

- Extend `IService<Entity>` where it fits the local style.
- Extend `ServiceImpl<Mapper, Entity>` in implementations.
- Replace simple CRUD with `save`, `saveBatch`, `getById`, `list`, `updateById`, `removeById`, `removeByIds`.
- Preserve business methods, cache refresh, validation, transactions, and cross-table writes.
- Use lambda wrappers for list/query/update conditions.

## Controller and API Layer

- Preserve `startPage()` and `getDataTable()` unless intentionally migrating pagination.
- Preserve `AjaxResult`, `TableDataInfo`, permissions, logging, validation, and export behavior.
- Confirm ID array/string conversion before using `removeByIds`.

## Generator

- Update generator templates only after the manual pattern is proven.
- Generate one sample module and compile it.
- Ensure generated XML is omitted or reduced only when no custom SQL is required.

## Regression Checks

- Compile all modules.
- Run existing unit/integration tests if present.
- Start the application.
- Test at least one migrated CRUD page.
- Test pagination totals.
- Test export/import if migrated module exposes them.
- Test role/dept/data-scope paths if related SQL changed.
- Search for stale imports, unused XML IDs, and missing mapper methods.
