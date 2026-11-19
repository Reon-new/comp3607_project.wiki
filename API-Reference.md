# API Reference

**Course:** COMP3607 – Object Oriented Programming II  
**Project:** BlueJ Telemetry Analytics Extension  
**Group:** 30

This page documents the main API components, their responsibilities, and how the components work together. Components are grouped by feature area and attributed to the team member responsible for their implementation.

> **Implementation note:** This reference describes the component responsibilities established in the project work and supporting development records. Exact Java method signatures are intentionally omitted where they have not been verified against the current source tree. Consult the source code for the authoritative signatures and package locations.

## 1. API overview

The extension collects telemetry from BlueJ activity and routes events to reporting and export components. Its main feature areas are:

| Feature area | Main responsibility | Contributor |
|---|---|---|
| Project and class lifecycle | Track project opening/closing and class changes | Mohammed Oves Kalam |
| Program execution | Record completed, exceptional, and terminated invocations | Mohammed Oves Kalam |
| Compilation tracking | Classify compilation errors and group errors by compile attempt | Josiah Alexis |
| Editor interactions | Observe editor activity and distinguish active/idle periods | Reon Toney |
| Event model and JSON export | Normalise, collect, summarise, and export telemetry | Josiah Alexis |
| PDF reporting | Aggregate telemetry and generate a PDF report | Reon Toney |
| Unit testing and quality assurance | Verify the system's components and behaviour | Mohammed Oves Kalam, with feature-specific tests from the respective contributors |

## 2. Project and class lifecycle API

**Primary contributor: Mohammed Oves Kalam**

The lifecycle component records changes to BlueJ projects and classes. It uses BlueJ package and class listener callbacks and converts relevant changes into telemetry events.

### Project lifecycle

| BlueJ API callback | Purpose in the extension |
|---|---|
| `PackageListener.packageOpened` | Detects that a BlueJ project/package has been opened |
| `PackageListener.packageClosing` | Detects that a BlueJ project/package is closing |

The BlueJ API provides project/package open and close notifications. It does **not** provide direct project-created or project-deleted callbacks. Therefore, the extension should not describe these events as directly observed project creation/deletion.

### Class lifecycle

| BlueJ API callback | Purpose in the extension |
|---|---|
| `ClassListener.classStateChanged` | Detects class state changes, including transitions associated with editing and compilation |
| `ClassListener.classNameChanged` | Detects a class rename |
| `ClassListener.classRemoved` | Detects removal of a class |

BlueJ does not provide a direct class-created callback in the API used by this project. A class first encountered by the listener can be inferred as newly observed/created by comparing it with the set of classes already seen. This is an inference from the first observed event, not a native BlueJ creation notification.

### Lifecycle event responsibilities

The lifecycle implementation is responsible for:

- Associating observed changes with the relevant project and class.
- Recording project opening and closing.
- Recording class state changes, renames, and removals.
- Handling first-seen classes as inferred creation where supported by the implementation.

## 3. Program execution API

**Primary contributor: Mohammed Oves Kalam**

The execution component records BlueJ constructor and method invocations, including `main` method execution.

### BlueJ integration

`InvocationFinishedListener` is the BlueJ callback used to observe a constructor or method invocation after it finishes. The callback can provide invocation details such as the class, method, object, and parameter information, together with an outcome.

### Execution outcomes

| BlueJ outcome | Meaning | Telemetry interpretation |
|---|---|---|
| `NORMAL_EXIT` | Invocation completed normally | Successful execution |
| `EXCEPTION_EXIT` | Invocation ended because of an exception | Exceptional execution |
| `TERMINATED_EXIT` | Invocation was forcibly stopped | Terminated execution |

The implementation distinguishes execution kinds such as constructor, instance method, static method, main method, and unknown where the available invocation information supports that classification.

### API limitations

- The BlueJ invocation callback reports that an exception occurred, but does not provide the exception type or exception message.
- The BlueJ API used for this integration does not provide general student-program console output.
- A missing method name or incomplete invocation information must be handled defensively; the implementation may represent an unavailable value as unknown.
- The BlueJ debug log is extension diagnostic output and must not be presented as a capture of the student's general program console.

Accordingly, execution telemetry can report invocation outcomes, but it should not claim to capture exception details or arbitrary console output from this listener.

## 4. Compilation tracking API

**Primary contributor: Josiah Alexis**

