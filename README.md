# ruoyi-mybatis2plus

Codex skill for migrating RuoYi architecture projects from MyBatis to MyBatis-Plus.

This skill captures a repeatable migration workflow for RuoYi, RuoYi-Vue, RuoYi-Cloud, and derivative Java projects. It helps Codex handle dependency changes, mapper/service conversion, CRUD refactors, XML preservation, pagination behavior, generator templates, and migration checks.

## What This Repository Contains

```text
ruoyi-mybatis2plus/
  SKILL.md
  agents/
    openai.yaml
  references/
    checklist.md
    migration-guide.md
```

The installable Codex skill is the inner `ruoyi-mybatis2plus/` directory.

## Install In Codex

Install the inner `ruoyi-mybatis2plus` folder into your Codex skills directory:

```text
~/.codex/skills/ruoyi-mybatis2plus
```

On Windows, this is usually:

```text
C:\Users\<YourUser>\.codex\skills\ruoyi-mybatis2plus
```

### Windows PowerShell

```powershell
git clone https://github.com/system1190-coder/ruoyi-mybatis2plus.git
$SkillDir = "$env:USERPROFILE\.codex\skills\ruoyi-mybatis2plus"
New-Item -ItemType Directory -Force $SkillDir | Out-Null
Copy-Item -Recurse -Force ".\ruoyi-mybatis2plus\ruoyi-mybatis2plus\*" $SkillDir
```

### macOS / Linux

```bash
git clone https://github.com/system1190-coder/ruoyi-mybatis2plus.git
mkdir -p ~/.codex/skills/ruoyi-mybatis2plus
cp -R ./ruoyi-mybatis2plus/ruoyi-mybatis2plus/. ~/.codex/skills/ruoyi-mybatis2plus
```

After copying, restart Codex or start a new Codex conversation so the skill can be discovered.

## Verify Installation

Check that this file exists:

```text
~/.codex/skills/ruoyi-mybatis2plus/SKILL.md
```

Then ask Codex:

```text
Use $ruoyi-mybatis2plus to migrate this RuoYi project from MyBatis to MyBatis-Plus.
```

If the skill is installed correctly, Codex will load the migration workflow and reference documents.

## Usage Examples

```text
Use $ruoyi-mybatis2plus to migrate this RuoYi-Vue project to MyBatis-Plus.
```

```text
Use $ruoyi-mybatis2plus to update this RuoYi generator template so new modules use MyBatis-Plus.
```

```text
Use $ruoyi-mybatis2plus to review this migration and check whether any XML mapper behavior was lost.
```

## Notes

- Keep complex XML SQL when it contains joins, data-scope fragments, reports, tree queries, vendor-specific SQL, or custom result maps.
- Prefer incremental migration over rewriting the entire persistence layer at once.
- Preserve RuoYi conventions such as `startPage()`, `getDataTable()`, `AjaxResult`, permissions, logging, and data-scope behavior unless the project deliberately changes them.
