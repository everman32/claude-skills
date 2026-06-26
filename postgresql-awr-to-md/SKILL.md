---
name: awr-filter-to-md
description: Filter a multi-database PostgreSQL AWR-style performance report (pasted as text or attached) down to a single target database, keeping only a chosen set of sections, and emit clean Markdown for downstream LLM handling. Use this whenever a user provides a Postgres AWR / pg_stat_statements report (sections like "Load profile summary", "Wait Events Statistics by Database & Users", "Top sessions by CPU", "Blocking sessions", "SQL ordered by CPU Time / Average Time / Calls / Shared blocks hit", "Complete List of SQL text") and asks to filter it to one database, extract one database's activity, keep certain articles/sections, or convert such a report to Markdown. Trigger even if the user does not say "AWR" — phrases like "keep only rows for database X", "filter this Postgres report", or pasting tab-separated sections with a "DB name" column are strong signals.
---

# AWR Report Filter → Markdown

This skill turns a noisy, multi-database PostgreSQL AWR-style report into a focused Markdown document scoped to **one target database** and a **user-chosen set of sections** ("articles"). The output is meant to be fed to another LLM, so it must be clean, faithful, and unambiguous.

The skill is deliberately generic: the target database name and the list of sections to keep come from the user, not from this file.

## Inputs to establish first