Compilation tracking converts BlueJ compiler callbacks into structured compile events. It classifies compiler messages and groups errors that belong to the same compile attempt.

### `BlueJCompileAdapter`

**Responsibility:** Connects BlueJ's compilation listener API to the extension's internal compilation tracker.

Key behaviour:

- Implements BlueJ's `CompileListener`.
- Forwards relevant compile results to the tracker.
- Ignores warnings and automatic compilation events where they are not intended to represent a user compile attempt.
- Derives the project name from the source folder when available.
- Protects BlueJ from failures in telemetry processing by handling exceptions at the adapter boundary.

### `CompileTracker`

**Responsibility:** Maintains compile-attempt state and emits compile events.

Key behaviour:

- Assigns an identifier to each compile attempt.
- Associates multiple compiler errors from one attempt with the same attempt identifier.
- Emits one success event for a successful attempt.
- Emits an event for each error in a failed attempt.
- Provides a fallback for errors whose details cannot be classified.
- Handles a result that arrives without a previously observed start by assigning an identifier rather than losing the result.

Compile totals in summaries are counted by compile attempt, not by the number of individual error rows.

### `CompileErrorClassifier`

**Responsibility:** Maps BlueJ compiler text to stable, javac-like error codes and broader categories.

Known classifications include:

| Error code | Category | General meaning |
|---|---|---|
| `cant.resolve` | `SYMBOL` | A referenced symbol cannot be resolved |
| `expected` | `SYNTAX` | The compiler expected a syntactic element |
| Other recognised or fallback cases | `TYPE` or `OTHER` | Type-related or other compilation issue |

The classifier uses `ClassificationRule` components to organise matching rules. Unmatched messages are handled through the fallback category rather than being silently discarded.

### `CompileEvent`

**Responsibility:** Immutable representation of a compilation result.

The event model provides success and error creation paths. It carries the information needed to identify the compile attempt and describe the result, including classification details for errors.

### `ClassificationRule`

**Responsibility:** Represents a rule used by `CompileErrorClassifier` to recognise compiler-message patterns and assign a code/category.

## 5. Editor interaction API

**Primary contributor: Reon Toney**

The interaction subsystem observes editor activity through separate input sources and forwards meaningful interaction events to observers. It is designed to record activity patterns rather than the content of what a student types.

### `EditorTelemetry`

**Responsibility:** Coordinates editor telemetry sources and their lifecycle.

Key behaviour:

- Starts the keyboard source once.
- Manages a file-watching source for each relevant project.
- Coordinates project open/close handling for interaction monitoring.
- Connects interaction sources to the interaction recording/observer pipeline.

### `InteractionRecorder`

**Responsibility:** BlueJ-facing entry point for starting and connecting interaction recording.

It provides the integration point through which the extension connects editor interaction monitoring to the rest of the telemetry system.

### `InteractionMonitor`

**Responsibility:** Coordinates interaction sources and monitors activity over time.

It receives observations from the configured sources and makes them available to the observer pipeline.

### Interaction sources and contracts

| Component | Responsibility |
|---|---|
| `InteractionSource` | Common contract for a source of editor interaction observations |
| `KeyboardSource` | Observes keyboard activity without retaining typed text in exported telemetry |
| `FileWatchSource` | Observes relevant file activity |
| `InteractionObserver` | Observer contract for receiving interaction events |
| `InteractionEvent` | Represents an interaction observation |
| `InteractionTelemetryEvent` | Adapts/wraps interaction information for the telemetry event pipeline |

### Interaction observers

| Component | Responsibility |
|---|---|
| `TelemetryInteractionObserver` | Converts selected interaction observations into telemetry events; filters ordinary keystrokes and file-edit noise according to the interaction rules |
| `ConsoleLoggingObserver` | Provides a console-oriented observer for interaction diagnostics |

### Idle classification

| Component | Responsibility |
|---|---|
| `IdleClassifier` | Contract for deciding whether a period represents idle time |
| `ThresholdIdleClassifier` | Implements threshold-based idle classification |

The interaction subsystem supports active/idle analysis. It does not need to retain the actual text typed by the student. The privacy-oriented implementation filters ordinary keystrokes and does not place key text into the JSON telemetry output.

> **Repository status reminder:** Confirm the current branch before describing every editor-interaction class as merged or present in `main`. Development notes indicate that some editor-interaction changes were still being checked against `main` at the time they were recorded.

## 6. Event collection, mapping, and JSON export API

