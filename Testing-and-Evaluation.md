# Testing and Evaluation

**Course:** COMP3607 – Object Oriented Programming II  
**Project:** BlueJ Telemetry Analytics Extension  
**Group:** 30

## 1. Testing objectives

Testing and quality assurance are used to verify that the telemetry extension:

- Correctly records supported BlueJ project, class, compilation, and execution activity.
- Represents events consistently in the internal event model.
- Correctly classifies compiler errors and groups errors by compile attempt.
- Collects and distributes events without one failing output destination disrupting the others.
- Produces valid, structured JSON session data.
- Calculates session summaries and report metrics correctly.
- Generates readable PDF reports with accurate tables, charts, and values.
- Handles missing, incomplete, or unexpected input defensively.
- Keeps editor telemetry focused on activity patterns rather than recording typed text.

The project uses JUnit 5 for automated tests. Tests are structured around the feature areas and internal components so that most business logic can be verified without launching the BlueJ graphical interface.

## 2. Testing approach

The test strategy combines focused unit tests with integration-style checks of output generation.

| Test level | Purpose | Examples |
|---|---|---|
| Unit testing | Verify an individual class or component with controlled inputs | Classifier rules, compile tracking, event models, duration formatting |
| Component testing | Verify interactions between related internal components | Event mapping, composite sinks, summary building |
| Export testing | Verify that output is written correctly | JSON serialisation, project-specific export |
| Report integration testing | Verify that the report pipeline produces a valid PDF and correct content | Facade export, PDF parsing, report page count and values |
| Manual BlueJ testing | Verify integration with the actual BlueJ application | Open/close projects, compile classes, run methods, inspect exported files |

The internal components are tested independently where possible. BlueJ-specific adapters and extension entry points call the external BlueJ API and are excluded from the standalone JaCoCo coverage calculation described in the development results.

## 3. Main test coverage areas

### 3.1 Project and class lifecycle

**Primary implementation and QA contributor: Mohammed Oves Kalam**

The lifecycle tests should verify the handling of supported project and class changes, including:

- Project/package opened.
- Project/package closing.
- Class state changes associated with editing and compilation.
- Class renaming.
- Class removal.
- First-seen class handling where creation is inferred.

The BlueJ API does not provide direct project-created/project-deleted callbacks or a direct class-created callback in the integration used. Tests and evaluation should therefore distinguish directly observed events from inferred first-seen class creation.

### 3.2 Program execution

**Primary implementation and QA contributor: Mohammed Oves Kalam**

Execution tests cover the interpretation of invocation outcomes:

- Normal completion.
- Exceptional completion.
- User-terminated execution.
- Constructor, instance method, static method, main method, and unknown invocation kinds where the available callback information supports the distinction.
- Defensive handling when optional invocation details are missing.

The BlueJ invocation callback does not provide the exception type/message or general student-program console output. Tests should verify the information the callback actually supplies, rather than asserting unsupported details.

### 3.3 Compilation tracking and classification

**Primary contributor: Josiah Alexis**

The documented compilation test classes include:

- `CompileErrorClassifierTest`
- `CompileTrackerTest`
- `CompileEventTest`

These tests cover:

- Mapping compiler text to stable error codes and categories.
- Syntax, symbol, type, and other error categories.
- Fallback classification for unrecognised errors.
- Compile-attempt identifiers.
- Multiple errors sharing one compile-attempt identifier.
- One success event for a successful attempt.
- A result arriving without a previously recorded start.
- Immutable compile event representation and success/error factories.

Compilation summaries count attempts rather than treating every error row as a separate attempt.

### 3.4 Event collection, mapping, and JSON export

**Primary contributor: Josiah Alexis**

The documented test classes include:

- `SessionSummaryTest`
- `SummaryBuilderTest`
- `TelemetryJsonSerialiserTest`
- Mapper tests, including the compile, execution, lifecycle, and interaction mapping strategies.
- `SessionExporterTest`
- `ProjectDirectoryTrackerTest`
- `CompositeSinkTest`
- `EventCollectorTest`

The tests verify:

