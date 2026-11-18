# API Reference

This page documents every class of the project and class lifecycle and execution event modules at class, field and method level. Source links point to the `main` branch of the repository.

**Author of every class on this page:** [YOUR NAME]

Base path of all source files: `src/main/java/comp3607_project/`

## Package overview

| Package | Purpose | Depends on BlueJ? |
|---|---|---|
| `comp3607_project` | The extension entry class that BlueJ loads | Yes |
| `comp3607_project.model` | Shared event interfaces and a console sink | No |
| `comp3607_project.lifecycle` | Project and class lifecycle events and the tracker that produces them | No |
| `comp3607_project.execution` | Execution events and the tracker that produces them | No |
| `comp3607_project.adapter` | Translates BlueJ listener callbacks into tracker calls | Yes |
| `comp3607_project.editor_interactions` | Keystroke, idle-gap, and file-save events and the sources that produce them | No |

Only `HelloExtension` and the two adapters touch the BlueJ API. Everything else is plain Java and is unit tested without BlueJ.

---

## Package `comp3607_project`

### HelloExtension

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/HelloExtension.java) | Author: [YOUR NAME]

The class BlueJ loads when it starts (named as `Main-Class` in the jar manifest). It extends BlueJ's `Extension` class and acts as the composition root: it creates the sink, the trackers and the adapters, and registers the adapters as BlueJ listeners.

| Method | Description |
|---|---|
| `void startup(BlueJ bluej)` | Called by BlueJ at start. Creates a `ConsoleSink`, a `LifecycleTracker` and an `ExecutionTracker` (both using `System::currentTimeMillis` as the clock), wraps them in `BlueJLifecycleAdapter` and `BlueJExecutionAdapter`, and registers the adapters with `addPackageListener`, `addClassListener` and `addInvocationFinishedListener`. Prints `[Telemetry] extension started`. |
| `boolean isCompatible()` | Returns `true` when BlueJ's extensions API major version is 3 or higher. |
| `String getVersion()` | Returns the extension version string. |
| `String getName()` | Returns the name BlueJ displays for the extension. |
| `String getDescription()` | Returns a one-line description of what the extension records. |
| `URL getURL()` | Returns the repository URL, or `null` if it cannot be built. |
| `void terminate()` | Called by BlueJ when the extension stops. Prints `[Telemetry] extension terminated`. |

---

## Package `comp3607_project.model`

### TelemetryEvent

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/model/TelemetryEvent.java) | Author: [YOUR NAME] | Kind: interface

The contract every telemetry event follows. It matches the event structure in the project scope: a type, a timestamp and a target. Any component (lifecycle, execution, or a teammate's) can implement it, so a single queue and a single serialiser can handle all events.

| Method | Description |
|---|---|
| `String getEventType()` | The event's type name, for example `CLASS_CREATED` or `EXECUTION_COMPLETED`. |
| `long getTimestamp()` | When the event was recorded, in milliseconds since the Unix epoch. |
| `String getTarget()` | What the event is about, for example a class name or `Calc.add`. |

### EventSink

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/model/EventSink.java) | Author: [YOUR NAME] | Kind: interface

The place events are delivered to. The trackers only know this interface, so the destination (console, queue, file) can be replaced without changing them.

| Method | Description |
|---|---|
| `void accept(TelemetryEvent event)` | Receives one event. |

### ConsoleSink

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/model/ConsoleSink.java) | Author: [YOUR NAME] | Implements: `EventSink`

Writes each event to standard output. Inside BlueJ, standard output of an extension goes to BlueJ's debug log, so this class makes the events visible during development and in the demo. The team's event queue plugs in by providing another `EventSink`.

| Method | Description |
|---|---|
| `void accept(TelemetryEvent event)` | Prints `[Telemetry] ` followed by the event's `toString()`. |

---

## Package `comp3607_project.lifecycle`

### LifecycleEventType

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/lifecycle/LifecycleEventType.java) | Author: [YOUR NAME] | Kind: enum

| Constant | Meaning | BlueJ source |
|---|---|---|
| `PROJECT_OPENED` | A project was opened | `PackageListener.packageOpened` |
| `PROJECT_CLOSED` | A project was closed | `PackageListener.packageClosing` |
| `CLASS_CREATED` | A class appeared that the tracker had not seen before | `ClassListener.classStateChanged` for an unknown class |
| `CLASS_MODIFIED` | A known class was edited (first edit since it was last compiled) | `ClassListener.classStateChanged` with the class uncompiled and no error |
| `CLASS_RENAMED` | A class was renamed | `ClassListener.classNameChanged` |
| `CLASS_DELETED` | A class was removed | `ClassListener.classRemoved` |

### LifecycleEvent

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/lifecycle/LifecycleEvent.java) | Author: [YOUR NAME] | Implements: `TelemetryEvent` | Immutable

One lifecycle occurrence. All fields are `private final`, so an event cannot change after it is created.

| Field | Type | Description |
|---|---|---|
| `type` | `LifecycleEventType` | What happened |
| `timestamp` | `long` | Milliseconds since the Unix epoch |
| `project` | `String` | Name of the project |
| `className` | `String` | Class involved, or `null` for project events |
| `detail` | `String` | Extra information; for `CLASS_RENAMED` it holds the old class name, otherwise `null` |

