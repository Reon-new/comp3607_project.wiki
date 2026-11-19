# Design

**Course:** COMP3607 – Object Oriented Programming II  
**Project:** BlueJ Telemetry Analytics Extension  
**Group:** 30

## 1. Design overview

The project is designed as a modular BlueJ extension that collects telemetry from a student's programming session, processes the events, and produces two main outputs:

1. A structured JSON file saved in the relevant BlueJ project directory.
2. A PDF report containing summaries, charts, and activity information.

The design separates BlueJ-specific integration from the internal event model, data processing, and output generation. This helps keep the core logic easier to test and reduces the dependency of internal components on the BlueJ user interface.

The system is organised around feature areas: lifecycle tracking, compilation tracking, execution tracking, editor interaction monitoring, event collection and mapping, JSON export, and PDF reporting.

## 2. High-level architecture

The system follows an event-driven architecture. BlueJ callbacks and editor activity sources produce observations. These are converted into internal telemetry events, collected, and distributed to the required output components.

```mermaid
flowchart TD
    A[BlueJ API and Editor Activity] --> B[Telemetry Adapters and Interaction Sources]
    B --> C[Internal Telemetry Events]
    C --> D[Event Collection and Mapping]
    D --> E[Composite Event Sink]
    E --> F[JSON Collection and Export]
    E --> G[PDF Reporting Journal]
    E --> H[Console / Diagnostic Output]
    F --> I[Project Telemetry JSON]
    G --> J[Metrics and Report Sections]
    J --> K[PDF Writer]
    K --> L[Telemetry PDF Report]
```

### Main architectural layers

| Layer | Responsibility |
|---|---|
| BlueJ integration | Receives lifecycle, compilation, and execution callbacks from BlueJ |
| Interaction monitoring | Observes editor activity through keyboard and file-watching sources |
| Event model | Represents observations as structured telemetry events |
| Collection and mapping | Collects events and maps feature-specific event types into the common output representation |
| Export and reporting | Produces JSON data and PDF reports |
| Testing | Verifies internal behaviour, aggregation, serialisation, export, and report generation |

The diagram is a logical view of the design. It does not imply that every class communicates directly with every other class; the implementation uses the interfaces, observers, adapters, and sinks described below.

## 3. Event lifecycle and data flow

A typical telemetry event follows this sequence:

1. **Observation:** BlueJ reports an event through a listener, or an editor source observes an interaction.
2. **Adaptation:** The BlueJ-facing adapter or interaction component translates the observation into the extension's internal representation.
3. **Collection:** The event is passed into the telemetry event pipeline and collected.
4. **Mapping:** The appropriate mapper converts the event into the stable representation needed for serialisation.
5. **Distribution:** The configured event sinks receive the event.
6. **Output:** The JSON exporter and PDF reporting components use the collected information to produce their respective outputs.

The JSON and PDF outputs serve different purposes. JSON preserves structured session and event data for later inspection or processing. The PDF presents aggregated information in a human-readable report.

## 4. Main design components

### 4.1 BlueJ integration and lifecycle tracking

The BlueJ integration layer listens for supported project, class, compilation, and execution callbacks. It translates external API information into internal events rather than allowing the rest of the system to depend directly on BlueJ callback types.

Project and class lifecycle tracking records project open/close and supported class changes. The implementation must account for API gaps: project creation/deletion is not directly reported by the relevant BlueJ callbacks, and class creation is inferred when a class is first observed.

Execution tracking uses BlueJ's invocation-finished callback to record constructor and method outcomes. The callback distinguishes normal, exceptional, and terminated execution. It does not provide exception type/message or general program console output, so those details are not treated as guaranteed telemetry.

### 4.2 Compilation tracking

Compilation tracking is split into:

- `BlueJCompileAdapter`, which receives BlueJ compilation callbacks and forwards relevant results.
- `CompileTracker`, which manages compile attempts and creates compile events.
- `CompileErrorClassifier`, which classifies compiler messages into stable codes and categories.
- `CompileEvent`, which represents the result in the internal event model.

