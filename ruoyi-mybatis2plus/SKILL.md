---
name: ruoyi-mybatis2plus
description: Migrate RuoYi/RuoYi-Vue/RuoYi-Vue-Plus-style Java projects from MyBatis XML mapper usage to MyBatis-Plus. Use when a user asks to upgrade, replace, refactor, or standardize MyBatis in a 若依/RuoYi architecture project, including dependency changes, mapper/service conversion, CRUD refactors, pagination, tenant/data-scope concerns, XML cleanup, generator templates, and migration verification.
---

# RuoYi MyBatis-Plus Migration

## Overview

Use this skill to convert a RuoYi-family project from conventional MyBatis patterns to MyBatis-Plus while preserving RuoYi conventions, module boundaries, permissions, data scopes, and existing SQL behavior.

Default to incremental migration. Keep custom XML SQL where it is complex or business-critical, and move simple CRUD/list/get/delete operations to MyBatis-Plus wrappers and built-in mapper/service methods.

## Workflow

1. Inspect the project flavor and current persistence stack.
   - Check parent `pom.xml`, module `pom.xml` files, `ruoyi-framework`, `ruoyi-common`, `ruoyi-generator`, and any `mybatis-config.xml` or `application*.yml` mapper configuration.
   - Identify whether the project is classic RuoYi, RuoYi-Vue, RuoYi-Cloud, or a derivative.

2. Read the detailed migration guide when implementation is needed: [references/migration-guide.md](references/migration-guide.md).

3. Make scoped edits in this order:
   - Dependencies and configuration.
   - Entity annotations and base fields.
   - Mapper interfaces.
   - Service interfaces and implementations.
   - Controller/page-query call sites.
   - XML mapper cleanup only after behavior is covered.
   - Generator template updates if the project uses generated modules.

4. Preserve RuoYi-specific behavior.
   - Keep `@DataScope`, `@Log`, `@PreAuthorize`, Shiro/Spring Security annotations, `BaseController.startPage()`, `AjaxResult`, `TableDataInfo`, `BaseEntity`, `TreeEntity`, `Excel`, and validation annotations unless there is a clear reason to change them.
   - Do not remove hand-written SQL for data permissions, tree recursion, joins, exports, reports, or vendor-specific SQL without proving equivalent behavior.

5. Validate with the migration checklist: [references/checklist.md](references/checklist.md).

## Implementation Rules

- Prefer MyBatis-Plus `BaseMapper<T>`, `IService<T>`, `ServiceImpl<M,T>`, `LambdaQueryWrapper`, `LambdaUpdateWrapper`, `QueryWrapper`, and `Wrappers.lambdaQuery()` over handwritten CRUD SQL.
- Prefer lambda wrappers for column-safe conditions. Use string column names only for dynamic columns that cannot be expressed with method references.
- Keep XML mapper files for joins, reports, batch operations, data-scope SQL fragments, and custom result maps.
- Use `@TableName`, `@TableId`, `@TableField`, `@TableLogic`, and `@Version` only where the schema and behavior require them.
- Confirm primary-key strategy before setting `IdType`. RuoYi tables often use auto-increment numeric IDs; do not blindly switch to `ASSIGN_ID`.
- Preserve pagination semantics. If existing controllers use `startPage()` plus XML list methods, either keep that pattern or deliberately introduce the MyBatis-Plus pagination interceptor and verify page totals.
- Avoid broad refactors unrelated to persistence migration.

## Common User Requests

- "把这个若依项目的 MyBatis 改成 MyBatis-Plus"
- "RuoYi-Vue 项目升级 MyBatis-Plus，并保留现有 XML 复杂 SQL"
- "把 mapper/service/controller 的 CRUD 改成 MyBatis-Plus 写法"
- "更新若依代码生成模板，让新模块直接生成 MyBatis-Plus 代码"
