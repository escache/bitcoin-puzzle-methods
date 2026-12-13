# Scripts — designated local collection spot

All extracted Bitcoin scripts, consolidated from their scattered original locations
(originals untouched) into this one folder inside the repository root.
Organized first by area (`bitcoin/`, `distinguished-kangaroo/`, `scratch-extracted/`), then by
source collection. `INDEX.md` lists every script by purpose (tests, predictors, audit &
verification, generators, pipelines/runners/search, tools) with its path, a title derived
from its filename, and a description taken from its own docstring or header comment
(scripts with neither are flagged). `MANIFEST.csv` maps each file here to its original path.
`handbook/Scripts_Master_Handbook.pdf` is the scientific-style master handbook: one sheet per
script (path, title, source description, lines, size, SHA-256 prefix), grouped by purpose with an
alphabetical filename listing; its LaTeX source and generator are alongside it in `handbook/`.

Status: **local only, git-ignored, not published.** Per `../PUBLICATION.md`,
unreviewed scripts are not pushed wholesale. Review/sanitize a subset, then
un-ignore those paths before committing.

Total copied scripts: 2566 (27.4 MB).

## Layout

| Area | Collection | Scripts |
|---|---|---:|
| `bitcoin/` | `home-root/` | 26 |
| `bitcoin/` | `puzzle71-educational/` | 29 |
| `bitcoin/` | `puzzle71-corrected/` | 9 |
| `bitcoin/` | `research-inventory/` | 40 |
| `bitcoin/` | `shor-quantum-research/` | 40 |
| `bitcoin/` | `dk-organization/` | 2 |
| `distinguished-kangaroo/` | `main/` | 1923 |
| `scratch-extracted/` | — | 497 |

## By purpose (see `INDEX.md`)

| Purpose | Scripts |
|---|---:|
| Tests | 529 |
| Predictors & forecasting | 13 |
| Audit & verification | 188 |
| Generators & converters | 52 |
| Pipelines, runners & search | 197 |
| Tools & other | 1587 |