A compile attempt can produce several error events. Those error events share the same attempt identifier, allowing summaries to count attempts separately from individual errors.

### 4.3 Editor interaction monitoring

The interaction subsystem separates activity sources from the logic that interprets and distributes observations.

- `KeyboardSource` observes keyboard activity.
- `FileWatchSource` observes relevant file activity.
- `EditorTelemetry` coordinates source startup and project-level monitoring.
- `InteractionMonitor` coordinates monitoring.
- `InteractionObserver` provides the observer contract.
- `TelemetryInteractionObserver` forwards selected interaction information into telemetry.
- `IdleClassifier` and `ThresholdIdleClassifier` support active/idle classification.

This design makes it possible to add or replace an interaction source without rewriting the event model or report aggregation logic.

The interaction design is privacy-conscious: ordinary keystrokes are filtered, and typed key text is not written into the JSON telemetry output.

### 4.4 Event collection and distribution

The event pipeline uses a common sink abstraction so event producers do not need to know every output destination.

`CompositeSink` forwards events to multiple configured sinks. The documented destinations include the JSON event collector, the PDF reporting journal, and console/diagnostic output. Sink isolation prevents an exception in one destination from automatically blocking the others.

This separation also makes the event pipeline easier to test: a component can be tested with a test sink rather than requiring a live BlueJ session or a real output file.

### 4.5 JSON export

The JSON export subsystem is responsible for stable, structured session output.

`TelemetryJsonSerialiser` produces a schema containing session metadata and timestamped events. `EventCollector` stores the collected events, while `SummaryBuilder` and `SessionSummary` provide aggregated session information.

`SessionExporter` writes the relevant session data into the corresponding BlueJ project directory. `ProjectDirectoryTracker` and `BlueJProjectDirAdapter` connect export behaviour to project directory and lifecycle information.

The export design keeps project data separate: an export for one project should contain only that project's events. Empty sessions do not produce a telemetry file, and unchanged data can be skipped.

### 4.6 PDF reporting

The PDF reporting subsystem is coordinated through `TelemetryReportFacade`. It brings together telemetry and interaction information, metrics, charts, and report output.

The report is assembled from reusable sections and drawing commands. The documented section components include:

- `SummarySection`
- `ChartsSection`
- `TimelineSection`
- `QualityTableSection`
- `SessionEndSection`

The command components encapsulate PDF operations such as writing titles, paragraphs, tables, images, page breaks, and active/idle bars. `PdfBoxWriter` handles PDFBox-based output.

Metrics and chart components calculate and present information such as compilation outcomes, error frequencies, run outcomes, class progression, active/idle time, and fixed-bucket histograms. Duration formatting converts time values into human-readable strings.

## 5. Object-oriented design principles

The implementation uses object-oriented separation of responsibilities to keep the system maintainable and testable.

### Single Responsibility Principle (SRP)

Classes are divided according to focused responsibilities. For example:

- `CompileErrorClassifier` classifies compiler messages.
- `CompileTracker` manages compile attempts.
- `TelemetryJsonSerialiser` serialises telemetry.
- `SessionExporter` handles writing JSON files.
- `PdfBoxWriter` handles PDF output.
- Report section classes construct individual parts of the report.

This avoids placing event collection, classification, serialisation, and report rendering into one large class.

### Open/Closed Principle (OCP)

Strategy-based components allow behaviour to be extended by adding a new implementation rather than rewriting a central conditional block. The event mapper strategies and classification rules support this approach.

### Liskov Substitution Principle (LSP)

Components that implement common contracts, such as event sinks, event mappers, interaction sources, and observers, should be usable through those contracts without requiring callers to know their concrete implementation.

### Interface Segregation Principle (ISP)

The design uses focused contracts for distinct roles, including `EventSink`, `EventMapper`, `InteractionSource`, and `InteractionObserver`. A component should depend on the operations it needs rather than a broad interface containing unrelated responsibilities.

### Dependency Inversion Principle (DIP)

Higher-level processing is separated from concrete BlueJ callbacks and output mechanisms through internal contracts and adapters. This allows core logic to be tested with substitutes and reduces direct dependencies on external APIs.

