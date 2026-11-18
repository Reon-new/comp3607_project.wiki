# Welcome to the comp3607_project wiki!
# BlueJ Telemetry Plugin

**COMP 3607 Object Oriented Programming II | The University of the West Indies, St. Augustine | 2026/2027 Semester 1 | Group Project**

**Group 30:** Mohammed Oves Kalam, Reon Toney, Josiah Alexis

## What this project is:

This project is a plugin (an "extension") for the BlueJ coding editor. While a student creates a Java project, edits and compiles classes and runs code, the plugin listens to what BlueJ reports and records each action as a time-stamped telemetry event. The events are exported as a JSON file and summarised in a PDF report.

This wiki documents the codebase. It describes the whole project scope, and gives full technical detail for the **project and class lifecycle** and **execution events** modules written by M. Oves Kalam.

## Wiki pages:

| Page | What it covers |
|---|---|
| [Introduction](Introduction) | Team, roles, project purpose, scope objectives and boundaries |
| [API Reference](API-Reference) | Every package, class, field and method of the lifecycle and execution modules |
| [Design](Design) | Class diagrams, design patterns, SOLID principles and design decisions |
| [How to Run](How-to-Run) | Setup, build, install into BlueJ and verify, step by step |
| [Testing and Evaluation](Testing-and-Evaluation) | JUnit 5 test suite, coverage, evaluation scenarios and demo video |

## Project at a glance:

| Item | Detail |
|---|---|
| Language | Java 21 |
| Build tool | Maven (packaged as a Maven project) |
| Host application | BlueJ 6.0.1 (extensions API version 2) |
| Testing | JUnit 5 (version 5.11.4) |
| Design patterns (this module) | Observer, Adapter, Strategy (no Singleton) |
| Repository | https://github.com/Reon-new/comp3607_project |

## Who wrote what:

The handout requires the documentation to name the students who produced the code. Every class in the [API Reference](API-Reference) has an **Author** entry, and the [Introduction](Introduction) lists each member's contributions. The commit history of the repository shows the same authorship.

| Component | Author |
|---|---|
| Shared event interfaces (`TelemetryEvent`, `EventSink`, `ConsoleSink`) | [YOUR NAME] |
| Project and class lifecycle tracking | M. Oves Kalam |
| Editor Interactions | Reon Toney |
| Compilation Events | Josiah Alexis |
| Execution event tracking | M. Oves Kalam |
| Telemetry serialization & JSON schema generation | Josiah Alexis |
| PDF report processing & generation | Reon Toney |  
| BlueJ adapters and extension entry class | [YOUR NAME] |
| Unit tests for the components above | M. Oves Kalam|
| [Other components] | [TEAMMATE 1 NAME] / [TEAMMATE 2 NAME] |

