# Testing and Evaluation

This page describes how the lifecycle and execution modules are tested and evaluated. Author of the tests described here: [YOUR NAME].

**Demo video:** [DEMO VIDEO LINK]

## 1. Testing approach

The handout requires JUnit 5 tests that validate internal components **independently of the BlueJ interface**. The architecture makes this possible (see [Design](Design)): the trackers and events are plain Java, and the two things they depend on, the destination of events and the clock, are injected.

Every test class uses the same two stand-ins:

| Stand-in | What it replaces | How it is built |
|---|---|---|
| Fake sink | The real destination of events (console or team queue) | A lambda that adds each event to a `List`, so a test can inspect exactly what was emitted |
| Fake clock | `System::currentTimeMillis` | An `AtomicLong` the test moves forward by hand, so time-dependent behaviour is checked without waiting |

Each test follows the same structure: arrange (create the tracker, feed it BlueJ-shaped input), act (call one method), assert (check the emitted events by type, class name, detail and timestamp).

The two adapter classes call BlueJ's own objects, so they are exercised end to end in real BlueJ (section 5) rather than with stand-ins.

## 2. Test suite summary

| Test class | Package | Tests | What it verifies |
|---|---|---|---|
| `LifecycleTrackerTest` | `comp3607_project.lifecycle` | 14 | Project and class events are produced correctly from BlueJ-shaped input, including create, modify, rename, delete and the settle window |
| `LifecycleEventTest` | `comp3607_project.lifecycle` | 3 | The event data model: target and type of lifecycle events |
| `ExecutionTrackerTest` | `comp3607_project.execution` | 11 | Run classification, outcomes, timestamps, carried details and the run counters |
| `ExecutionEventTest` | `comp3607_project.execution` | 4 | The event data model: target and type of execution events |
| `AppTest` | `comp3607_project` | 1 | Placeholder from the Maven template |

Total for these modules: **32 tests**, plus the template placeholder.

### How the tests meet the handout's coverage areas

| Handout area | Covered by |
|---|---|
| Telemetry parser and event listeners: editor and IDE actions correctly trigger and map to internal data models | `LifecycleTrackerTest` and `ExecutionTrackerTest` feed BlueJ-shaped input to the trackers and check the resulting event objects |
| Report data aggregators: mathematical calculations (for example run counts) | `ExecutionTrackerTest.countersTrackEveryOutcome` checks the total, completed, exception and terminated counters |
| JSON serialiser | [TEAMMATE NAME]'s serialiser tests |
| Other aggregators (active time, error ratios, compile success rates) | [TEAMMATE NAME]'s aggregator tests |

## 3. Test catalogue

### LifecycleTrackerTest (14 tests)

| Test | Behaviour checked |
|---|---|
| `projectOpenedEmitsEventWithTimestamp` | Opening a project emits one `PROJECT_OPENED` with the right project name and the clock's timestamp |
| `projectClosedEmitsEvent` | Closing a project emits `PROJECT_CLOSED` |
| `unknownClassIsReportedAsCreatedOnly` | A class the tracker has not seen emits `CLASS_CREATED` and nothing else |
| `modifiedSignalRightAfterCreationIsIgnored` | BlueJ's follow-up "modified" signal 5 ms after creation does not produce `CLASS_MODIFIED` |
| `modifiedSignalAfterSettleWindowIsReported` | A "modified" signal after the settle window produces `CLASS_MODIFIED` |
| `editOfExistingClassIsReportedAsModified` | Editing a class that was already in the project when it opened produces `CLASS_MODIFIED` |
| `compiledStateIsNotReported` | A class becoming compiled produces no lifecycle event |
| `compileErrorStateIsNotReportedAsModification` | A class state with a compile error is not treated as an edit |
| `renameEmitsEventWithOldNameAsDetail` | A rename emits `CLASS_RENAMED` with the new name as the class and the old name as the detail |
| `renamedClassIsNotTreatedAsNewAfterwards` | After a rename, the new name is known, so a later signal is a modification and not a creation |
| `modifiedSignalRightAfterRenameIsIgnored` | The follow-up "modified" signal after a rename is ignored |
| `removalEmitsDeletedEvent` | Removing a class emits `CLASS_DELETED` |
| `removedClassIsCreatedAgainWhenSeenAgain` | A removed class that appears again is reported as `CLASS_CREATED` |
| `closingProjectForgetsItsClasses` | After a project is closed and reopened empty, a class with the same name is reported as new |