- Stable JSON schema fields and event-specific data.
- Session metadata and timestamp representation.
- Summary counts and compilation error categories.
- Compile intervals based on attempt start times.
- Event mapping by event type.
- Thread-safe event collection.
- Delivery of events to multiple sinks.
- Isolation of sink failures.
- Project-specific export behaviour.
- Empty-session handling and unchanged-data handling.
- Export triggering from project lifecycle and extension termination.
- Inclusion of the project-close event in the file produced when a project closes.

### 3.5 Editor interaction monitoring

**Primary contributor: Reon Toney**

The interaction tests cover the editor activity model and its monitoring components, including:

- Idle classifier behaviour and threshold boundaries.
- Interaction event representation.
- Interaction monitor behaviour.
- Observer notification.
- Keyboard and file-watch source behaviour.
- Recorder metadata and lifecycle.
- Filtering of ordinary keystrokes and privacy-sensitive key text.

The interaction design aims to capture activity patterns without placing typed text into the JSON telemetry output.

### 3.6 PDF reporting

**Primary contributor: Reon Toney**

The PDF reporting test work includes tests for the reporting components and generated PDF output. The documented coverage includes:

- `DefaultMetricsAggregator` — compile totals by attempt, error frequency by category, run outcomes, class timeline, and active/idle totals.
- `InteractionIdleTimeCalculator` — threshold behaviour, tail silence, clamping, and invalid thresholds.
- `FixedBucketHistogramBuilder` — histogram bucket boundaries.
- `HumanReadableDurationFormatter` — duration formatting.
- `ReportMetrics` — success rate and compile-to-run ratio.
- `TelemetryJournal` and `InteractionJournal`.
- `ReportEventSink` and `ReportInteractionObserver`.
- Report sections and chart renderers.
- `PdfBoxWriter`.
- `PdfReportGenerator` — report page-count behaviour.
- `TelemetryReportFacade` — end-to-end PDF creation.

The end-to-end report test writes a real PDF and reads it back with PDFBox to verify report values and page count. This checks more than whether a file was created: it also checks selected content in the generated document.

## 4. Test execution instructions

Run the following commands from the root directory of the Maven project.

### Run the full JUnit suite

```bash
mvn clean test
```

### Generate the JaCoCo coverage report

The project build is configured to generate the JaCoCo report as part of the Maven test lifecycle. After the test command completes, open:

```text
target/site/jacoco/index.html
```

On macOS, it can be opened from the project directory with:

```bash
open target/site/jacoco/index.html
```

### Package the extension after testing

```bash
mvn clean package
```

Confirm that Maven ends with `BUILD SUCCESS` and that the extension JAR exists in the `target` directory.

## 5. Recorded automated test results

<badge color="success">Recorded development run</badge>

The development records for the merged test work report the following result:

| Measure | Recorded result |
|---|---:|
| JUnit tests executed | 337 |
| Test failures | 0 |
| Test errors | 0 |
| Instruction coverage | 96% |
| Branch coverage | 91% |
| Stated coverage target | 75%+ |

The recorded test additions included 16 PDF-report test files, covering report aggregators, idle-time calculations, histograms and formatting, journals and sinks, PDF output, chart rendering, and end-to-end report generation.

**Important qualification:** These are recorded development results, not a claim that the current local checkout has just been tested. Re-run `mvn clean test` and regenerate the JaCoCo report from the final merged `main` branch before submitting or presenting these figures. If the results differ, replace this table with the fresh output.

## 6. Coverage exclusions and interpretation

The recorded JaCoCo calculation excludes:

- `adapter/**`
- `HelloExtension`
- `App`

These components call the BlueJ API directly and cannot be exercised by the standalone unit-test environment used for the reported coverage run. The internal logic behind the adapters—such as trackers, event models, interaction components, mapping, aggregation, serialisation, and reporting—is tested independently where possible.

The coverage percentages must always be reported together with these exclusions. The 96% instruction and 91% branch figures are for the configured coverage scope, not a claim that every line of the complete BlueJ extension is covered.

## 7. Known test-suite caveat