| Method | Description |
|---|---|
| `LifecycleEvent(LifecycleEventType type, long timestamp, String project, String className, String detail)` | Constructor; stores all five values. |
| `LifecycleEventType getType()` | Returns the event type as the enum. |
| `String getProject()` | Returns the project name. |
| `String getClassName()` | Returns the class name or `null`. |
| `String getDetail()` | Returns the detail or `null`. |
| `String getEventType()` | Returns the enum constant's name (satisfies `TelemetryEvent`). |
| `long getTimestamp()` | Returns the timestamp. |
| `String getTarget()` | Returns the class name when there is one, otherwise the project name. |
| `String toString()` | Readable one-line form, for example `CLASS_RENAMED project=p class=Cat detail=Dog at=1700000000000`. |

### LifecycleTracker

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/lifecycle/LifecycleTracker.java) | Author: [YOUR NAME]

Turns BlueJ-shaped signals into lifecycle events. It remembers which classes each project contains so that it can tell a new class from an edited one, and it ignores the follow-up signals BlueJ sends right after a class is created or renamed. It has no BlueJ dependency. All public methods are `synchronized`, so BlueJ's threads can call it safely.

| Field | Type | Description |
|---|---|---|
| `DEFAULT_SETTLE_MILLIS` | `public static final long` | Default settle window: 5000 ms |
| `sink` | `EventSink` | Where events are delivered |
| `clock` | `LongSupplier` | Supplies the current time in milliseconds (replaceable in tests) |
| `settleMillis` | `long` | Length of the settle window in use |
| `knownClasses` | `Map<String, Set<String>>` | Class names seen so far, per project |
| `settleDeadlines` | `Map<String, Long>` | Per class, the time until which the next "modified" signal is treated as BlueJ's follow-up |

| Method | Description |
|---|---|
| `LifecycleTracker(EventSink sink, LongSupplier clock)` | Constructor using the default settle window. |
| `LifecycleTracker(EventSink sink, LongSupplier clock, long settleMillis)` | Constructor with a chosen settle window (used in tests). |
| `void projectOpened(String project, Collection<String> existingClasses)` | Stores the classes already in the project (no `CLASS_CREATED` events for them) and emits `PROJECT_OPENED`. |
| `void projectClosed(String project)` | Forgets the project's classes and pending settle deadlines, then emits `PROJECT_CLOSED`. |
| `void classStateChanged(String project, String className, boolean compiled, boolean hasError)` | If the class is unknown: emits `CLASS_CREATED` and starts a settle window. Otherwise, if the class is compiled or has an error: emits nothing. Otherwise, if the signal falls inside the settle window: emits nothing (the window is used up). Otherwise emits `CLASS_MODIFIED`. |
| `void classRenamed(String project, String oldName, String newName)` | Replaces the old name with the new one, clears the old settle window, starts one for the new name and emits `CLASS_RENAMED` with the old name as the detail. |
| `void classRemoved(String project, String className)` | Forgets the class and its settle window and emits `CLASS_DELETED`. |
| `private void armSettle(String project, String className)` | Sets the class's settle deadline to now plus `settleMillis`. |
| `private boolean consumeSettle(String project, String className)` | Removes the class's deadline and returns `true` if it was still in the future. |
| `private String keyOf(String project, String className)` | Builds the map key `project::className`. |
| `private void emit(LifecycleEventType type, String project, String className, String detail)` | Creates a `LifecycleEvent` stamped with the clock and passes it to the sink. |

---

## Package `comp3607_project.execution`

### ExecutionOutcome

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/execution/ExecutionOutcome.java) | Author: [YOUR NAME] | Kind: enum

| Constant | Meaning | BlueJ source |
|---|---|---|
| `COMPLETED` | The run finished normally | `NORMAL_EXIT` |
| `EXCEPTION` | The run ended with a runtime exception | `EXCEPTION_EXIT` |
| `TERMINATED` | The student stopped the run (for example Reset Machine) | `TERMINATED_EXIT` |
| `UNKNOWN` | BlueJ did not say how the run ended | `UNKNOWN_EXIT` or no value |

### ExecutionKind

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/execution/ExecutionKind.java) | Author: [YOUR NAME] | Kind: enum

| Constant | Meaning |
|---|---|
| `CONSTRUCTOR` | An object was created |
| `INSTANCE_METHOD` | A method was called on an object |
| `STATIC_METHOD` | A static method (other than `main`) was called on a class |
| `MAIN_METHOD` | A static `main` method was run |
| `UNKNOWN` | The kind could not be worked out (a failed or terminated run with no object and no method name) |

### InvocationInfo

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/execution/InvocationInfo.java) | Author: [YOUR NAME] | Kind: record (immutable)

A plain data holder for one finished invocation. It lets the adapter pass information to the tracker without the tracker seeing any BlueJ type.

| Component | Type | Description |
|---|---|---|
| `project` | `String` | Project name |
| `className` | `String` | Class the invocation belongs to |
| `objectName` | `String` | Name of the object on the object bench, or `null` for constructors and static calls |
| `methodName` | `String` | Method name, or `null` for constructors and for failed or terminated runs |
| `parameterCount` | `int` | Number of parameters (values are never stored) |
| `outcome` | `ExecutionOutcome` | How the run ended |
| `resultType` | `String` | Class name of the result, or `null` when there is none or it cannot be read |

