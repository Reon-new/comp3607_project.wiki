## Compilation and JSON Serialisation: Testing and Evaluation

**Author:** Josiah Alexis

### Approach
All logic is tested with JUnit 5 without launching BlueJ. The trackers take a clock (`LongSupplier`) and an `EventSink`, so tests use a fake clock and a list as the sink. The BlueJ adapters (`BlueJCompileAdapter`, `BlueJProjectDirAdapter`) need BlueJ's classes and are excluded from JaCoCo. They were verified manually in BlueJ (see Evaluation scenarios).

Run the tests with `mvn test`. The JaCoCo report is written to `target/site/jacoco/index.html`.

### Test classes

| Test class | What it verifies |
|---|---|
| `CompileErrorClassifierTest` | Real BlueJ messages (`';' expected`, `cannot find symbol ...`, `incompatible types ...`) map to the right code and category; case-insensitive matching; null, blank and unrecognised messages give `unknown`/OTHER. |
| `CompileTrackerTest` | One event per error; several errors in one compile share an attempt id; each compile gets the next id; a failure with no error callback still records an `unknown` error; a result without a start callback still gets an id. |
| `CompileEventTest` | Event type (`COMPILE_SUCCESS`/`COMPILE_ERROR`), target (file, falling back to project), getters, `toString`, and the `success`/`error` factories. |
| `SessionSummaryTest`, `SummaryBuilderTest` | Totals count attempts, not error rows; errors per category (all four categories always present); compile intervals are gaps between attempt starts; run and exception counts. |
| `TelemetryJsonSerialiserTest`, `TelemetryJsonSerialiserRoundTripTest` | Output parses as valid JSON; schema version and session metadata; duration clamped at zero; quotes and newlines in compile messages survive; success events omit error fields; event order preserved; per-project event filtering. |
| Mapper tests (compile, execution, lifecycle, interaction) | Each mapper writes its type-specific fields and reports its project and totals. Key text never reaches the JSON. |
| `SessionExporterTest` | JSON file written into the given folder and parseable; missing folder created; repeated exports overwrite one file; no file when there are no events; each project folder gets only its own events. |
| `ProjectDirectoryTrackerTest` | Remembers the latest opened project folder; ignores null. |
| `CompositeSinkTest`, `EventCollectorTest` | Events reach every sink; one failing sink does not block the others; collector keeps order and returns a copy. |

### Coverage
JaCoCo is configured in `pom.xml`, excluding `adapter/**`, `HelloExtension` and `App`.

| Package | Line coverage |
|---|---|
| `compile` | _fill in from the report_ |
| `json` | _fill in from the report_ |
| Overall | _fill in_ (target: 75%+) |

### Evaluation scenarios (manual, in BlueJ)
Each scenario uses a fresh project. The project is closed afterwards and the generated `telemetry-<timestamp>.json` is inspected.

| Scenario | Actions | Expected JSON |
|---|---|---|
| **Fully correct** | Compile cleanly on the first try, run `greet()` and `divide(10, 2)`, close the project. | `failedCompilations` 0, all `errorCountsByCategory` 0, `runtimeExceptions` 0, `totalRuns` 2. |
| **Partially correct** | Compile with a missing semicolon; then with an undefined variable plus a type error together; fix everything and compile; run a method. | Several attempts with a mix of `COMPILE_ERROR` and `COMPILE_SUCCESS`; the two errors in the second compile share one `attemptId`; SYNTAX, SYMBOL and TYPE counts non-zero; `compileIntervalsMillis` has one entry fewer than the attempts. |
| **Completely incorrect** | Never get a clean compile, or compile and call `divide(10, 0)`. | `successfulCompilations` 0, or `runtimeExceptions` 1 with outcome `EXCEPTION` on the run. |

Other checks done in BlueJ: no file is written for a session with no events; opening and closing two projects gives each folder a file with only its own events; closing BlueJ after a project close does not create another file; `PROJECT_CLOSED` is already present in the file written on close.

### Known limitations
- Adapters are verified manually, not by unit tests.
- Classifier patterns not seen in real BlueJ output are untested against BlueJ's actual wording.
- Keyboard idle events depend on BlueJ delivering AWT key events, so they were not unit tested end to end.