## 6. Design patterns

The project uses multiple design patterns to structure its object-oriented implementation. The patterns below are supported by the documented component design.

| Pattern | Where it is applied | Design benefit |
|---|---|---|
| **Adapter** | BlueJ-facing components such as `BlueJCompileAdapter` and `BlueJProjectDirAdapter` | Converts external BlueJ callbacks and information into interfaces understood by the internal system |
| **Observer** | Interaction sources and `InteractionObserver` implementations | Allows observers to receive activity notifications without coupling sources to specific consumers |
| **Strategy** | Event mapper implementations and compile classification rules | Encapsulates interchangeable mapping/classification behaviour |
| **Factory** | `EventMappers` and `ReportSectionFactory` | Centralises selection or creation of the appropriate mapper or report section |
| **Composite** | `CompositeSink` | Treats multiple event destinations as one sink while forwarding events to each destination |
| **Builder** | `SummaryBuilder` and `ReportBuilder` | Separates construction of summary/report objects from the components that use them |

**Singleton is not used as a required design pattern.** The project design uses the patterns above to meet the object-oriented design requirement without relying on Singleton.

## 7. Error handling and resilience

The design includes defensive handling at integration and output boundaries:

- BlueJ adapter callbacks protect the BlueJ application from telemetry-processing failures.
- Unknown or incomplete compiler information is represented through fallback classification rather than being discarded.
- Compile results that arrive without a previously recorded start are still assigned an attempt identifier.
- `CompositeSink` isolates sink failures so one destination does not prevent delivery to other destinations.
- JSON and PDF export are triggered through lifecycle/termination integration, with failures handled so a reporting error does not crash BlueJ.
- Missing execution details are handled defensively rather than assumed to be present.

## 8. Privacy and data integrity considerations

The interaction subsystem is designed to capture activity patterns rather than student-authored text. Ordinary keystrokes are filtered, and key text is not included in JSON telemetry.

The JSON design uses a stable schema version and includes both ISO timestamps and epoch-millisecond timestamps. Consistent event fields support downstream processing, while event-specific fields preserve the information relevant to each event type.

Project-specific export is important for data integrity: each project's output should contain only events associated with that project.

## 9. Testing considerations arising from the design

The architecture supports testing internal components independently of the BlueJ graphical environment. Unit tests can exercise trackers, classifiers, event mappers, collectors, summaries, serialisers, exporters, report metrics, and PDF generation with controlled inputs.

BlueJ-dependent adapters and extension entry points require an appropriate BlueJ environment for direct integration testing. Their internal logic is separated where possible so that most behaviour can still be verified through unit tests.

The development records report a test run of 337 tests with no failures or errors, 96% instruction coverage, and 91% branch coverage. The coverage calculation excluded BlueJ-dependent adapter/entry-point classes. These are historical results; re-run the test suite on the final merged branch before presenting them as the final project result.

## 10. Design limitations

The design is constrained by the information available from the BlueJ API:

- Project creation and deletion are not directly observable through the lifecycle callbacks used.
- Class creation is inferred from first observation.
- Execution callbacks identify exceptional completion but do not provide exception class or message.
- The invocation listener does not expose general student-program console output.
- Interaction telemetry intentionally excludes typed key text.

These limitations should be considered when interpreting the generated reports and when demonstrating the extension.

## 11. Contributor responsibility

| Contributor | Design areas |
|---|---|
| **Mohammed Oves Kalam** | Project/class lifecycle tracking, execution tracking, and overall unit testing and quality assurance |
| **Reon Toney** | Editor interaction monitoring, interaction sources/observers, idle classification, and PDF report architecture/export |
| **Josiah Alexis** | Compilation tracking/classification, event collection and mapping, JSON serialisation/export, summaries, and project directory export integration |

---

**Related Wiki pages:** [Home](Home) · [Introduction](Introduction) · [API Reference](API-Reference) · [How to Run](How-to-Run) · [Testing and Evaluation](Testing-and-Evaluation)