### LifecycleEventTest (3 tests)

| Test | Behaviour checked |
|---|---|
| `targetIsClassNameWhenPresent` | `getTarget()` returns the class name for class events |
| `targetIsProjectWhenThereIsNoClass` | `getTarget()` returns the project name for project events |
| `eventTypeIsTheEnumName` | `getEventType()` returns the enum constant's name |

### ExecutionTrackerTest (11 tests)

| Test | Behaviour checked |
|---|---|
| `constructorCallIsClassifiedAsConstructor` | A completed run with no method name is a `CONSTRUCTOR` |
| `staticMainIsClassifiedAsMainMethod` | A method named `main` with no object is a `MAIN_METHOD` |
| `otherStaticCallIsClassifiedAsStaticMethod` | Any other method with no object is a `STATIC_METHOD` |
| `callOnObjectIsClassifiedAsInstanceMethod` | A method called on an object is an `INSTANCE_METHOD` |
| `exceptionOutcomeProducesExceptionEvent` | An exception outcome gives event type `EXECUTION_EXCEPTION` and increments the exception counter |
| `terminatedOutcomeProducesTerminatedEvent` | A terminated outcome gives `EXECUTION_TERMINATED` and increments the terminated counter |
| `countersTrackEveryOutcome` | Five runs with mixed outcomes give the correct total, completed, exception and terminated counts (an unknown outcome counts only in the total) |
| `timestampAndDetailsAreCarriedIntoTheEvent` | The event carries the clock's time, project, class, object, method, parameter count and result type |
| `exceptionWithoutMethodNameIsClassifiedAsUnknownKind` | A failed run with no object and no method name has kind `UNKNOWN` |
| `terminationWithoutMethodNameIsClassifiedAsUnknownKind` | A terminated run with no object and no method name has kind `UNKNOWN` |
| `failedRunOnObjectWithUnknownMethodIsClassifiedAsInstanceMethod` | A failed run with an object but no method name is an `INSTANCE_METHOD`, not a constructor |

### ExecutionEventTest (4 tests)

| Test | Behaviour checked |
|---|---|
| `targetIsClassAndMethod` | The target of a method run is `Class.method` |
| `targetUsesInitForConstructors` | The target of a constructor run is `Class.<init>` |
| `targetIsClassOnlyWhenMethodIsUnknown` | With an unknown method the target is just the class name |
| `eventTypeCombinesPrefixAndOutcome` | The event type is `EXECUTION_` followed by the outcome name |

## 4. Running the tests

Setup is in [How to Run](How-to-Run). With BlueJ's jar registered in Maven, run all tests:

```
mvn clean test
```

Run one test class:

```
mvn -Dtest=LifecycleTrackerTest test
```

A passing run ends with `Failures: 0, Errors: 0` and `BUILD SUCCESS`.

### Code coverage

| Measure | Result |
|---|---|
| Target in the handout | 75% or more |
| Coverage of the whole project | [COVERAGE %] |
| Coverage of `comp3607_project.lifecycle` and `comp3607_project.execution` | [COVERAGE %] |
| Tool and command used | [TOOL AND COMMAND] |

The adapter classes depend on BlueJ's runtime objects and are verified in the evaluation below.

## 5. Evaluation in real BlueJ