### ExecutionEvent

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/execution/ExecutionEvent.java) | Author: [YOUR NAME] | Implements: `TelemetryEvent` | Immutable

One finished run, combining the classified kind, the timestamp and the invocation data.

| Field | Type | Description |
|---|---|---|
| `kind` | `ExecutionKind` | Classification of the run |
| `timestamp` | `long` | Milliseconds since the Unix epoch |
| `info` | `InvocationInfo` | The invocation data |

| Method | Description |
|---|---|
| `ExecutionEvent(ExecutionKind kind, long timestamp, InvocationInfo info)` | Constructor. |
| `ExecutionKind getKind()` | Returns the kind. |
| `ExecutionOutcome getOutcome()` | Returns the outcome. |
| `String getProject()`, `getClassName()`, `getObjectName()`, `getMethodName()`, `getResultType()` | Return the matching `InvocationInfo` values. |
| `int getParameterCount()` | Returns the parameter count. |
| `String getEventType()` | Returns `EXECUTION_` followed by the outcome name, for example `EXECUTION_EXCEPTION`. |
| `long getTimestamp()` | Returns the timestamp. |
| `String getTarget()` | `Class.<init>` for constructors; `Class.method` when the method is known; otherwise just the class name. |
| `String toString()` | Readable one-line form with type, kind, target, project, object, method, parameter count, result type and time. |

### ExecutionTracker

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/execution/ExecutionTracker.java) | Author: [YOUR NAME]

Classifies each finished invocation, counts it by outcome and emits an `ExecutionEvent`. It has no BlueJ dependency. Its methods are `synchronized`.

| Field | Type | Description |
|---|---|---|
| `sink` | `EventSink` | Where events are delivered |
| `clock` | `LongSupplier` | Supplies the current time (replaceable in tests) |
| `totalRuns` | `int` | Every finished invocation, whatever its outcome |
| `completedRuns` | `int` | Runs that completed normally |
| `exceptionRuns` | `int` | Runs that ended with an exception |
| `terminatedRuns` | `int` | Runs the student terminated |

| Method | Description |
|---|---|
| `ExecutionTracker(EventSink sink, LongSupplier clock)` | Constructor. |
| `void invocationFinished(InvocationInfo info)` | Adds one to `totalRuns` and to the counter for the outcome, then emits an `ExecutionEvent`. Runs with outcome `UNKNOWN` count only in `totalRuns`. |
| `int getTotalRuns()`, `getCompletedRuns()`, `getExceptionRuns()`, `getTerminatedRuns()` | Return the counters. They feed the session metadata and the compile-to-run ratio. |
| `private ExecutionKind kindOf(InvocationInfo info)` | Classifies the run using the rules below. |

**Classification rules used by `kindOf`**

| Method name | Object name | Outcome | Kind |
|---|---|---|---|
| `null` | any | `COMPLETED` | `CONSTRUCTOR` |
| `null` | not `null` | not `COMPLETED` | `INSTANCE_METHOD` |
| `null` | `null` | not `COMPLETED` | `UNKNOWN` |
| `"main"` | `null` | any | `MAIN_METHOD` |
| any other name | `null` | any | `STATIC_METHOD` |
| any name | not `null` | any | `INSTANCE_METHOD` |

---

## Package `comp3607_project.adapter`

### BlueJLifecycleAdapter

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/adapter/BlueJLifecycleAdapter.java) | Author: [YOUR NAME] | Implements: BlueJ's `PackageListener` and `ClassListener`

Receives lifecycle callbacks from BlueJ, extracts plain strings and booleans, and calls the matching `LifecycleTracker` method. If BlueJ throws an `ExtensionException` while a value is read, the adapter writes a `[Telemetry]` line to the log and carries on, so a telemetry problem can never disturb the student's session.

| Field | Type | Description |
|---|---|---|
| `tracker` | `LifecycleTracker` | The tracker that receives the translated calls |

| Method | Description |
|---|---|
| `BlueJLifecycleAdapter(LifecycleTracker tracker)` | Constructor. |
| `void packageOpened(PackageEvent ev)` | Reads the project name and the names of the classes already in the package, then calls `tracker.projectOpened`. |
| `void packageClosing(PackageEvent ev)` | Calls `tracker.projectClosed` with the project name. |
| `void classStateChanged(ClassEvent ev)` | Calls `tracker.classStateChanged` with the project name, class name, `isClassCompiled()` and `hasError()`. |
| `void classNameChanged(ClassEvent ev)` | Calls `tracker.classRenamed` with the project name, `getOldName()` and the new class name. |
| `void classRemoved(ClassEvent ev)` | Calls `tracker.classRemoved` with the project name and class name. |
| `private String projectOf(ClassEvent ev)` | Returns the name of the project that owns the class in the event. |

### BlueJExecutionAdapter

