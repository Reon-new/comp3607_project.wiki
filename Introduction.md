# Introduction

## Project purpose

Instructors and students rarely see *how* a program was built, only the final result. This plugin makes the process visible. It collects telemetry from BlueJ as a student works: which projects and classes were created, edited and deleted, when code was compiled, and what happened when it was run. At the end of a session it produces:

- a **JSON file** containing session details and a chronological array of time-stamped events, and
- a **PDF report** (2 to 4 pages) with charts and tables that explain the student's activity.

The plugin is written in Java, built with Maven, uses at least three design patterns (Singleton is not used), follows the SOLID principles and is verified with a JUnit 5 test suite that runs without the BlueJ interface.

## Team and roles

| Member | Role | Contributions |
|---|---|---|
| [YOUR NAME] | Developer: project and class lifecycle, execution events | Shared event interfaces; lifecycle tracker (project open and close, class creation, modification, rename and deletion); execution tracker (constructor calls, instance calls, static calls and `main`, with completed, exception and terminated outcomes); BlueJ adapters and the extension entry class; Maven setup for Java 21, the BlueJ dependency and JUnit 5; `.gitignore`; 32 unit tests for these modules |
| [TEAMMATE 1 NAME] | [Role] | [Contributions] |
| [TEAMMATE 2 NAME] | [Role] | [Contributions] |

## Project scope

The team's agreed scope (Activity 1) is summarised here.

**The plugin captures** IDE state changes through BlueJ's extension API event listeners: project open and close, class creation and deletion, compile start and end, and program execution (object creation and method invocation). For compilation it logs each result with its error count, message category (syntax, symbol or type) and line number, and stores the time between consecutive compiles as an ordered list of intervals.

**The JSON export contains** session details (student ID placeholder, start and end times, duration, total compilations, successful and failed compilations, total runs, error counts by category, compile intervals) and a chronological array of events with a type, a timestamp and a target.

**The PDF report contains** a pie chart of error frequency by category, a histogram of the time between compilation errors, a line chart of failed against successful compilations, and a table of compile success rates and compile-to-run ratios.

**Architecture:** listeners place events in a thread-safe queue. A background thread processes and stores them so that the BlueJ interface is never slowed down. The queue is saved to a temporary backup file every few minutes in case BlueJ or the system crashes. When BlueJ closes (or the plugin is stopped from its menu), the remaining events are processed, the final JSON is written and the PDF is generated.

**The plugin ignores** source text, file contents, personal identifiers and activity outside BlueJ.

## Objectives of the lifecycle and execution modules

These modules are the part of the scope documented in detail on this wiki.

| # | Objective | Status |
|---|---|---|
| O1 | Record when a project is opened and closed | Met |
| O2 | Record when a class is created, modified, renamed and deleted | Met, with the limits listed below |
| O3 | Record program runs: constructor calls, instance method calls, static method calls and `main` | Met |
| O4 | Record the outcome of every run: completed, runtime exception or terminated by the user | Met |
| O5 | Keep run counters (total, completed, exception, terminated) that the session metadata and the compile-to-run ratio can use | Met |
| O6 | Keep all BlueJ-specific code in thin adapter classes so that the logic can be unit tested without BlueJ | Met |
| O7 | Protect privacy: no source code, no parameter values and no personal identifiers are recorded | Met |

## Boundaries: what the modules do and do not do

| Area | Behaviour | Reason |
|---|---|---|
| Project creation and deletion | **Not reported as such.** A new project appears as a project being opened; deletion is not reported | BlueJ's extensions API only has open and close events for projects |
| Class modification | Reported once per edit session: the first edit after the class was last compiled | BlueJ only reports when a class's compile state changes, so repeated edits to an already uncompiled class send no event |
| Every individual edit and typing cadence | Not recorded here | Handled by the editor-interactions component of the plugin |
| Runtime exceptions | The run is recorded as an exception, with the class and object involved | The API event does not include the exception type or message, and BlueJ leaves the method name empty for failed runs |
| Console output summaries | **Not captured** | BlueJ's extensions API provides no way to read the output of the program a student runs |
| Parameter values and result values | Not recorded; only the parameter count and the result's type are kept | Privacy scope from Activity 1 |
| Stride classes and non-Java activity | Not covered | Outside the project scope |

Each limit was confirmed by reading the BlueJ extensions API documentation and by observing real BlueJ sessions. The evidence is described in [Design](Design#findings-from-real-bluej-sessions-that-shaped-the-design) and [Testing and Evaluation](Testing-and-Evaluation).

## How to read this wiki

1. Start with [How to Run](How-to-Run) to build the plugin and see it working.
2. Read [Design](Design) for the architecture, patterns and SOLID reasoning.
3. Use [API Reference](API-Reference) to look up any class, field or method.
4. See [Testing and Evaluation](Testing-and-Evaluation) for the test suite and the evaluation scenarios.