The unit tests prove the logic. The evaluation proves the whole chain: BlueJ, adapter, tracker, event. Each scenario was run in BlueJ 6.0.1 on macOS using the `exectest` project and the `Calc` class from [How to Run](How-to-Run#step-7-generate-sample-events), and the results were read from BlueJ's debug log.

**Test data supplied:** the `Calc` source in [How to Run](How-to-Run) and the scripted steps below.

The handout asks for three kinds of interaction: fully correct, partially correct and completely incorrect.

### Scenario 1: fully correct session

Steps: create project `exectest`, create and compile `Calc`, then run `new Calc()`, `add(2, 3)`, `greet()` and `main`.

| Expected event | Count |
|---|---|
| `PROJECT_OPENED`, `CLASS_CREATED` | 1 each |
| `EXECUTION_COMPLETED` (constructor, instance method, static method, main) | 4 |
| `EXECUTION_EXCEPTION`, `EXECUTION_TERMINATED` | 0 |

Result: all runs recorded as completed. The log shows the `CONSTRUCTOR`, `INSTANCE_METHOD`, `STATIC_METHOD` and `MAIN_METHOD` kinds, for example:

```
[Telemetry] EXECUTION_COMPLETED kind=INSTANCE_METHOD target=Calc.add project=exectest object=calc1 method=add params=2 result=java.lang.Integer
[Telemetry] EXECUTION_COMPLETED kind=STATIC_METHOD target=Calc.greet project=exectest object=null method=greet params=0
[Telemetry] EXECUTION_COMPLETED kind=MAIN_METHOD target=Calc.main project=exectest object=null method=main params=1
```

### Scenario 2: partially correct session

Steps: `new Calc()`, `add(2, 3)`, `divide(4, 0)` (a runtime exception), `greet()`.

| Expected event | Count |
|---|---|
| `EXECUTION_COMPLETED` | 3 |
| `EXECUTION_EXCEPTION` | 1 |

Result: the exception is recorded as its own event, with the class, the object and the parameter count, while the surrounding runs are still recorded as completed:

```
[Telemetry] EXECUTION_EXCEPTION kind=INSTANCE_METHOD target=Calc project=exectest object=calc1 method=null params=2
```

### Scenario 3: completely incorrect session

Steps: `new Calc()`, `divide(4, 0)` (exception), then `spin()` (an endless loop) stopped with **Reset Machine**.

| Expected event | Count |
|---|---|
| `EXECUTION_COMPLETED` (the constructor only) | 1 |
| `EXECUTION_EXCEPTION` | 1 |
| `EXECUTION_TERMINATED` | 1 |

Result: no method run completes. The forced stop is recorded as a terminated run:

```
[Telemetry] EXECUTION_TERMINATED kind=INSTANCE_METHOD target=Calc project=exectest object=calc1 method=null params=0
```

### Lifecycle evaluation

Steps: create project `lifecycletest`, create a class `Dog`, edit and compile it, edit it again, rename it to `Cat`, remove it, close the project.

Expected sequence of events: `PROJECT_OPENED`, `CLASS_CREATED` (Dog), `CLASS_MODIFIED` (Dog), `CLASS_RENAMED` (Cat, detail Dog), `CLASS_MODIFIED` (Cat), `CLASS_DELETED` (Cat), `PROJECT_CLOSED`.

Result: the first evaluation run produced two false `CLASS_MODIFIED` events (5 ms after creation and about 2 seconds after the rename). They were removed by adding the settle window described in [Design](Design#findings-from-real-bluej-sessions-that-shaped-the-design). In the later run the sequence matched the expected one.

### What the evaluation found

| Finding | Outcome |
|---|---|
| Spurious "modified" events after create and rename | Fixed with the settle window and covered by unit tests |
| Failed runs were recorded as constructors | Fixed in `ExecutionTracker.kindOf` and covered by three unit tests |
| Static calls and `main` were missed because reading the result threw an exception | Fixed with defensive reads in `BlueJExecutionAdapter`; all static calls are now recorded |
| Console output and exception details are not available from BlueJ | Documented as limits of the API in the [Introduction](Introduction#boundaries-what-the-modules-do-and-do-not-do) |

## 6. Demo video

The demo video shows the test suite running, and the three scenarios above producing their events.

**Link:** [DEMO VIDEO LINK]