[Source](https://github.com/Reon-new/comp3607_project/blob/main/src/main/java/comp3607_project/adapter/BlueJExecutionAdapter.java) | Author: [YOUR NAME] | Implements: BlueJ's `InvocationFinishedListener`

Receives a callback whenever BlueJ finishes an object creation or a method call, builds an `InvocationInfo` and passes it to the `ExecutionTracker`. Every optional field is read defensively, so a run is still recorded when BlueJ cannot supply a value (for example the result of a `void` static method).

| Field | Type | Description |
|---|---|---|
| `tracker` | `ExecutionTracker` | The tracker that receives the invocation data |

| Method | Description |
|---|---|
| `BlueJExecutionAdapter(ExecutionTracker tracker)` | Constructor. |
| `void invocationFinished(InvocationFinishedEvent ev)` | Reads the project, class, object and method names, the parameter count, the outcome and the result type, then calls `tracker.invocationFinished`. Catches `ExtensionException` and `RuntimeException` and logs them. |
| `private int parameterCountOf(InvocationFinishedEvent ev)` | Returns the number of parameters, or 0 if they cannot be read. Values are never read. |
| `private String resultTypeOf(InvocationFinishedEvent ev)` | Returns the class name of the result, or `null` if there is none or BlueJ cannot supply it. |
| `private ExecutionOutcome outcomeOf(InvocationFinishedEvent.EventType type)` | Maps `NORMAL_EXIT`, `EXCEPTION_EXIT`, `TERMINATED_EXIT` and `UNKNOWN_EXIT` to the matching `ExecutionOutcome`; a missing value maps to `UNKNOWN`. |

---

## Data exposed to the JSON serialiser

The serialiser reads events through `TelemetryEvent` (type, timestamp, target) and, for richer output, through the getters of the concrete event classes.

| Event class | Fields available |
|---|---|
| `LifecycleEvent` | `eventType`, `timestamp`, `target`, `project`, `className`, `detail` |
| `ExecutionEvent` | `eventType`, `timestamp`, `target`, `kind`, `outcome`, `project`, `className`, `objectName`, `methodName`, `parameterCount`, `resultType` |
| `ExecutionTracker` counters | `totalRuns`, `completedRuns`, `exceptionRuns`, `terminatedRuns` (session metadata) |

Where to go next: [Design](Design) explains why the classes are arranged this way, and [Testing and Evaluation](Testing-and-Evaluation) shows how each one is tested.

## Package `comp3607_project.editor_interactions`

### `InteractionEvent`

*Source* | Author: [YOUR NAME] | Kind: class (immutable)

The single value object that flows through this package. It records what happened, when, and how long it had been since the previous signal of the same kind.

| Member | Description |
| --- | --- |
| `Kind kind()` | `KEY` for keystrokes, `EDIT` for file saves. |
| `Instant timestamp()` | When the event occurred. |
| `long gapSincePreviousMs()` | Time since the previous event of the same kind, in ms. `0` for the first event. |
| `String detail()` | Key text for `KEY`, file name for `EDIT`. |
| `boolean classifiedAsIdle()` | `true` if the gap exceeded the configured idle threshold. |

`toString()` renders a compact tag, for example `[KEY] gap=120ms detail=A` or `[IDLE] gap=7300ms detail=A`.

### `InteractionSource`

*Source* | Author: [YOUR NAME] | Kind: interface (extends `Closeable`)

| Method | Description |
| --- | --- |
| `void start()` | Begins producing events. Must be idempotent. |
| `void close()` | Stops production and releases native resources. |

### `InteractionObserver`

*Source* | Author: [YOUR NAME] | Kind: interface

| Method | Description |
| --- | --- |
| `void onInteraction(InteractionEvent event)` | Called for every published event. |

### `IdleClassifier`

*Source* | Author: [YOUR NAME] | Kind: interface

| Method | Description |
| --- | --- |
| `boolean isIdle(long gapMs)` | Decides whether a gap counts as an idle period. |

The only implementation, `ThresholdIdleClassifier`, returns `gapMs > thresholdMs` and rejects non-positive thresholds in its constructor.

---



### `KeyboardSource`

*Source* | Author: [YOUR NAME] | Implements: `InteractionSource`

Registers an `AWTEventListener` on the default `Toolkit` for `KEY_EVENT_MASK` and publishes an `InteractionEvent` for every `KEY_PRESSED`. Key *releases* are ignored so that one physical press does not double-count.

- Tracks `lastKeyTime` atomically; the gap and idle flag are computed per event.
- `start()` and `close()` are guarded by `AtomicBoolean`, so calling them twice is safe.
- `close()` removes the listener so the source leaves no AWT hooks behind.

### `FileWatchSource`

*Source* | Author: [YOUR NAME] | Implements: `InteractionSource`

Wraps a `java.nio.file.WatchService` registered on a project directory for `ENTRY_MODIFY` and `ENTRY_CREATE`. A daemon thread (`InteractionRecorder-watch`) drains the watch queue.

- Only `.java` files are reported; build artefacts and scratch files are skipped.
- Only `ENTRY_MODIFY` currently produces an event — `ENTRY_CREATE` is watched so the registration is valid, but creation is not classified as an edit.
- Emits `InteractionEvent.Kind.EDIT` with `classifiedAsIdle` always `false` (idle classification is a keystroke concept; edits are always reported).
- `close()` closes the `WatchService` and interrupts the thread; `InterruptedException` and `ClosedWatchServiceException` are handled as clean shutdown signals.

---



### `InteractionMonitor`

*Source* | Author: [YOUR NAME] | Kind: class

A small, thread-safe fan-out hub. It holds a `CopyOnWriteArrayList<InteractionObserver>` so registration can happen while the watch thread is publishing.

| Method | Description |
| --- | --- |
| `void addObserver(InteractionObserver)` | Adds an observer if non-null. |
| `void removeObserver(InteractionObserver)` | Removes an observer. |
| `void publish(InteractionEvent)` | Calls every observer; a `RuntimeException` from one observer is logged and does **not** stop the rest. |

### `TelemetryInteractionObserver`

*Source* | Author: [YOUR NAME] | Implements: `InteractionObserver`

Bridges this package to the shared `EventSink`. Wraps each accepted event in an `InteractionTelemetryEvent` and calls `sink.accept(...)`.

| Member | Description |
| --- | --- |
| Constructor `(EventSink, Supplier<String> project)` | Forwards every event; the supplier is called lazily for the project name. |
| Constructor `(EventSink, Supplier<String>, Predicate<InteractionEvent>)` | Forward only events matching the predicate. |
| `static boolean editsAndIdleOnly(InteractionEvent)` | Default filter used by `EditorTelemetry`'s keyboard monitor: keeps file edits and idle keystrokes, drops ordinary key presses. |

### `ConsoleLoggingObserver`

*Source* | Author: [YOUR NAME] | Implements: `InteractionObserver`

Development aid: prints every event's `toString()` to `System.out`. Used by the legacy `InteractionRecorder`; not used by `EditorTelemetry`.

### `InteractionTelemetryEvent`

*Source* | Author: [YOUR NAME] | Implements: `TelemetryEvent`

Adapts an `InteractionEvent` to the shared telemetry contract.

| Method | Behaviour |
| --- | --- |
| `getEventType()` | `EDITOR_IDLE` when classified as idle, otherwise `EDITOR_KEY` or `EDITOR_EDIT`. |
| `getTimestamp()` | The event's epoch milliseconds. |
| `getTarget()` | The file name for `EDIT`, otherwise the project name. |
| `getProject()` | The project name associated with the event, or `null`. |

`toString()` renders e.g. `EDITOR_EDIT project=MathQuiz gap=1200ms`.

---



### `EditorTelemetry`

*Source* | Author: [YOUR NAME] | Kind: class

The recommended entry point. Owns the active sources and wires them to the shared sink with sensible default filters. All public methods are `synchronized` so BlueJ's threads can call them safely.

| Constant | Value | Meaning |
| --- | --- | --- |
| `IDLE_THRESHOLD_MS` | `5000` | Gaps larger than this are reported as idle. |

| Method | Description |
| --- | --- |
| `EditorTelemetry(EventSink sink, Supplier<String> currentProject)` | Stores the sink and the current-project supplier. |
| `start()` | Creates the keyboard source and its monitor **once**; a second call is a no-op. The keyboard monitor uses `editsAndIdleOnly`, so ordinary keystrokes never reach the sink. |
| `projectOpened(Path dir)` | Starts a `FileWatchSource` for a directory, **once per directory** (keyed by `Path`). The project name defaults to the folder's file name. |
| `projectClosed(Path dir)` | Closes and forgets the watcher for that directory, if any. |
| `close()` | Closes every watcher and the keyboard source; clears all state. Safe to call more than once. |

Design notes:

- Idempotency is enforced with explicit state (`keyboard != null`, `watchers.containsKey(dir)`), not by the sources themselves — the sources are also idempotent, so the two layers agree.
- Each watched project gets its own `InteractionMonitor` because each has a distinct project-name supplier.
- A file watcher always reports every `EDIT`; idle filtering applies only to the keyboard monitor.

---

### `InteractionRecorder`

*Source* | Author: [YOUR NAME] | Extends: `bluej.extensions2.Extension`

A standalone extension that predates the shared telemetry model. It builds its own `InteractionMonitor`, attaches a `ConsoleLoggingObserver`, and starts a `KeyboardSource` and a `FileWatchSource` on the first open project. **It does not use `EventSink`** — events go to the console only.

> Prefer `EditorTelemetry` for new work. `InteractionRecorder` is retained for reference and for running the interaction sources in isolation inside BlueJ.

| Method | Behaviour |
| --- | --- |
| `startup(BlueJ)` | Wires the sources described above; falls back to `user.dir` if no project is open. |
| `terminate()` | Closes sources in reverse order. |
| `getName()` / `getDescription()` / `getVersion()` | Extension metadata. |
| `isCompatible()` | Always `true`. |

---


## Package `comp3607_project.compile`

### ClassificationRule

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/compile/ClassificationRule.java) | Author: Josiah | Package-private implementation class