**Primary contributor: Josiah Alexis**

This feature area provides a stable event model and exports session data as JSON.

### `EventCollector`

**Responsibility:** Thread-safe collection of telemetry events during a session.

It provides a central collection point for events before they are summarised or exported.

### `EventSink` and `CompositeSink`

**Responsibility:** Define and coordinate event destinations.

`CompositeSink` forwards an event to multiple sinks, including the JSON event collector, PDF journal, and console output. Sink failures are isolated so that a problem in one destination does not prevent the other destinations from receiving the event.

### Event mapping

The mapper strategy separates event conversion by event type.

| Component | Responsibility |
|---|---|
| `EventMapper` | Common mapping strategy contract |
| `CompileEventMapper` | Maps compilation events |
| `ExecutionEventMapper` | Maps execution events |
| `LifecycleEventMapper` | Maps project/class lifecycle events |
| `InteractionEventMapper` | Maps editor interaction events |
| `EventMappers` | Factory for obtaining the appropriate mapper |

This design avoids relying on a growing chain of event-type checks in one central mapper.

### `TelemetryJsonSerialiser`

**Responsibility:** Serialises session telemetry into a stable JSON structure.

The documented JSON structure contains:

- `schemaVersion` — identifies the JSON schema version.
- `session` — session-level metadata and summary information.
- `events` — the timestamped event records.

Session summary information includes a student ID placeholder, start/end times, duration, compile totals, successful/failed compile counts, run counts, runtime-exception counts, error counts by category, and compile intervals.

Event records use common fields such as event type, ISO timestamp, epoch-millisecond timestamp, and target, together with event-specific fields.

The serialiser uses ordered maps to keep output structure predictable.

### Summary components

| Component | Responsibility |
|---|---|
| `SessionSummary` | Represents aggregated session-level information |
| `SummaryBuilder` | Builds a session summary from collected events |

The summary counts compilation attempts rather than counting each error row as a separate attempt. It also represents all four compilation error categories and calculates intervals between compile-attempt start times.

### Project-specific JSON export

| Component | Responsibility |
|---|---|
| `SessionExporter` | Writes the session JSON file into the relevant project folder |
| `ProjectDirectoryTracker` | Tracks project directory/lifecycle information needed for export |
| `BlueJProjectDirAdapter` | Connects project directory tracking to BlueJ project callbacks |

The exporter writes a file named in the form `telemetry-<session start>.json` into the relevant project folder. It exports only that project's events, does not create a file for an empty session, overwrites the corresponding output when required, and can skip unchanged data.

Project-close handling and extension termination trigger export. The listener ordering was adjusted so that the `PROJECT_CLOSED` event is included in the JSON file written when a project closes.

## 7. PDF reporting API

**Primary contributor: Reon Toney**

The PDF reporting subsystem aggregates telemetry and interaction data, builds report sections and charts, and writes a PDF report.

### `TelemetryReportFacade`

**Responsibility:** Main facade for producing a telemetry report.

It coordinates telemetry and interaction data, metrics, charts, and PDF export. It supports delegate/custom configurator construction so that report generation can be configured without exposing every internal reporting step to the caller.

### Journals and report sinks

| Component | Responsibility |
|---|---|
| `ReportEventSink` | Receives telemetry events for the PDF reporting pipeline |
| `ReportInteractionObserver` | Receives interaction observations for report generation |
| `TelemetryJournal` | Retains telemetry data needed by the report |
| `InteractionJournal` | Retains interaction data needed for active/idle analysis |

### Report construction

| Component | Responsibility |
|---|---|
| `ReportBuilder` | Coordinates the construction of the report |
| `ReportCommand` | Common command abstraction for PDF drawing operations |
| `PdfBoxWriter` | Performs PDF output using PDFBox |
| `ReportSectionFactory` | Creates the report sections |

The PDF command components include:

- `TitleCommand`
- `ParagraphCommand`
- `TableCommand`
- `ImageCommand`
- `PageBreakCommand`
- `ActiveIdleBarCommand`

Each command encapsulates a particular report-writing operation.

### Report sections

The report is divided into focused sections:

| Section component | Responsibility |
|---|---|
| `SummarySection` | Presents session summary information |
| `ChartsSection` | Presents visual summaries and charts |
| `TimelineSection` | Presents the progression of activity over time |
| `QualityTableSection` | Presents compilation/quality metrics |
| `SessionEndSection` | Presents session-ending information |

