# GRIP

**Generic Rally Information Protocol** — open JSON Schema definitions for exchanging rally pace notes and stage geometry between tools.

GRIP is storage-agnostic. Documents are identified by natural keys (rally name + date, stage name, set version), with optional UUIDs available for implementations that need stable internal identifiers.

## Schemas

### `field-config.schema.json`
The per-rally definition of which pace-note fields exist. Each field carries a unique `key`, a `kind` (`chips` | `freetext` | `number`), grid placement (`colStart` / optional `colEnd` / `row` / `h`), `horizontalRenderOrder` and `ttsOrder` for sequencing, and — for chips-kind fields — an inline vocabulary of allowed values with their audibles and rendering hints. Different rallies can ship entirely different shorthand systems by shipping different field configs.

Columns are alignment **lanes**, not pixel positions: fields sharing the same `colStart` align vertically across rows; lane widths scale to content. Multi-lane spans are expressed inclusively via `colEnd`. Rows and `h` are spatial — renderers should preserve them.

App-specific data lives under namespaced `extensions` objects on the top-level config, on each field, and on each chip. Keys are app slugs (kebab-case, e.g. `grip-note`); each app owns its own subtree. Consumers should pass unknown namespaces through untouched. This is how things like GRIP-Note's `promptOrder` (top-level) or a compass-dial renderer's per-chip `angle` (chip-level) live without bloating the core protocol.

### `pace-note.schema.json`
A pace-note document covers one note set: a single stage, at a specific version. It carries a header (`rally`, `stage`, `set`), an optional inlined `fieldConfig`, and the ordered list of calls (`notes`). Each note holds its position/meta at the top level and the actual shorthand values under `fieldValues` keyed by the field-config's field keys.

#### Producer / consumer contract
- A producer must ensure every key used in `notes[].fieldValues` is declared in the rally's `fieldConfig.fields[].key`. Validators will not catch orphan keys — that's the producer's job.
- When a pace-note document inlines its `fieldConfig`, that inlined copy is authoritative for the document. Consumers should render against it rather than against any cached or sibling configuration.
- Consumers should treat unknown field keys as informational and skip them gracefully, to preserve forward compatibility as field-configs evolve.

### `stage-geometry.schema.json`
A stage-geometry document describes a stage as an ordered list of segments. Each segment carries the length, signed heading change, signed pitch change, and surface/roadside shape for the **end** of the segment. The first segment should be length zero and is used to initialize the starting shape. Heading and pitch use the same convention: a signed angle delta over the segment, with sign indicating direction (`+` heading = left, `+` pitch = climbing). A crest is a positive-then-negative pair of pitch deltas; a dip is the reverse.

For surfaces with an overlay (sand, snow, water): `depthCentimeters = 0` means packed/dry underneath; a positive value is the depth of the loose material or water on top.

### `event-details.schema.json`
Per-stage organisational details, the geographic side of a stage: start and finish lines, time controls, staging areas, transit instructions, course markers and boundaries, and:

- **`route`**: the course as an ordered polyline of WGS84 points from start to finish, following the road. Pace-note `indexOdo` distances are measured along it, so two devices reading the same notes read the same distance at the same corner.
- **`speedLimits`**: limits between a `start` and an `end` point on the road, valid in either direction. **`defaultSpeedLimits`** cover the whole stage wherever no `speedLimits` entry applies. Both take an optional **`appliesDuring`** (`recce`, `transit`, `competition`; omitted = always), so a regulations' recce limit and a village's permanent limit can sit side by side. Where several limits apply, a section limit replaces the default and the lowest section limit wins.

### `timecard-rules.schema.json`
How a stage rally's time controls are scored, as data rather than code, so a rulebook or one event's Supplementary Regulations can be shipped, edited and shared:

- **`penalties`**: seconds per whole minute early and late, with optional overrides **`byControlType`** (`tc`, `mtc_in` / `mtc_out`, `stage_start` / `stage_finish`, `regroup_in` / `regroup_out`, `service_in` / `service_out`, `parc_ferme_in` / `parc_ferme_out`, …; the same vocabulary as event-details `timeControl.kind`). At an out control the override scores the departure against the assigned out time; an out control without one is not scored.
- **`maxLateness`**: one or more limits, each `{ minutes, scope }`, where `scope` says where the count restarts (`control` for any single target time, `section`, `leg`, `overnight_regroup`, `day`, `event`). Exceeding any of them (strictly over) excludes the crew. `capsLatePenalty` caps the total late penalty at the limit's value (FIA 45.1).
- **`maxEarliness`**: the same shape, with the `consequence` if the rules give one.
- **`timing`**: `resolution` (minute, second, tenth) and `rounding`. `truncate` at minute resolution is the "in the minute" rule: due 10:25 is on time from 10:25:00 to 10:25:59.
- **`earlyArrival`**: where checking in early is allowed (`permittedAt`: control types and/or the end of a section, leg, day or the event, and whether the event's regulations must authorise it), the time then written on the card (`due` or `actual`), and whether it counts towards maxEarliness.
- **`stages`**: the gap from the TC to the stage start, what the next target runs from (`stage_start`, `later_of_bogey_and_finish`, `finish`), and whether stage time over the bogey counts towards lateness.
- **`name`**, **`governingBody`**, **`edition`**, **`basedOn`**, **`citations`** and **`caveats`** say where the rules come from and what to check.

An event header carries its rules as `event.timecardRules`. Regularity (TSD) scoring is not covered yet; it will be an additional optional section.

### Bundling one stage in one file
A stage's documents can travel together as `{ "notes": <pace-note>, "geometry": <stage-geometry>, "eventDetails": <event-details>, "event": <event> }`, every member optional except `notes`. Consumers that only understand pace notes read `notes` and ignore the rest. `event` carries the event header, including its `timecardRules`, so the rules travel with the notes.

## Presets

### `presets/classic-rally.field-config.json`
A starter field-config that reproduces the historical eight-column pace-note vocabulary (`caution`, `direction`, `severity`, `duration`, `decorator`, `link`, `linkDecorator`, `notes`, `linkNotes`). Use it as-is by inlining it under `fieldConfig` in your pace-note documents, or fork it as the starting point for a rally with custom shorthand. Chip vocabularies are example starters — prune or extend per crew.

### `presets/*.timecard-rules.json`
Timecard rules of four governing bodies, each with its citations and caveats: `fia-wrc` (FIA WRC Sporting Regulations 2025, Art. 44-45), `ara` (ARA Rally Competition Rules 2023), `motorsport-uk` (Motorsport UK Yearbook 2022, R307-R350) and `cars` (CARS Rule Book 2025, NRR 15-16). They are a starting point: the event's Supplementary Regulations always win. Copy one, set `basedOn` to its `name`, and change what the regulations change. [`samples/timecard-rules.sample.json`](samples/timecard-rules.sample.json) is such a variation; [`samples/event-timecard-rules.sample.json`](samples/event-timecard-rules.sample.json) carries rules inline on an event.

## Sample: pace notes

A minimal pace-note document with an inlined `fieldConfig` and two notes lives at [`samples/pace-note.sample.json`](samples/pace-note.sample.json). For the full historical vocabulary, see the classic-rally preset above.

## Development

Install dev dependencies and run the full local check:

```bash
npm install      # installs deps and the pre-commit git hook
npm run check    # biome lint + format check (read-only)
npm test         # schema validation suite
```

`npm run check` is what CI runs for static analysis; `npm run format` writes back any formatter fixes locally. A pre-commit hook (installed automatically on `npm install` via `simple-git-hooks` + `lint-staged`) runs `biome check --write` on every staged JS/TS file before each commit, so style nits are fixed for you.

The harness validates each preset/sample against its schema, cross-checks that `notes[].fieldValues` keys are all declared in the inlined `fieldConfig`, and asserts that every fixture under `tests/invalid/<schema>/` correctly fails validation. CI runs the same suite on every push and pull request via [`.github/workflows/validate.yml`](.github/workflows/validate.yml).

Add a new negative case by dropping a JSON file under `tests/invalid/<schema-name>/` — no script changes required.

`npm run render` produces a monospaced grid-map view of each field-config preset — one box-drawn diagram per preset, with column-span (`colEnd`) and row-span (`h`) merging visible as removed cell walls and `col N` / `row N` axis legends along the top and left edges. In CI, the rendered output is piped to `$GITHUB_STEP_SUMMARY` so reviewers can see the layout directly on the run's page without checking anything out.

## Sample: stage geometry

A minimal stage-geometry document with two segments lives at [`samples/stage-geometry.sample.json`](samples/stage-geometry.sample.json). Validated by the same harness as the pace-note sample.