A rule used by `CompileErrorClassifier`. It matches a lowercase compiler message against one or more text fragments and produces a classification.

| Field | Type | Description |
|---|---|---|
| `code` | `String` | Classification code returned when the rule matches |
| `category` | `CompileErrorClassifier.Category` | Category assigned to the error |
| `fragments` | `String[]` | Message fragments tested by the rule |

| Method | Description |
|---|---|
| `ClassificationRule(String code, Category category, String... fragments)` | Stores the code, category, and matching fragments. |
| `boolean matches(String lowerCaseMessage)` | Returns `true` if the message contains any configured fragment. |
| `Classification toClassification()` | Returns a `Classification` containing this rule's code and category. |

### CompileErrorClassifier

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/compile/CompileErrorClassifier.java) | Author: Josiah

Maps a compiler error message to a javac-style code and a coarse category. Rules are checked in order, so specific rules take precedence over broader ones. Null, blank, or unrecognized messages produce the `unknown` classification.

| Nested type | Description |
|---|---|
| `Category` | Error categories: `SYNTAX`, `SYMBOL`, `TYPE`, and `OTHER`. |
| `Classification(String code, Category category)` | Immutable record holding the classifier code and category. |

| Method | Description |
|---|---|
| `Classification classify(String message)` | Returns the first matching rule's classification, or `unknown` / `OTHER` when no rule matches. |