Before transforming anything, confirm three things (infer from the conversation when possible, ask only what's missing):

1. **Target database** — the value to match in the `DB name` column (e.g. some report uses `kroc_transact_core`, another `analytics_prod`). Everything is filtered to this.
2. **Sections to keep** — the named blocks the user wants (a.k.a. "articles"). Each block in these reports starts with a title line followed by a legend of column definitions, then a header row, then data rows. Keep only the requested ones, in the order the user lists them (or source order if unspecified).
3. **Output target** — default to a single `.md` file written to the outputs directory. Only diverge if the user asks for inline or another format.

If the user just says "same as before" or "the usual," reuse the previously agreed section list and target database from the conversation.

## Core filtering rules

Apply these uniformly to every kept section:

1. **Row filter by DB name.** For any section that has a `DB name` (or `DB Name`) column, keep only rows whose value equals the target database exactly. Drop everything else, including aggregate/shared rows like `-`, `postgres`, `template0/1`, unless the user explicitly wants them.

2. **"Complete List of SQL text" is special.** This section has no `DB name` column — it is keyed by `SQL id`. Keep only the SQL ids that are *referenced by the kept, DB-filtered sections*. Concretely:
   - Collect every `SQL Id` value appearing in the kept "SQL ordered by ..." sections (and any other kept section exposing a `SQL Id`/`SQL id` column) **after** those sections have been DB-filtered.
   - Keep a "Complete List of SQL text" entry if and only if its `SQL id` is in that collected set.
   - This is what "SQL id related to the target database" means in practice — a SQL id is related if a row attributed to the target database uses it.

3. **Same SQL id, multiple variants.** A single SQL id can appear more than once in the Complete List (e.g. a parameterized form with `$1` and a literal-bound form with inline constants, often at different `Query length`s). Keep **all** variants of a kept SQL id and label them (e.g. "parameterized variant" / "literal-bound variant"), noting the differing `Query length`.

4. **Collapse exact duplicates.** These reports frequently repeat identical data rows (the same SQL id, same metrics, several times in a row). Collapse exact duplicates into a single row and add a one-line note under the table that duplicates were collapsed. Do not collapse rows that differ in any value.

5. **Faithfulness over cleverness.** Never invent or recompute metric values. Reproduce numbers, units (`51 TB`, `0 bytes`, `424 kB`), timestamps, PIDs, and SQL text exactly as given. The only transformations allowed are: dropping non-matching rows, collapsing exact duplicates, and reformatting into Markdown.

## Handling messy structures

Real reports have irregularities. Handle them like this:

- **Blocking sessions / nested chains.** The "Blocking sessions" block is often printed cumulatively: each subsequent row repeats all prior blocking PIDs stacked vertically with extra blank lines, so a 3-link chain looks like a tangle. Reconstruct it into one clean row per **blocking → blocked** relationship, then state the effective chain explicitly (e.g. `PID_a → PID_b → PID_c → PID_d`, each blocked by the previous). Keep only rows tied to the target database.

- **Truncated SQL text in the Complete List.** Some entries are cut off mid-clause (a line ending in a stray tab, the WHERE predicate missing). Reproduce what's present, and if a faithful completion is obvious from a sibling variant or another report in the conversation, supply it and **flag it as reconstructed** in a short note. Never silently fabricate.

- **Huge generated SQL (multi-KB ORM queries).** Some `instruction_money`-style queries are thousands of characters and differ only in the trailing `IN (...)` arity. Reproduce one representative variant in full, then for the near-identical siblings you may abbreviate the projection/joins with a clear marker and show only the differing predicate — but only when the full text is genuinely present elsewhere in the same output. When in doubt, reproduce in full.

- **Cross-database monitoring queries.** A query like `pg_database_size(...)` or `pg_stat_database` runs against every database and may be attributed to the target DB in one row. Include it if the rule in step 2 selects it, but add a one-line note that it is a cross-database monitoring query, so the downstream reader isn't misled.

- **Cyrillic / non-ASCII and mojibake.** Preserve text as-is. If the source already contains mojibake (e.g. `Ð...`), keep it verbatim rather than guessing the intended characters.

## Output format

Write GitHub-flavored Markdown. Use this structure:

```
# AWR Report — Filtered for `<target-db>`

<1–3 sentence note: what was filtered, that rows were restricted to the target DB,
how "Complete List of SQL text" was scoped, and that exact duplicates were collapsed.>

For nearest snapshots: (<from> - <to>), step: <n>   ← copy the snapshot line if present

---

## <n>. <Section title>

<Optional one-line column legend in prose for the non-obvious columns.>

| col | col | ... |     ← a Markdown table for tabular sections
|-----|-----|-----|
| ... |

<Optional note: "Exact duplicate rows were collapsed." / chain reconstruction / etc.>
```

Formatting specifics:
- Number the kept sections in the order requested.
- For tabular sections, use Markdown tables with the report's own column names as headers.
- For "Complete List of SQL text", do **not** use a table. Emit one labeled subsection per kept SQL id, with the SQL inside a ```sql fenced block, e.g. `### SQL Id: \`<id>\` (length <n>)`. Fenced blocks keep long SQL intact for the downstream LLM.
- Keep the snapshot range line if the report includes one.
- Prefer prose notes over heavy formatting; the consumer is another model, so clarity and fidelity matter more than decoration.

## Workflow

1. Establish target DB, section list, and output target (see "Inputs").
2. Parse the report into sections by their title lines. For each kept section, identify the header row (the line of column names) and the data rows beneath it.
3. DB-filter each section's rows by the `DB name` column.
4. From the DB-filtered "SQL ordered by ..." (and similar) sections, collect the set of referenced `SQL Id`s.
5. Filter "Complete List of SQL text" to that SQL-id set, keeping all variants per id.
6. Collapse exact-duplicate rows; reconstruct messy blocking chains; handle truncations/large SQL per the rules above.
7. Render to Markdown in the agreed structure.
8. Write the `.md` to the outputs directory and present it. Briefly summarize what was kept (row counts, number of distinct SQL ids, any reconstructions or notable notes).

## Quick self-check before delivering

- Every kept tabular section contains only target-DB rows.
- Every SQL id shown in the kept sections has a matching entry in the filtered "Complete List of SQL text" (and vice versa: no orphan SQL-text entries that aren't referenced).
- No metric values were altered; only rows dropped / exact duplicates merged.
- Any reconstruction, truncation, duplicate-collapse, or cross-database caveat is noted in one line near the relevant table.
- The snapshot range line is preserved if it existed.
