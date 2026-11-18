# Telemetry Serialisation and JSON Schema

## Purpose
Turns the events collected during a session into a time-stamped JSON file with session metadata,
written into the project folder.

## Classes (package `comp3607_project.json`, plus `model` and `adapter`)

| Class | Responsibility |
|---|---|
| `EventCollector` | `EventSink` that stores every event in a thread-safe list. |
| `CompositeSink` (`model`) | Forwards each event to several sinks (JSON collector, PDF journal). A failing sink never blocks the others. |
| `TelemetryJsonSerialiser` | Builds the JSON document with Gson, from ordered maps so the schema stays stable. |
| `EventMapper` + `CompileEventMapper`, `ExecutionEventMapper`, `LifecycleEventMapper`, `InteractionEventMapper` | One per event type: writes its extra fields, names its project, and reports its contribution to the totals. |
| `EventMappers` | Factory returning the default mapper list. |
| `SessionSummary` / `SummaryBuilder` | Compute the totals from the event list. |
| `SessionExporter` | Writes `telemetry-<session start>.json` into a project folder, only if that project has events and they changed. |
| `ProjectDirectoryTracker` + `BlueJProjectDirAdapter` | Remember each opened project's folder and trigger the export when a project closes. |

## JSON schema (version 1.0)
```json
{
  "schemaVersion": "1.0",
  "session": {
    "studentId": "STUDENT_ID_PLACEHOLDER",
    "startTime": "2026-11-16T22:46:57.111Z",
    "endTime": "2026-11-16T22:47:11.773Z",
    "durationSeconds": 14,
    "totalCompilations": 3,
    "successfulCompilations": 1,
    "failedCompilations": 2,
    "totalRuns": 2,
    "runtimeExceptions": 1,
    "errorCountsByCategory": { "SYNTAX": 1, "SYMBOL": 1, "TYPE": 1, "OTHER": 0 },
    "compileIntervalsMillis": [41000, 18000]
  },
  "events": [
    {
      "type": "COMPILE_ERROR",
      "timestamp": "2026-11-16T22:47:04.885Z",
      "timestampMillis": 1794869224885,
      "target": "test.java",
      "attemptId": 2,
      "project": "test",
      "success": false,
      "errorCode": "expected",
      "category": "SYNTAX",
      "line": 19,
      "message": "';' expected"
    }
  ]
}
```
The example is illustrative. Every event has `type`, `timestamp` (ISO-8601), `timestampMillis` and `target`. Mapper-specific fields follow (compile, execution, lifecycle and editor events). Null fields are omitted.

## Behaviour
- **Totals count attempts, not error rows.** Compile intervals are the gaps between consecutive attempt start times.
- **One file per session per project.** The name uses the session start time, and the file is overwritten on each export.
- **Per-project split.** Each project folder's file holds only that project's events.
- **When it writes:** on project close and on extension termination, skipped if nothing changed and never for a session with no events.
- **Privacy:** key text is never recorded. Editor events carry only the kind, timing and, for file edits, the file name.

## Design
- **Strategy:** `EventMapper` implementations. A new event type needs only a new mapper (Open/Closed).
- **Factory:** `EventMappers.defaults()`.
- **Composite:** `CompositeSink`.
- **Builder:** `SummaryBuilder` accumulates totals.
- **Adapter:** `BlueJProjectDirAdapter` translates BlueJ package events.
- **Single responsibility:** collecting, mapping, summarising and file writing are separate classes.

## Dependencies
Gson 2.11 is bundled into the extension jar with the Maven Shade plugin, because BlueJ loads only one jar.

## Tests
`TelemetryJsonSerialiserTest` and the round-trip test (output parses as valid JSON, quotes and newlines survive), `SessionSummaryTest`, `SummaryBuilderTest`, the mapper tests, `EventCollectorTest`, `SessionExporterTest` (one file, overwrite, per-project split, no empty files), `ProjectDirectoryTrackerTest` and `CompositeSinkTest`.

## Limitations
- Student ID is a placeholder.
- The two copies of a session file in different project folders each contain only that project's events.
- Editor key events are filtered out (only file edits and idle gaps are kept), and keyboard idle events depend on BlueJ delivering AWT key events.