### CompileEvent

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/compile/CompileEvent.java) | Author: Josiah | Implements: `TelemetryEvent`

One row representing either a compile error or a successful compile attempt. Events from the same compile attempt share an `attemptId`.

| Field | Type | Description |
|---|---|---|
| `attemptId` | `long` | Identifier shared by events from the same compile attempt |
| `timestamp` | `long` | Event time in milliseconds since the Unix epoch |
| `project` | `String` | Project name |
| `success` | `boolean` | Whether the compile succeeded |
| `errorCode` | `String` | Classifier code, or `null` for a success |
| `category` | `CompileErrorClassifier.Category` | Error category, or `null` for a success |
| `message` | `String` | Compiler message, or `null` for a success |
| `file` | `String` | Source file name, if available |
| `line` | `int` | Error line; `-1` when unavailable or not applicable |

| Method | Description |
|---|---|
| `CompileEvent(long attemptId, long timestamp, String project, boolean success, String errorCode, Category category, String message, String file, int line)` | Creates an event with the supplied values. |
| `long getAttemptId()` | Returns the compile attempt identifier. |
| `String getProject()` | Returns the project name. |
| `boolean isSuccess()` | Returns whether the compile succeeded. |
| `String getErrorCode()` | Returns the classifier code. |
| `Category getCategory()` | Returns the error category. |
| `String getMessage()` | Returns the compiler message. |
| `String getFile()` | Returns the source file name. |
| `int getLine()` | Returns the error line. |
| `String getEventType()` | Returns `COMPILE_SUCCESS` or `COMPILE_ERROR`. |
| `long getTimestamp()` | Returns the event timestamp. |
| `String getTarget()` | Returns the file name when available, otherwise the project name. |
| `static CompileEvent success(long attemptId, long timestamp, String project, String file)` | Creates a successful compile event. |
| `static CompileEvent error(long attemptId, long timestamp, String project, String file, int line, String code, Category category, String message)` | Creates a compile error event. |
| `String toString()` | Returns a readable one-line representation of the event. |

### CompileTracker

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/compile/CompileTracker.java) | Author: Josiah

Turns compile callbacks into `CompileEvent` objects and sends them to an `EventSink`. It has no BlueJ dependency. Its public methods are synchronized.

| Field | Type | Description |
|---|---|---|
| `sink` | `EventSink` | Receives generated compile events |
| `clock` | `LongSupplier` | Supplies event timestamps; replaceable in tests |
| `classifier` | `CompileErrorClassifier` | Classifies compiler error messages |
| `nextAttemptId` | `long` | Identifier to assign to the next attempt |
| `currentAttemptId` | `long` | Active attempt identifier, or `0` when no attempt is active |
| `errorsInCurrentAttempt` | `int` | Number of error callbacks received for the active attempt |

| Method | Description |
|---|---|
| `CompileTracker(EventSink sink, LongSupplier clock)` | Creates a tracker with a default error classifier. |
| `CompileTracker(EventSink sink, LongSupplier clock, CompileErrorClassifier classifier)` | Creates a tracker with the supplied classifier. |
| `synchronized void compileStarted()` | Starts a new compile attempt and assigns it an identifier. |
| `synchronized void compileError(String project, String file, int line, String message)` | Classifies and emits a compile error for the active attempt. Starts an attempt if no start callback was received. |
| `synchronized void compileSucceeded(String project, String file)` | Emits a success event and ends the active attempt. |
| `synchronized void compileFailed(String project)` | Ends the active attempt; if no error callback was received, emits an `unknown` / `OTHER` error event. |
| `private void ensureAttempt()` | Starts an attempt if a result callback arrives without an active attempt. |
| `private void startAttempt()` | Assigns the next attempt identifier and resets the error count. |

---

## Package `comp3607_project.json`

### EventCollector

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/EventCollector.java) | Author: Josiah | Implements: `EventSink`

Collects non-null telemetry events in arrival order for later serialization. Uses a `CopyOnWriteArrayList` for its internal event list.

| Field | Type | Description |
|---|---|---|
| `events` | `List<TelemetryEvent>` | Collected events |

| Method | Description |
|---|---|
| `void accept(TelemetryEvent event)` | Adds a non-null event to the collection. |
| `List<TelemetryEvent> getEvents()` | Returns an immutable snapshot of the collected events. |
| `int size()` | Returns the number of collected events. |

### EventMapper

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/EventMapper.java) | Author: Josiah | Kind: interface

Strategy interface for mapping one type of telemetry event to JSON fields and session-summary totals.

