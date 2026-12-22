---
title: "Skills Meet Osquery: Introducing Osquery-helper"
description: "Introduction to osquery-helper, an AI agent skill for writing, validating, and troubleshooting osquery queries"
date: 2026-02-02
tags:
  - InTheCyber
  - AI
  - Open Source
externalUrl: "https://posts.inthecyber.com/skills-meet-osquery-introducing-osquery-helper-0390e6c3755e"
---

Skills are folders of instructions, scripts, and resources that agents like Claude load dynamically to improve performance on specialized tasks. Skills teach agents how to complete specific tasks in a repeatable way.

After trying several skills from the [**awesome-dfir-skills**](<https://github.com/tsale/awesome-dfir-skills/tree/main>) project, created by [Kostas](<https://x.com/Kostastsale>) and [Thomas Roccia](<https://x.com/fr0gger_>) with contributions from other members of the DFIR Community, I was really impressed by the capabilities and simplicity that each skill had. So I decided to build my first skill.

I named my skill **osquery-helper**. For anyone unfamiliar with **osquery**, it is an open-source tool that enables operating systems to be queried like a database. It’s widely used in **threat detection** and **DFIR**, but in my opinion it comes with a steep learning curve — especially for junior analysts.

As of **osquery 5.21.0**, the schema includes **283 tables**, each containing many columns. Memorizing the schema isn’t just hard — it’s practically impossible.

**Introducing osquery-helper**

The purpose of this skill is to help users with all aspects of osquery query work:

- **Write queries** from scratch based on investigation goals
- **Validate queries** the user has written against the schema
- **Troubleshoot queries** that aren’t working as expected
- **Suggest improvements** for performance and accuracy

All work is grounded in the tables and columns defined in the provided schema files.

In addition to supporting the **standard osquery schema**, the skill also works with **custom schemas**, such as the additional tables introduced by many EDR vendors that integrate osquery.

## How does osquery-helper work?

Osquery-helper is designed to run efficiently on both lightweight and advanced models.

1. **Identify EDR Platform**

The skill determines which **osquery schema file** to load by inspecting the contents of the `resources/` folder inside the skill.

Schema files are named using the following convention:

`<platform>_osquery_schema.spec`

Examples:

- `standard_osquery_schema.spec` → baseline “vanilla” osquery schema (**default** when no platform is specified)
- `bitdefender_osquery_schema.spec` → schema containing EDR-specific custom tables/columns (Bitdefender example)

2\. **Determine Schema Format**

The skill supports multiple schema formats and automatically detects which one is in use. In particular, it checks whether the schema expresses platform compatibility using:

- a `platforms([...])` field
- `#platform` markers placed before table definitions

The standard osquery schema does not include an explicit `platforms([...])` field (unlike schemas from some EDR vendors I tested). For this reason, I introduced a `#platform` marker convention in the standard schema file, placed directly above each relevant table definition.

The skill detects and parses both formats, and the logic can be easily extended to support additional custom schema structures. The script to convert all the osquery .table files into one .spec file is available on Github.

**3. Understand the Request**

The skill understands if the task is:

- writing new query?
- Validating?
- Troubleshooting?
- What data is needed?

**4. Search and Extract Schema**

It uses grep and awk to find tables, extract definitions, verify columns and OS compatibility.

**5. Write, Validate, or Fix**

It uses only verified tables/columns. Add WHERE clauses and LIMIT for performance.

**6. Deliver Response**

It includes:

- **EDR platform/schema used**
- **Schema lookups performed**
- **The query** with syntax highlighting
- **Explanation** of what it does or what was wrong
- **Assumptions** (platform, OS, environment)
- **Limitations** (missing tables/columns, OS restrictions, performance concerns)

## Examples

Testing of osquery-helper was performed using Claude Code and Claude.ai.

### Write queries from scratch based on investigation goals

```
Write an osquery query to find suspicious processes whose command line contains '.DownloadString(', '.DownloadFile(', 'Invoke-WebRequest ','iwr ', 'Invoke-RestMethod ', 'irm ' (make it case insensitive)
```

Given the prompt above, the skill returns the schema used, what it does, the platform support and some additional notes.

The `processes` table has a `cmdline` column which contains the complete command line arguments. Now I can write the query:

```sql
SELECT
    pid,
    name,
    path,
    cmdline,
    uid,
    parent,
    start_time
FROM processes
WHERE
    LOWER(cmdline) LIKE '%.downloadstring(%'
    OR LOWER(cmdline) LIKE '%.downloadfile(%'
    OR LOWER(cmdline) LIKE '%invoke-webrequest %'
    OR LOWER(cmdline) LIKE '%iwr %'
    OR LOWER(cmdline) LIKE '%invoke-restmethod %'
    OR LOWER(cmdline) LIKE '%irm %';
```

**Schema used:** `standard_osquery_schema.spec` (cross-platform)

**What this query does:**

- Searches all running processes for PowerShell download cradle patterns commonly used in malicious scripts
- Uses `LOWER()` on the `cmdline` column to make matching case-insensitive
- Returns process details including PID, name, path, full command line, user ID, parent process, and start time

**Patterns detected:**

| Pattern | Technique |
| --- | --- |
| `.DownloadString(` | PowerShell WebClient method to download and execute code in memory |
| `.DownloadFile(` | PowerShell WebClient method to download files to disk |
| `Invoke-WebRequest` / `iwr` | PowerShell cmdlet for HTTP requests |
| `Invoke-RestMethod` / `irm` | PowerShell cmdlet for REST API calls |

**Limitations:**

- Only detects currently running processes; use process event tables for historical analysis
- Encoded or obfuscated commands may evade detection (e.g., base64-encoded PowerShell)

### Validate queries the user has written against the schema

```
Validate this osquery query: select * from windows_events where eventid=4104
```

Your query is **valid** with one recommendation.

**Validation Results**

| Check | Status |
| --- | --- |
| Table exists | ✅ `windows_events` exists |
| Platform | ✅ Windows only (`#windows`) |
| Column `eventid` | ✅ Exists (INTEGER type) |
| Syntax | ✅ Correct |

**Performance Recommendation**

Your query will work, but **you should add a** `source` **filter** for better performance. The `windows_events` table is an event subscriber table that can generate a lot of data.

**Your query:**

```sql
SELECT * FROM windows_events WHERE eventid=4104
```

**Recommended query:**

```sql
SELECT * FROM windows_events WHERE eventid=4104 AND source='Microsoft-Windows-PowerShell/Operational'
```

Event ID 4104 is PowerShell script block logging, which comes from the `Microsoft-Windows-PowerShell/Operational` channel. Adding the `source` filter narrows the scope significantly.

Also consider selecting specific columns instead of `SELECT *` if you only need certain fields:

```sql
SELECT datetime, computer_name, provider_name, data
FROM windows_events
WHERE eventid=4104 AND source='Microsoft-Windows-PowerShell/Operational'
```

**Available columns:** `time`, `datetime`, `source`, `provider_name`, `provider_guid`, `computer_name`, `eventid`, `task`, `level`, `keywords`, `data`

### Troubleshoot queries that aren’t working as expected

```
My osquery query fails with "no such column: lp.process_name": SELECT lp.port, lp.process_name FROM listening_ports lp; Fix it.
```

Given the prompt above, the skill shows the mistake in the query and provides a correct version of it.

<figure>
<a href="/img/skills-meet-osquery-introducing-osquery-helper/03.webp"><img eleventy:ignore src="/img/skills-meet-osquery-introducing-osquery-helper/03.webp" alt="Osquery helper correcting a query by joining listening_ports with processes." width="559" height="196" loading="lazy" decoding="async"></a>
</figure>

### Suggest improvements for performance and accuracy

```
Validate and improve: SELECT * FROM processes;
```

Given the prompt above, the skill highlighted some performance issues and gave a list of improved queries for an analyst to follow together with the list available columns in the `processes `table schema

**Validation Results**

**Schema:** Standard osquery<br>
**Table:** `processes` ✅ exists (cross-platform)

**Issues Found**

| Issue | Severity | Description |
| --- | --- | --- |
| `SELECT *` | ⚠️ Performance | Retrieves all 26+ columns when you likely need fewer |
| No `WHERE` clause | ⚠️ Performance | Scans all running processes without filtering |
| No `LIMIT` | ⚠️ Performance | Returns unbounded results |

The query is **syntactically valid** but inefficient for production use.

**Improved Queries**

**General process enumeration (exploration):**

```sql
SELECT pid, name, path, cmdline, uid, parent, start_time
FROM processes
LIMIT 100;
```

**Find a specific process by name:**

```sql
SELECT pid, name, path, cmdline, uid, parent, start_time
FROM processes
WHERE name = '<process_name>';
```

**Find process by PID (optimized column):**

```sql
SELECT pid, name, path, cmdline, uid, parent, start_time
FROM processes
WHERE pid = <pid>;
```

**Hunt for suspicious processes (no on-disk binary):**

```sql
SELECT pid, name, path, cmdline, uid, parent
FROM processes
WHERE on_disk = 0;
```

**Available Columns**

| Column | Type | Notes |
| --- | --- | --- |
| `pid` | BIGINT | **Indexed/optimized** — filter on this when possible |
| `name` | TEXT | Process name or argv[0] |
| `path` | TEXT | Full binary path |
| `cmdline` | TEXT | Complete command line |
| `state`, `cwd`, `root` | TEXT | Process state and directories |
| `uid`, `gid`, `euid`, `egid`, `suid`, `sgid` | BIGINT | User/group IDs |
| `on_disk` | INTEGER | 1=exists, 0=missing, -1=unknown |
| `parent` | BIGINT | Parent PID |
| `start_time` | BIGINT | Epoch seconds |
| `threads`, `nice` | INTEGER | Thread count, nice level |
| Memory/CPU columns | BIGINT | `resident_size`, `total_size`, `user_time`, etc. |

**Platform-specific extensions:** Windows adds `elevated_token`, `secure_process`, `handle_count`; macOS adds `upid`, `cpu_type`, `translated`; Linux adds `cgroup_path`.

## Conclusion

Osquery-helper is a skill designed to help users write, validate, and troubleshoot osquery queries using provided osquery table schemas as the authoritative source.

The skill is available on [GitHub](<https://github.com/inthecyber-group/InTheSkills>), and contributions, feedback, and ideas are always welcome to help improve its capabilities.

That said, it’s important to remember that skills are powered by AI models, they do not do magic tricks. They can occasionally produce incomplete or imperfect answers. AI should be used as a **support tool**, not as a way to blindly generate queries without verification.

A big thank you to **@Kateryna Medvedieva** for the extensive help with testing this skill, and to **@Tommaso Tosi** for the thorough review and valuable advice.

<figure>
<a href="/img/skills-meet-osquery-introducing-osquery-helper/06.webp"><img eleventy:ignore src="/img/skills-meet-osquery-introducing-osquery-helper/06.webp" alt="A cat in glasses writing queries at a computer." width="1173" height="660" loading="lazy" decoding="async"></a>
<figcaption>This was (more or less) me while creating the osquery helper skill (thanks Nano Banana ;))</figcaption>
</figure>

[Read the original article](https://posts.inthecyber.com/skills-meet-osquery-introducing-osquery-helper-0390e6c3755e).
