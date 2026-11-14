<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="subject.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Project Context](../../../README.md) / [Maintain the context](../SKILL.md)

# Subject

Source: Martraire, *Living Documentation* (2019). A fact that already lives in a file is copied from that file, with the path and the time it was read. The folder split is `adrenaline/software-architect/008-adr-asunto-subcarpeta.md`.

## What it fixes

One named project gets a folder a later task can open without loading the workspace. The folder holds two files: how that project starts, and the routes a file in that project declares. A catalog at the output root says which folder to open for a code path. `/context-start` does not do this. It does not open a folder for every `package.json`.

## How to do it

1. The subject is a project, app, service, library, or domain the person named in this turn. Do not add a name they did not use. The folder is that name in kebab-case. If they already wrote it in kebab-case, keep it.
2. Read only that project. The code path is a relative path that was read and belongs to that name. When that path is a directory, the catalog cell adds `/**` so a file under it matches the row.
3. Write two files in `<subject>/`, each with its own `<NNN>`, the next free number in the whole output folder. Do not restart the number inside `<subject>/`. Do not write one short file that collapses both.
   - `<NNN>-entry-<topic>.md` — code path, port, how it starts, dependencies, and the role or a warning.
   - `<NNN>-routes-<topic>.md` — the routes table.
4. Each bullet and each table cell cites a file that was read, or says "not observed". Do not paste the source file. Do not invent a start command, a port, a route, a layer, a stack, a role, or a warning. A role or a warning ("shell", "do not implement domain logic here") is written only when a README or another file in that project states it. Copy that sentence and name the path.
5. Port: the number a README, a manifest, `angular.json`, `launchSettings.json`, or a proxy file states. How it starts: the command a README, a package script, or a launch file states. One bullet per fact, in the words of that file. Dependencies: the names a manifest or a README lists. Do not describe a dependency the file does not describe.
6. Routes. Do not paste the TypeScript or the controller. Copy one row per route the file declares.
   - A navigation routes file (`*.routes.ts` or the file the project uses for navigation): columns Path, Component, Notes. Path is the path a person navigates, composed from the parent path that same file nests. Component is the component name, or the redirect target the file writes. Notes is a guard, a comment, or another word that same file puts on that route. An empty note stays empty. Do not add "legacy" unless the file says it.
   - Controllers or an API file: columns Method, Route, Notes. Method is the HTTP attribute. Route is the prefix plus the action route, as those attributes state them. Notes is `Authorize`, a roles value, or a comment on that action. Do not write a description the file does not contain.
   - Both kinds were read: two tables in the routes file, each labeled with its source path.
   - No routes file and no controller was read: one table, one row, every cell "not observed". Do not label that table as web or API.
7. The catalog is `<NNN>-catalog-<topic>.md` at the output root. It covers every subject, so it does not go inside `<subject>/`. Columns: Code path, Folder, Files. One row per subject folder that exists after this turn. Files names the entry file and the routes file. If an accepted catalog exists, write the next catalog, copy its rows, replace this subject's row, and mark the previous catalog `superseded`. Do not amend it in place. The catalog does not link an architecture manual or a testing practice.
8. `STATUS.md` and `ORIGIN.json` stay at the output root. The `archivo` cell for the entry and the routes file is `<subject>/<file>`. The catalog cell is the file name alone. `notas`: `sources: <path>, <path>; read: <yyyy-MM-ddTHH:mm:ssZ>`. No `|` inside `notas`.
9. If an accepted index exists, write the next index at the output root. Copy its purpose, pointer, and suite output. "Where to look next" points at the new entry, the new routes file, and the catalog, and drops the row this turn superseded. Mark the previous index `superseded`. Do not amend that index in place. The catalog is the file a later task opens to choose a folder. The index keeps `N` and state. If no accepted index exists, write the two files and the catalog, and say that `/context-index` records them.
10. An older `<NNN>-subject-<topic>.md` for this same subject is superseded by the entry file. Do not edit it in place. Do not write `.cursor/rules`, an architecture manual, a domain model, or a testing practice. Do not move `.cursor/_context/`.

