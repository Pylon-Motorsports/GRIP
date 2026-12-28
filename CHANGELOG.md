# Changelog

Each schema carries its own `schemaVersion`; a repository release groups the
schema files at one point in time. Consumers can pin a release tag (for
example `v0.2.0`) in place of `main`.

## 0.2.0

New schemas, all at `schemaVersion` 1:

- `event.schema.json`: an event (rally) header, with optional inline
  `timecardRules`.
- `event-details.schema.json`: per-stage organisation: start and finish
  lines, time controls, staging, transit, course markers and boundaries,
  the stage `route` polyline, `speedLimits` and `defaultSpeedLimits` with
  `appliesDuring`.
- `timecard-rules.schema.json`: how time controls are scored, as data.
- `car-status.schema.json` and `car-status-batch.schema.json`: live car
  position and status.
- `message.schema.json` and `message-ack.schema.json`: text messages with
  structured addressing, and their acknowledgements.

New presets:

- `presets/fia-wrc.timecard-rules.json`, `presets/ara.timecard-rules.json`,
  `presets/cars.timecard-rules.json` and
  `presets/motorsport-uk.timecard-rules.json`, each citing its rulebook.

Changed:

- `presets/classic-rally.field-config.json`: `VC` (virtual chicane) and
  `SCZ` (neutral zone) decorators.

Unchanged: `pace-note` and `stage-geometry` (`schemaVersion` 1) and
`field-config` (`schemaVersion` 3), so documents valid under 0.1.0 stay
valid.

## 0.1.0

Pace notes, stage geometry and the per-rally field config.
