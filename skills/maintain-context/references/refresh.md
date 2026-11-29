<p align="right">Language:&emsp;<img alt="English" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-en-on.svg" align="middle" style="vertical-align:middle"> <a href="refresh.es.md" style="vertical-align:middle"><img alt="Español" src="https://raw.githubusercontent.com/ADRenaline-Suite/.github/main/profile/lang-es-off.svg" align="middle" style="vertical-align:middle"></a></p>

[🏠 Project Context](../../../README.md) / [Maintain the context](../SKILL.md)

# Context refresh

Source: Martraire, *Living Documentation* (2019). A fact is copied from the file that states it. The 2026-11-21 amendment of `adrenaline/software-architect/001-adr-estado-numeros-inmutabilidad.md` corrects that extract in the same file.

## What it fixes

The slices whose cited sources changed, and a drift note on a judgment that a hook or this command found stale. It does not accept a new purpose, boundary, or recommendation by itself.

## How to do it

1. Read `STATUS.md`. If it is missing, create it and continue.
2. For each `accepted` slice and each `accepted` entry, routes file, and catalog, read the paths in `notas` (`sources:`). An older `accepted` subject file is read the same way.
3. If those files are unchanged, leave the row.
4. If an extracted fact in a slice, an entry, a routes file, the catalog, or the map changed, edit that same file. Update the fact and `read:`. Leave `accepted`. Delete a numbered file of that same piece and remove its row. Do not mark it `superseded`.
5. If "Where to look next" in `index.md` names a file this turn replaced, edit that section so it names the living file. That pointer is a fact. Do not rewrite the purpose.
6. Read `ORIGIN.json` in each direct child of the project root, in each direct child of `adrenaline/` at that root, and in each `outputDirs` path of `.cursor/adrenaline.json`. A path found twice is one row. Do not walk any other directory. `adrenaline/` itself is not a row. If `index.md` has no Suite output section, or its rows do not match those files, edit `index.md`. Keep the purpose and the pointer. Update suite output and, when this turn replaced a file, where to look next. A missing or invalid marker is not a row. Do not infer a folder from its name.
7. If a source cited by an index purpose, a boundary, or a recommendation changed, do not rewrite that judgment. Append `drift: <path>` in `notas` when it is not already there. Leave `estado` as it is. The reply names the command that republishes it: `/context-index`, `/context-boundary`, or `/context-recommend`.
8. Do not open a new file for a piece that already has a living file.
9. The session hook may already have written `drift:`. This command still re-reads the source before editing a slice. The hook's note is not a new file.

## Template

A republished slice uses the template in [slice.md](slice.md). A republished entry, routes file, or catalog uses the template in [subject.md](subject.md). The entry and the routes file stay in the same `<subject>/` folder. The catalog stays at the output root. A republished index uses the template in [index.md](index.md). A drift note does not have its own file.

## Example

`slice-run.md` is `accepted` with `sources: package.json; read: 2026-10-30T22:30:00Z`. `package.json` now says `vitest run`. The refresh edits `slice-run.md`, updates the fact and `read:`, and leaves it `accepted`. The boundary file is untouched. If `notas` on the boundary cite `package.json` and that file changed, append `drift:` and leave `estado`.

## Prerequisites

- **STATUS.md.** An output folder. If `STATUS.md` is missing, create it and continue.

## Prompts

In one message:

```text
/context-refresh
Republish a slice whose source changed. Leave a judgment as it is and name the drift.
```

Or, in this order:

```text
/context-index
```

## Done

- An unchanged source left its file in place. A changed slice fact was edited in that same file. No new file was opened for it. A numbered file of that piece was deleted and its row removed.
- A changed purpose, boundary, or recommendation was not rewritten. `drift:` names the path, and the reply names the command that republishes that judgment.
- The hook's note was not treated as a new file. With no `STATUS.md`, no file was written.
- A suite-output set that differs from `index.md` was written into that same file. The purpose was not changed. A folder without `ORIGIN.json` was not added.
