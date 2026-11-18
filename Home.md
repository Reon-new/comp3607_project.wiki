# COMP3607 Group 30 --- BlueJ Telemetry Analytics Plugin

Welcome to the GitHub Wiki for **Group 30's COMP3607 Object Oriented
Programming II project** at The University of the West Indies,
St. Augustine (Semester 1, 2026/2027).

This project develops a Java-based BlueJ extension that collects and
analyses telemetry generated during Java programming sessions. The
extension is intended to capture relevant student development activity
in BlueJ and use the collected data to produce structured telemetry
output and session reports.

## Project at a Glance

  Item                Details
  ------------------- --------------------------------------------------
  Course              COMP3607 --- Object Oriented Programming II
  Institution         The University of the West Indies, St. Augustine
  Semester            2026/2027 Semester 1
  Group               30
  Application         BlueJ telemetry analytics extension
  Main technologies   Java, BlueJ Extensions API, Maven, JUnit 5
  Data outputs        JSON telemetry and PDF session report

## Project Objectives

The project aims to provide a software tool that:

-   Collects relevant activity from Java programming sessions in BlueJ.
-   Records project and class lifecycle activity, editor interactions,
    compilation events, and program execution events.
-   Structures collected events as timestamped telemetry data with
    session information.
-   Processes session data into summaries and metrics.
-   Produces JSON data and a PDF report for reviewing programming
    activity.
-   Uses modular object-oriented design, recognised software design
    patterns, and automated testing.

## Main Functional Areas

### 1. Telemetry Collection

The extension is organised around several categories of development
activity:

-   **Project and class lifecycle:** project opening and closing, and
    class creation, modification, renaming, and deletion where supported
    by the BlueJ API.
-   **Editor interactions:** keyboard activity, file changes, and
    idle-time detection.
-   **Compilation events:** successful and unsuccessful compilation
    attempts, including classification of compiler errors.
-   **Execution events:** program and method invocations, including
    normal completion, runtime-exception outcomes, and user-terminated
    executions.

> **Implementation note:** BlueJ's extension API does not expose every
> requested action as a direct event. The implementation therefore uses
> the available callbacks and records only information that can be
> reliably obtained. For example, the API reports an exception outcome
> but does not provide the exception type or message through the
> execution callback. See the relevant API Reference sections for these
> limitations.

### 2. Data Export and Reporting

Collected events are passed through shared event-processing components
and can be used to create:

-   **JSON session data**, containing structured event records and
    session summaries.
-   **PDF reports**, containing report sections, metrics, tables, and
    charts for reviewing collected activity.

### 3. Testing and Quality Assurance

The project uses **JUnit 5** to test internal components independently
of the BlueJ graphical interface. The test areas include event tracking
and mapping, serialisation, aggregation, export behaviour, and other
supporting components.

The project handout specifies a target of at least 75% code coverage and
calls for tests of telemetry parsing/listeners, JSON serialisation, and
report-data aggregation. Actual test and coverage results should be
reported in the [Testing and Evaluation](Testing-and-Evaluation) page
using the results produced by the current project build.

## Project Team and Code Attribution

The following contributors are identified for the implementation areas
documented in this wiki. Each detailed page attributes the relevant
classes and responsibilities to the student who produced them.

  -----------------------------------------------------------------------
  Student                             Documented contribution areas
  ----------------------------------- -----------------------------------
  **Mohammed Oves Kalam**             Project and class lifecycle
                                      tracking; execution-event tracking;
                                      JUnit 5 unit testing and quality
                                      assurance

  **Reon Toney**                      Editor-interaction components; PDF
                                      report/export components and report
                                      presentation support

  **Josiah Alexis**                   Compilation-event tracking and
                                      error classification; JSON
                                      serialisation and session export;
                                      event mapping/refactoring;
                                      supporting editor-event and PDF
                                      wiring
  -----------------------------------------------------------------------

Attribution describes the contribution information supplied by the
project team. The repository's committed source code and Git history
remain the authoritative record of the final implementation.

## Wiki Contents

Use the pages below to understand, build, run, and evaluate the project.

-   **[Introduction](Introduction)** --- project background, scope,
    objectives, users, and system overview.
-   **[API Reference](API-Reference)** --- documented components,
    classes, interfaces, responsibilities, and contributor attribution.
-   **[Design](Design)** --- architecture, event flow, design decisions,
    SOLID principles, and design patterns.
-   **[How to Run](How-to-Run)** --- prerequisites, setup, build,
    installation, and usage instructions.
-   **[Testing and Evaluation](Testing-and-Evaluation)** --- test
    organisation, commands, test data, coverage, and evaluation
    scenarios.
-   **[Home](Home)** --- this landing page.

## Documentation and Accuracy

This wiki documents the intended and implemented behaviour of the
project. Where the BlueJ API imposes limitations, those limitations are
stated rather than implying that unavailable information is captured.
Test counts, coverage percentages, screenshots, and other evaluation
results should match the output from the current checked-out version of
the repository.

For setup and usage, begin with [How to Run](How-to-Run). For technical
details, consult [API Reference](API-Reference) and [Design](Design).