| Method | Description |
|---|---|
| `boolean supports(TelemetryEvent event)` | Returns whether this mapper handles the event. |
| `void addFields(TelemetryEvent event, Map<String, Object> out)` | Adds event-specific fields to the JSON map. |
| `String projectOf(TelemetryEvent event)` | Returns the event's project name, or `null` if unknown. |
| `default void accumulate(TelemetryEvent event, SummaryBuilder builder)` | Adds the event's contribution to session totals; does nothing by default. |

### CompileEventMapper

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/CompileEventMapper.java) | Author: Josiah | Implements: `EventMapper`

Maps `CompileEvent` objects to JSON fields and contributes compile results and error categories to the session summary.

| Method | Description |
|---|---|
| `boolean supports(TelemetryEvent event)` | Returns `true` for `CompileEvent` instances. |
| `void addFields(TelemetryEvent event, Map<String, Object> out)` | Adds `attemptId`, `project`, and `success`; for errors, also adds `errorCode`, `category`, `line`, and `message`. |
| `void accumulate(TelemetryEvent event, SummaryBuilder builder)` | Adds the compile row to the summary builder. |
| `String projectOf(TelemetryEvent event)` | Returns the compile event's project name. |

### ExecutionEventMapper

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/ExecutionEventMapper.java) | Author: Josiah | Implements: `EventMapper`

Maps `ExecutionEvent` objects to JSON fields and counts runs and runtime exceptions for the session summary.

| Method | Description |
|---|---|
| `boolean supports(TelemetryEvent event)` | Returns `true` for `ExecutionEvent` instances. |
| `void addFields(TelemetryEvent event, Map<String, Object> out)` | Adds `project`, `kind`, `outcome`, `className`, `methodName`, `parameterCount`, and `resultType`. |
| `void accumulate(TelemetryEvent event, SummaryBuilder builder)` | Counts the run and whether its outcome was `EXCEPTION`. |
| `String projectOf(TelemetryEvent event)` | Returns the execution event's project name. |

### InteractionEventMapper

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/InteractionEventMapper.java) | Author: Josiah | Implements: `EventMapper`

Maps `InteractionTelemetryEvent` objects to JSON fields.

| Method | Description |
|---|---|
| `boolean supports(TelemetryEvent event)` | Returns `true` for `InteractionTelemetryEvent` instances. |
| `void addFields(TelemetryEvent event, Map<String, Object> out)` | Adds `project`, `kind`, `gapSincePreviousMs`, and `idle`; adds `detail` for edit events and `null` for other interaction kinds. |
| `String projectOf(TelemetryEvent event)` | Returns the interaction event's project name. |

### LifecycleEventMapper

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/LifecycleEventMapper.java) | Author: Josiah | Implements: `EventMapper`

Maps `LifecycleEvent` objects to JSON fields.

| Method | Description |
|---|---|
| `boolean supports(TelemetryEvent event)` | Returns `true` for `LifecycleEvent` instances. |
| `void addFields(TelemetryEvent event, Map<String, Object> out)` | Adds `project`, `className`, and `detail`. |
| `String projectOf(TelemetryEvent event)` | Returns the lifecycle event's project name. |

### EventMappers

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/EventMappers.java) | Author: Josiah | Utility class

Provides the default event mappers used by the serializer and summary code.

| Method | Description |
|---|---|
| `static List<EventMapper> defaults()` | Returns the default compile, execution, lifecycle, and interaction mappers. |

### ProjectDirectoryTracker

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/ProjectDirectoryTracker.java) | Author: Josiah

Remembers the directory of the most recently opened project so an export can still locate the project folder after BlueJ closes it.

| Field | Type | Description |
|---|---|---|
| `lastKnownDir` | `Path` | Most recently recorded project directory; accessed as a `volatile` field |

| Method | Description |
|---|---|
| `void projectOpened(Path dir)` | Records a non-null project directory. |
| `Optional<Path> getLastKnownDir()` | Returns the last recorded directory, or an empty optional if none has been recorded. |

### SessionSummary

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/SessionSummary.java) | Author: Josiah | Kind: record (immutable)

Contains totals derived from a collection of telemetry events.

| Component | Type | Description |
|---|---|---|
| `totalCompilations` | `int` | Number of distinct compile attempts |
| `successfulCompilations` | `int` | Number of attempts with a success event |
| `failedCompilations` | `int` | Number of attempts with an error event |
| `totalRuns` | `int` | Number of execution events |
| `runtimeExceptions` | `int` | Number of runs that ended with an exception |
| `errorCountsByCategory` | `Map<String, Integer>` | Error counts grouped by category |
| `compileIntervalsMillis` | `List<Long>` | Time intervals between compile-attempt start timestamps |

| Method | Description |
|---|---|
| `static SessionSummary from(List<TelemetryEvent> events)` | Builds a summary using the default event mappers. |
| `static SessionSummary from(List<TelemetryEvent> events, List<EventMapper> mappers)` | Builds a summary using the supplied event mappers. |

### SummaryBuilder

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/SummaryBuilder.java) | Author: Josiah

Accumulates compile and execution totals as event mappers report events, then builds an immutable `SessionSummary`.

| Field | Type | Description |
|---|---|---|
| `attemptStart` | `Map<Long, Long>` | First timestamp seen for each compile attempt |
| `succeeded` | `Set<Long>` | Compile attempts with a success event |
| `failed` | `Set<Long>` | Compile attempts with an error event |
| `categories` | `Map<String, Integer>` | Error counts by category |
| `runs` | `int` | Number of execution events |
| `exceptions` | `int` | Number of execution events with an exception outcome |