## Template

Entry, `<subject>/<NNN>-entry-<topic>.md`:

```markdown
# <NNN> — <subject>

- State: accepted | proposed
- Subject: <name the person used>
- Code path: <relative path, or not observed>
- Port: <number a file states, or not observed>
- Read: <yyyy-MM-ddTHH:mm:ssZ>

## How it starts

- <one fact from a file that was read, with that path, or not observed>

## Dependencies

- <names a manifest or a README lists, or not observed>

## Role

- <a role or a warning a file in this project states, with that path, or not observed>

## Not observed

- <what was looked for and not found>
```

Routes, `<subject>/<NNN>-routes-<topic>.md`. Use the table that matches the file. The other shape is not written.

```markdown
# <NNN> — <subject> routes

- State: accepted
- Subject: <name the person used>
- Code path: <relative path, or not observed>
- Source: <routes or API file, or not observed>
- Read: <yyyy-MM-ddTHH:mm:ssZ>

| Path | Component | Notes |
| --- | --- | --- |
| <path, or not observed> | <component or redirect, or not observed> | <guard or comment, or empty> |
```

```markdown
| Method | Route | Notes |
| --- | --- | --- |
| <method, or not observed> | <route, or not observed> | <Authorize, roles, or a comment, or empty> |
```

Catalog, `<NNN>-catalog-<topic>.md` at the output root:

```markdown
# <NNN> — Catalog

- State: accepted
- Read: <yyyy-MM-ddTHH:mm:ssZ>

Open the folder for the code path you are in.

| Code path | Folder | Files |
| --- | --- | --- |
| <relative path>/** | <subject>/ | <NNN>-entry-<topic>.md, <NNN>-routes-<topic>.md |
```

## Example

The person names `admin-web`. `apps/frontend/admin-webapp/README.md` says the app starts with `ng serve` and opens `http://localhost:4200/`. `package.json` lists `@jupiter/core` and `@jupiter/iam-shared`. No file states a role. `src/app/app.routes.ts` declares `''` redirecting to `login`, `login` to `LoginPageComponent`, and `app` with `canActivate: authGuard`.

The entry is `adrenaline/project-context/admin-web/004-entry-admin-web.md`. Port is 4200, from that README. Dependencies are those two names. Role: not observed.

The routes file is `admin-web/005-routes-admin-web.md`. Three rows, copied from `app.routes.ts`. The note on `app` is `authGuard`. The source is not pasted.

The catalog is `006-catalog-workspace.md` at the output root. Its row is `apps/frontend/admin-webapp/**`, folder `admin-web/`, files `004-entry-admin-web.md` and `005-routes-admin-web.md`. The index, if one was accepted, is the next `<NNN>` and the previous index is `superseded`.

A project with no routes file still gets the routes file. Its table is one row of "not observed".

## Prerequisites

- **Name.** The person names the project in this turn. If they do not, write nothing for this piece.

## Prompts

In one message:

```text
/context-subject <project>
Read that project only. Write the entry and the routes table from files that state them. Leave a missing port, role, or route as not observed.
```

There is no earlier command.

## Done

- The person named the subject. No other project was added. No folder was created from a `package.json` the person did not name.
- `<subject>/` holds an entry file and a routes file. Each has its own `<NNN>`, the next free number in the whole output folder. The `archivo` cell is `<subject>/<file>`.
- The entry cites a file for the port, the start command, each dependency, and any role or warning, or that field says "not observed". No role was written from a guess.
- The routes table has one row per route a file declares, or one row of "not observed". No route was written from a file that was not read. The source file was not pasted.
- The catalog at the output root has one row for this subject: code path, folder, and the two files. An accepted catalog was not edited in place.
- No `.cursor/rules`, architecture manual, domain model, or testing practice was written. `.cursor/_context/` was left where it is.
- An accepted index, when one existed, has a next file that names the entry, the routes file, and the catalog, and the previous index is `superseded`. The previous index was not edited in place.