A development working-tree note records that the `TelemetryReportFacadeTest` test named `exportCreatesMissingParentDirectories` was temporarily disabled by commenting out its `@Test` annotation.

Before treating the test suite as final:

1. Inspect the current `TelemetryReportFacadeTest`.
2. Determine whether the test has been restored or whether the underlying issue has been resolved.
3. Re-enable the test when appropriate.
4. Run `mvn clean test` again.
5. Update the test count and coverage figures from that final run.

This caveat should not be hidden when reporting test status. A previously recorded 337-test result does not by itself prove that a later working-tree version still runs the same tests.

## 8. Manual evaluation in BlueJ

Automated tests verify internal behaviour, but the extension must also be exercised inside BlueJ.

A practical manual test sequence is:

| Step | Action in BlueJ | Expected observation |
|---|---|---|
| 1 | Open a Java project | Project-open lifecycle telemetry |
| 2 | Edit a class | Class state change and interaction activity where supported |
| 3 | Compile valid code | Successful compilation event |
| 4 | Introduce a syntax or unresolved-symbol error and compile | Failed compile attempt with an error classification |
| 5 | Correct the error and compile again | Successful compile attempt |
| 6 | Run a method that completes normally | Normal execution outcome |
| 7 | Run a method that throws an exception | Exceptional execution outcome |
| 8 | Run a long-running method and terminate it | Terminated execution outcome, where the BlueJ callback reports it |
| 9 | Continue editing and pause | Interaction observations used for active/idle analysis |
| 10 | Close the project | Project-close event and configured JSON/PDF export behaviour |

Inspect the generated JSON and PDF files after the session. Compare their contents with the actions performed during the test. Do not expect the execution listener to provide exception messages or general program console output.

## 9. Evaluation against project objectives

| Project objective | Evaluation evidence |
|---|---|
| Record project and class lifecycle activity | Lifecycle listener tests and manual project/class operations in BlueJ |
| Record editor interaction activity | Interaction source, monitor, observer, and idle-classifier tests |
| Track compilation activity | Compile tracker and classifier tests, including multi-error attempts |
| Track execution outcomes | Execution tests for normal, exceptional, and terminated outcomes |
| Export structured telemetry | JSON serialiser and session exporter tests |
| Produce session summaries | Summary builder and metrics aggregation tests |
| Generate PDF reports | PDF writer, section, chart, and facade tests, including PDF read-back |
| Apply object-oriented design | Use of interfaces, separation of responsibilities, and documented design patterns |
| Maintain software quality | JUnit 5 suite and JaCoCo coverage report |

The evaluation should be supported by the current test output, the current coverage report, and evidence from a manual BlueJ run. The recorded metrics are useful evidence, but they should be refreshed against the final submitted build.

## 10. Team contributions to testing and evaluation

| Contributor | Testing and quality-assurance responsibility |
|---|---|
| **Mohammed Oves Kalam** | Overall unit testing and quality assurance using JUnit; tests for lifecycle and execution behaviour and coordination of test quality |
| **Reon Toney** | Tests for editor interaction components and PDF reporting, including metrics, idle-time calculations, chart/report components, PDF writing, and end-to-end PDF output |
| **Josiah Alexis** | Tests for compilation classification/tracking, event models and mapping, JSON serialisation, session summaries, collectors, composite sinks, and project-specific export |

## 11. Evidence to include before final submission

To make the testing evidence easy to verify, include or link to:

- The final `mvn clean test` output showing the actual test count, failures, and errors.
- The generated JaCoCo report (`target/site/jacoco/index.html`) or screenshots of its summary.
- The exact coverage exclusions used by the build.
- A sample JSON export from a test session, with any student-identifying information removed or replaced.
- A generated PDF report from a test session.
- A short manual test record showing the BlueJ actions and corresponding telemetry outcomes.
- The project demonstration video, once uploaded.

Do not commit machine-specific output paths or private student data as sample evidence. Use representative test data that can be shared safely.

---

**Related Wiki pages:** [Home](Home) · [Introduction](Introduction) · [API Reference](API-Reference) · [Design](Design) · [How to Run](How-to-Run)
