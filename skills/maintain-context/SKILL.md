---
name: maintain-context
description: Records the current picture of a project. The first scan writes the index, the boundary, each slice that has a source, the map, and the recommendation when a signal was read. A later change publishes a new snapshot. Use it when the agent needs that picture, including when the project's shape is not known yet or when several projects share a workspace.
---

<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="SKILL.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Project Context](../../README.md)

# Maintain the context

Record a picture of the project that a later task can open without loading the whole repository. The picture is an index, a boundary, and short slices. Each accepted fact cites the file it was read from.

Source: ISO/IEC/IEEE 42010:2022 (entity of interest and environment); Rozanski and Woods, *Software Systems Architecture*, 2nd ed. (2011), Context viewpoint; C4 level 1 and the system landscape (https://c4model.com/diagrams/system-context); Evans, *Domain-Driven Design* (2003), bounded context and context map; Martraire, *Living Documentation* (2019), one source of truth and a new published snapshot. Suite plugin names come from `adrenaline/software-architect/003-adr-profesiones-areas-catalogo.md` when that file is in the workspace. They are not an external practice.

## Before writing

1. Read only the reference for this situation: [start](references/start.md), [index](references/index.md), [boundary](references/boundary.md), [slice](references/slice.md), [map](references/map.md), [recommendation](references/recommendation.md), [subject](references/subject.md), or [refresh](references/refresh.md).
2. A command names one reference. Write that situation only. `/context-start` is the first picture: the index, the boundary, each slice that has a source, the map, and the recommendation when a signal was read. It does not refresh.
3. A request that asks for the picture of a project and names no command does the same as `/context-start`. Each file has its own `<NNN>`. A concern with no source, and a recommendation with no signal, are not files.
4. Do not draw a diagram, write an ADR, write a domain model, write a reader-facing document, or copy another plugin's skill. Ask that plugin when the request is its artifact.
5. Do not install a plugin. Do not write `.cursor/rules`, an agents folder, commands, or skills. The index contains one pointer sentence. `/context-start` writes that same sentence once into `AGENTS.md` at the project root and does not rewrite the rest of that file.
6. A folder is suite output only when its `ORIGIN.json` was read and `suite` is `ADRenaline-Suite`. The index records the folder, the plugin, and that file. The steps are in [index](references/index.md). Do not infer it from the folder name. Do not copy the files inside into the index. Do not install the plugin because the folder exists. A file inside may still be cited when it was read for another concern.

## Language

The instructions stay in English. Write the artifact in the language of the request. If the request names a language, use that one. Otherwise use the language the request is written in. Keep names the person already used. Translate the headings of the reference template and keep the same fields. The type in the file name stays the English piece id (`index`, `boundary`, `slice`, `map`, `recommendation`, `entry`, `routes`, `catalog`). `STATUS.md` columns stay `N`, `archivo`, `estado`, `sustituye`, `notas`. The reply uses that same language. The prompts in the reference are the English wording: show them in the language of the request and keep the command names.

## When a prerequisite is missing

Four checks stop the delivery. Write no files for that piece. Reply with only this, in the language of the request:

1. "Missing:" and the names that are missing.
2. "In one message:" and the single prompt from the reference. Fill it with what the person already said. Where a value is missing, leave the gap (`#…`).
3. "Or, in this order:" and the earlier commands that are still missing, in the order of the reference, each with its prompt. Omit this block if there is no earlier command.

Those four are: a slice whose concern has no source that was read; a recommendation with no signal from [references/recommendation.md](references/recommendation.md); a subject when the person did not name the project ([references/subject.md](references/subject.md)); a refresh when the output folder has no `STATUS.md`.

The index, the boundary, and the map do not stop. What was not read is the words "not observed". A hypothesis with no source stays `proposed`.

## Delivery

The folder is `adrenaline/project-context/` at the project root. If `.cursor/adrenaline.json` has `outputDirs["plugin-project-context"]` set to a relative path, without `..` and not absolute, use that path. If the file, the key, or a valid path is missing, use `adrenaline/project-context/` and, in the last case, say so. If `adrenaline/project-context/` does not exist yet and `project-context/` at the project root already has this plugin's `ORIGIN.json` or `STATUS.md`, keep writing there and say so. Create the folder if it does not exist. Do not write outside it, except the one pointer sentence `/context-start` places in `AGENTS.md`. The index, the catalog, and a file about the whole workspace stay at the output root. `<NNN>` is the next free number in the whole folder.

The file is `<NNN>-<type>-<topic>.md`. `<NNN>` is the next free integer, three digits, in the whole output folder, and it is not reused. `<type>` is the English piece id. The index, the catalog, and a file about the whole workspace stay at the output root. `/context-subject` puts the entry and the routes file for one named project in `<subject>/`. The `archivo` cell is `<subject>/<file>` for those two files, and the file name alone for the catalog (`adrenaline/software-architect/008-adr-asunto-subcarpeta.md`).

Keep `<folder>/STATUS.md` with columns `N`, `archivo`, `estado`, `sustituye`, and `notas`.

Keep `<folder>/ORIGIN.json` beside `STATUS.md`. It is not an `<NNN>` file and it has no row in `STATUS.md`. Write it when the folder is created. On a later delivery, write it again only when it is missing or a field differs. The fields are `suite` `ADRenaline-Suite`, `plugin` `plugin-project-context`, `repository` `https://github.com/ADRenaline-Suite/plugin-project-context`, and `convention` `adr-001`. The marker names the folder. It does not say that each file inside is unchanged.

`notas` for a slice or a recommendation lists `sources: <relative path>, <relative path>; read: <UTC timestamp>` using `yyyy-MM-ddTHH:mm:ssZ`. Do not put `|` inside `notas`: it breaks the `STATUS.md` table. Paths are relative to the project root, with no `..`. A judgment row (index purpose, boundary, recommendation) uses the same `sources:` and `read:` when a file was read. The session hook reads those notes and may append `drift:`. It does not change `estado` and it does not write a new file.

If the topic already has a file:

- The user asks to amend that same file: edit it, keep the `<NNN>`, and keep `accepted` if it already was.
- A cited source changed and this situation republishes the fact: next `<NNN>`, the previous row becomes `superseded` (`sustituye` points at the new `N`).
- New topic: next `<NNN>`.

`proposed` for a hypothesis and for every recommendation until the user says that list is the one to follow. `accepted` for a fact that cites a source, including an explicit "not observed". `deprecated` if it stays readable and is no longer preferred, with no file that replaces it. `superseded` when another file replaces it. When you close, say the folder, the file, the `N`, and the state.

## Done

Before you close, evaluate this list and the `## Done` list in the reference for this situation. A command fixes the situation: use the reference that command names. Every item is true, or you fix the delivery in this turn. Do not leave a file that fails an item. Do not mark it `accepted` while an item fails. A template the reference names is applied and recorded under Assumed; the delivery uses the state that reference names. A prerequisite that still stops the delivery is not a failed list: follow "When a prerequisite is missing" and write no files for that piece.

- A command other than `/context-start` writes only the situation it names. `/context-start` writes the first picture, and each file has its own `<NNN>`. It does not refresh and it does not open a subject folder. `/context-subject` writes, for each project the person named, the entry file and the routes file in that folder, and the catalog at the output root.
- Files are only in the output folder, named as Delivery says. `<NNN>` is not reused. `STATUS.md` matches the files and the state this situation allows. A gap the reference leaves as `proposed` stays `proposed`.
- `ORIGIN.json` is in the output folder. Its four fields match this plugin. It has no row in `STATUS.md`.
- The artifact language matches the request. `STATUS.md` columns stay `N`, `archivo`, `estado`, `sustituye`, `notas`.
- Every field the template requires is filled. No placeholder remains (`#…`, `<task>`, `TBD`, lorem ipsum). A field the reference tells you to leave blank until data arrives is blank on purpose, and the state is the one the reference names.
- Nothing this skill forbids was added. The reference names what stays out.
- The reply names the folder, the files, the `N`, and the state. If a template was applied, the reply ends with the Assumed block, one line per template, naming the command that changes it and the command that regenerates this piece. A blank left on purpose names the command that fills it.

## Example

Input: a repository folder `billing/` whose `README.md` heading is "Billing API", with no other source files. The request is "what is this project?", written in English, and it names no command.

`accepted` output: `001-index-billing.md` (entity of interest Billing API, source `README.md`; where to look next names `002` and `003`), `002-boundary-billing.md` (inside: this repository; outside and external entities: "not observed"), and `003-map-billing.md` (one row, relation "not observed"). No slice: none of the four concerns has a source. No recommendation: no signal was read. The reply names `adrenaline/project-context/`, the three files, `001`, `002`, and `003`, and `accepted`.