| Method | Description |
|---|---|
| `SummaryBuilder()` | Initializes category totals to zero. |
| `void compileRow(long attemptId, long timestamp, boolean success, String category)` | Records a compile row; a null error category counts as `OTHER`. |
| `void run(boolean threwException)` | Records a run and, when applicable, a runtime exception. |
| `SessionSummary build()` | Builds the summary, including sorted intervals between compile-attempt start times. |

### TelemetryJsonSerialiser

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/TelemetryJsonSerialiser.java) | Author: Josiah

Builds a session JSON document from telemetry events. The document contains a schema version, session metadata and summary totals, and an array of mapped events.

| Field | Type | Description |
|---|---|---|
| `SCHEMA_VERSION` | `String` | Public schema version, currently `"1.0"` |
| `mappers` | `List<EventMapper>` | Event mappers used for serialization, project filtering, and summaries |
| `gson` | `Gson` | Pretty-printing Gson serializer with HTML escaping disabled |

| Method | Description |
|---|---|
| `TelemetryJsonSerialiser()` | Creates a serializer with the default event mappers. |
| `TelemetryJsonSerialiser(List<EventMapper> mappers)` | Creates a serializer with the supplied mappers. |
| `String serialise(List<TelemetryEvent> events, String studentId, long sessionStartMillis, long sessionEndMillis)` | Serializes the session document as JSON. |
| `List<TelemetryEvent> eventsForProject(List<TelemetryEvent> events, String project)` | Returns events for the requested project, including events whose project is unknown. |
| `private String projectOf(TelemetryEvent event)` | Finds the project using the first mapper that supports the event. |
| `private Map<String, Object> eventToMap(TelemetryEvent event)` | Builds the common and event-specific JSON fields for one event. |
| `Map<String, Object> buildDocument(List<TelemetryEvent> events, String studentId, long startMillis, long endMillis)` | Builds the complete session document; package-private for use within the package and tests. |
| `private static String iso(long millis)` | Converts a millisecond timestamp to an ISO-8601 string. |

### SessionExporter

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/json/SessionExporter.java) | Author: Josiah

Writes serialized telemetry to a session JSON file in a project directory. The output file is named using the session start time and is overwritten when exported again.

| Field | Type | Description |
|---|---|---|
| `STAMP` | `DateTimeFormatter` | Formats the session start time for the filename |
| `collector` | `EventCollector` | Supplies the collected events |
| `serialiser` | `TelemetryJsonSerialiser` | Converts events and session metadata to JSON |
| `studentId` | `String` | Student identifier written to the session document |
| `sessionStartMillis` | `long` | Session start timestamp |
| `clock` | `LongSupplier` | Supplies the session end timestamp at export time |
| `lastExportedCounts` | `Map<Path, Integer>` | Tracks the last exported event count for each directory |

| Method | Description |
|---|---|
| `SessionExporter(EventCollector collector, TelemetryJsonSerialiser serialiser, String studentId, long sessionStartMillis, LongSupplier clock)` | Creates an exporter with its collector, serializer, student ID, session start, and clock. |
| `synchronized Path export(Path dir)` | Writes all collected events to the session file in the directory. |
| `synchronized Optional<Path> exportIfNew(Path dir)` | Writes events belonging to the directory's project only when events exist and their count differs from the last export. |
| `private Path write(Path dir, List<TelemetryEvent> events)` | Serializes the events, creates the directory if needed, writes the JSON file, and records the exported event count. |

---

## Package `comp3607_project.adapter` addition

### BlueJCompileAdapter

[Source](https://github.com/JOSIAHTHEPROGRAMMER/comp3607_project/blob/main/src/main/java/comp3607_project/adapter/BlueJCompileAdapter.java) | Author: Josiah | Implements: BlueJ's `CompileListener`

Receives BlueJ compile callbacks and forwards user-triggered compile events to `CompileTracker`. It ignores compile warnings and prevents runtime exceptions in telemetry handling from reaching BlueJ.

| Field | Type | Description |
|---|---|---|
| `tracker` | `CompileTracker` | Receives translated compile events |

| Method | Description |
|---|---|
| `BlueJCompileAdapter(CompileTracker tracker)` | Creates the adapter. |
| `void compileStarted(CompileEvent event)` | Forwards a user-triggered compile-start callback to the tracker. |
| `void compileError(CompileEvent event)` | Forwards the project, file, line, and error message to the tracker. |
| `void compileWarning(CompileEvent event)` | Ignores the warning; warnings are outside the telemetry scope. |
| `void compileSucceeded(CompileEvent event)` | Forwards the compile-success callback to the tracker. |
| `void compileFailed(CompileEvent event)` | Forwards the compile-failed callback to the tracker. |
| `private void forward(CompileEvent event, String label, Runnable action)` | Runs the action only for user-generated compiles and logs any `RuntimeException`. |
| `private String projectOf(CompileEvent event)` | Gets the project name from the parent directory of the first source file, or returns `"unknown"` when unavailable. |
| `private String fileOf(CompileEvent event)` | Gets the first source file's name, or returns `null` when unavailable. |

---