These section components are located in the PDF exclusion/report-section area of the project structure as described in the development notes. Confirm the exact package path in the current repository before linking directly to source files.

### Metrics, charts, and formatting

The reporting implementation includes components for:

- Aggregating compilation totals and error frequency by category.
- Aggregating run outcomes and class progression/timeline information.
- Calculating active and idle time so the two values reconcile with session duration.
- Calculating idle periods using a threshold, including tail silence and clamping behaviour.
- Building fixed-bucket histograms.
- Formatting durations for human-readable display.
- Calculating report metrics such as success rate and compile-to-run ratio.
- Rendering pie, bar, and line charts.

The report exporter was tested with generated PDF output, including reading the resulting PDF back with PDFBox to check report values and page count.

## 8. Extension integration

The BlueJ-facing extension entry point connects the feature areas to the BlueJ lifecycle.

The extension wiring described in the development records includes:

- Registering lifecycle, compilation, and execution listeners.
- Starting editor telemetry through the interaction integration.
- Sending telemetry events to the configured sinks.
- Triggering JSON export when a project closes and when the extension terminates.
- Triggering PDF export on project close and extension termination.
- Handling export failures so a reporting problem does not crash BlueJ.

The exact extension entry-point class and method signatures should be confirmed from the current source tree before adding source links here.

## 9. Testing API and quality assurance

**Primary contributor for the overall JUnit test suite: Mohammed Oves Kalam.** Feature-specific tests were also added by the contributors responsible for the corresponding components.

The documented test classes include:

| Test class | Main area verified |
|---|---|
| `CompileErrorClassifierTest` | Compiler message classification |
| `CompileTrackerTest` | Compile attempts, identifiers, and result handling |
| `CompileEventTest` | Compile event representation and factories |
| `SessionSummaryTest` | Session summary model |
| `SummaryBuilderTest` | Aggregation and summary calculations |
| `TelemetryJsonSerialiserTest` | JSON schema and serialisation |
| Mapper tests | Event mapping strategies |
| `SessionExporterTest` | Project-specific JSON export behaviour |
| `ProjectDirectoryTrackerTest` | Project directory/lifecycle tracking |
| `CompositeSinkTest` | Fan-out and sink failure isolation |
| `EventCollectorTest` | Event collection |
| Interaction event tests | Interaction event model and conversion |
| `TelemetryReportFacadeTest` | PDF report facade and end-to-end report output |
| `PdfBoxWriterTest` | PDF writing behaviour |

A development test run recorded **337 tests, 0 failures, and 0 errors**, with **96% instruction coverage and 91% branch coverage**. The recorded coverage calculation excluded `adapter/**`, `HelloExtension`, and `App`, which call the BlueJ API directly and require a BlueJ environment. Treat these figures as a historical development result, not a guarantee about the current checkout. Re-run the tests and coverage report on the final merged `main` branch before using the figures as final submission evidence.

## 10. API limitations and responsible interpretation

The following limitations are important when interpreting the telemetry:

1. **Project creation/deletion:** The BlueJ integration observes project open/close, not direct project creation/deletion callbacks.
2. **Class creation:** Class creation is inferred when a class is first observed; there is no direct class-created callback in the API used.
3. **Exception details:** The invocation callback reports exceptional termination but does not provide the exception class or message.
4. **Console output:** The invocation listener does not provide general student-program console output.
5. **Editor privacy:** The interaction pipeline is intended to capture activity patterns, not the actual text typed by a student.
6. **BlueJ-dependent adapters:** Some integration classes require BlueJ and are not included in the same standalone unit-test coverage calculation as the internal logic.

These limitations should be reflected in demonstrations, reports, and project claims so that the documentation describes what the extension actually observes.

## 11. Contributor attribution

| Contributor | API areas documented on this page |
|---|---|
| **Mohammed Oves Kalam** | Project/class lifecycle tracking, execution tracking, overall JUnit testing and quality assurance |
| **Reon Toney** | Editor interaction monitoring, interaction sources and observers, idle classification, PDF reporting and PDF export |
| **Josiah Alexis** | Compilation tracking and classification, event collection and mapping, JSON serialisation/export, session summaries, project directory export integration |

---

**Related Wiki pages:** [Home](Home) · [Introduction](Introduction) · [Design](Design) · [How to Run](How-to-Run) · [Testing and Evaluation](Testing-and-Evaluation)
