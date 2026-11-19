# Introduction

## 1. Background

BlueJ is an educational programming environment commonly used when
learning Java. During a programming session, a student may create and
edit classes, compile source code, correct errors, run programs, and
interact with the editor. Reviewing only the final source code does not
show the sequence of actions that took place while the student was
developing a solution.

**Group 30's COMP3607 project** develops a Java-based BlueJ extension
that collects selected development-activity events and organises them as
telemetry. The collected information can then be processed into
structured JSON data and a PDF session report.

The project is developed for COMP3607 Object Oriented Programming II at
The University of the West Indies, St. Augustine, during Semester 1 of
the 2026/2027 academic year.

## 2. Problem Statement

An instructor or reviewer may need more information than the final
program outcome to understand a student's development process. For
example, it can be useful to know whether a student repeatedly attempted
compilation, encountered errors, modified classes, ran a program, or
spent time actively editing.

The project aims to provide a consistent way to record selected
programming-session events and summarise them for later review. The
system is intended to support analysis of development activity;
telemetry should not be interpreted as a complete record of every
thought or action performed by a student.

## 3. Project Aim

The aim is to design and implement a BlueJ extension that collects
relevant Java programming-session telemetry, processes the events, and
generates structured data and a readable report.

## 4. Objectives

The project objectives are to:

1.  Capture relevant project and class lifecycle activity.
2.  Record selected editor interactions, including activity and
    idle-time information.
3.  Track compilation attempts and distinguish successful compilations
    from compilation errors.
4.  Record program and method execution outcomes, including normal
    completion, runtime-exception outcomes, and user-terminated
    executions.
5.  Convert collected telemetry into a timestamped JSON structure with
    session information.
6.  Aggregate event data into useful session metrics and report
    sections.
7.  Generate a PDF report containing summaries and visual or tabular
    information.
8.  Apply object-oriented design principles and design patterns to keep
    the implementation modular.
9.  Use automated JUnit 5 tests to validate internal components
    independently of the BlueJ graphical interface.

## 5. Scope

### 5.1 Included in the project

  -----------------------------------------------------------------------
  Area                                Scope
  ----------------------------------- -----------------------------------
  Project and class lifecycle         Tracking project opening/closing
                                      and class creation, modification,
                                      renaming, and deletion where the
                                      BlueJ API provides sufficient event
                                      information or a documented
                                      inference can be made

  Editor interactions                 Capturing selected keyboard and
                                      file-change activity, coordinating
                                      interaction sources, and
                                      identifying idle periods

  Compilation events                  Recording compile attempts and
                                      success/failure outcomes, and
                                      classifying compiler errors

  Execution events                    Recording
                                      constructor/method/program
                                      invocations and their completion,
                                      exception, or termination outcomes

  JSON export                         Serialising session metadata, event
                                      records, and derived summaries into
                                      a structured JSON document

  PDF reporting                       Aggregating telemetry and
                                      generating a PDF report with report
                                      sections, metrics, tables, and
                                      charts

  Quality assurance                   Testing internal components with
                                      JUnit 5 and evaluating test
                                      coverage
  -----------------------------------------------------------------------

### 5.2 Outside the guaranteed scope / implementation limitations

The BlueJ Extensions API does not expose every desired action as a
direct, complete event. The implementation must therefore distinguish
directly observed information from inferred or unavailable information.

-   **Project creation and deletion:** lifecycle tracking is based on
    project open/close callbacks. These callbacks do not constitute
    direct notifications that a project was newly created or permanently
    deleted.
-   **Class creation:** where no direct class-created callback is
    available, the implementation can identify a class the first time it
    is observed by the relevant tracking logic. This is an inference
    based on observation, not a dedicated BlueJ creation event.
-   **Class modification:** class-state changes, such as becoming
    uncompiled after an edit and later being compiled, are used to
    represent modification activity. This is not a record of every
    keystroke or every intermediate edit.
-   **Execution exception details:** the execution callback can identify
    an exception outcome, but the BlueJ API information used by the
    tracker does not reliably provide the exception type or message.
-   **Console output:** the execution callback does not provide a
    general console-output stream. Any console summary must therefore be
    limited to information actually available through the implemented
    mechanism; the project should not claim complete console capture
    unless separately demonstrated.
-   **Editor privacy:** editor interaction telemetry is intended to
    record interaction metadata rather than the student's typed source
    text. The JSON output must not contain raw key text.

These limitations are important when interpreting reports. An event that
the API does not expose cannot be treated as proof that the
corresponding action did not occur.

## 6. Intended Users

The main intended users are:

-   **Students/developers:** use BlueJ as usual while the extension
    records supported development activity.
-   **Instructors or evaluators:** inspect generated session data and
    reports to understand selected aspects of the development process.
-   **Project maintainers:** build, test, and extend the telemetry
    components.

## 7. Expected Outputs

The system is designed to produce two principal output formats.

### 7.1 JSON telemetry file

The JSON output stores structured session information and telemetry
events. The documented serialisation design includes a schema version,
session information, and an ordered collection of events. Session-level
information may include timestamps, duration, compilation totals, run
totals, runtime-exception counts, error-category counts, and compile
intervals, subject to the data available for that session.

Each event contains common identifying information such as its event
type, timestamp, and target, together with fields specific to the event
category.

### 7.2 PDF session report

The PDF report presents selected session information in a human-readable
form. The report implementation includes report sections, metrics,
tables, and chart support. The documented report components include
summary, charts, timeline, quality-table, and session-end sections. The
exact values displayed depend on the events collected for the session.

## 8. Quality and Engineering Expectations

The implementation is expected to follow sound software engineering
practices:

-   Use modular classes with clear responsibilities.
-   Separate BlueJ-specific adapters/listeners from internal
    event-processing logic where practical.
-   Use stable event models and a consistent serialisation structure.
-   Handle failures defensively so telemetry or export errors do not
    disrupt the BlueJ programming environment.
-   Test internal logic independently of the BlueJ GUI.
-   Maintain traceable documentation that identifies the student
    responsible for each documented contribution.

The project handout calls for JUnit 5 test suites and gives a minimum
code-coverage target of 75% or higher. The actual results for the
current repository version are documented separately on [Testing and
Evaluation](Testing-and-Evaluation).

## 9. Team Contributions

  -----------------------------------------------------------------------
  Student                             Main contribution areas
  ----------------------------------- -----------------------------------
  **Mohammed Oves Kalam**             Project and class lifecycle
                                      tracking; execution-event tracking;
                                      the JUnit 5 unit-testing and
                                      quality-assurance work

  **Reon Toney**                      Editor-interaction architecture and
                                      components; PDF report/export
                                      functionality, report commands,
                                      charts, metrics, and report
                                      sections

  **Josiah Alexis**                   Compilation-event tracking and
                                      compiler-error classification; JSON
                                      serialisation and session export;
                                      event-mapping refactoring;
                                      supporting editor-event and PDF
                                      wiring
  -----------------------------------------------------------------------

Individual class-level attribution is provided in the [API
Reference](API-Reference). This table summarises the reported
contribution areas; the repository's committed source and Git history
should be used when confirming the final state of any class or change.

## 10. Guide to the Remaining Documentation

-   [API Reference](API-Reference) describes the important classes,
    interfaces, event models, and their responsibilities, with student
    attribution.
-   [Design](Design) explains the architecture, event flow, design
    decisions, and design patterns.
-   [How to Run](How-to-Run) provides the environment setup, build,
    installation, and execution instructions.
-   [Testing and Evaluation](Testing-and-Evaluation) describes the test
    suite, commands, test coverage, and evaluation scenarios.
