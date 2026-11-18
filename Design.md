# Design

This page explains how the project and class lifecycle and execution event modules are designed, and why. Author of all code described here: [YOUR NAME]. Class-level details are in the [API Reference](API-Reference).

## 1. Architecture

The design has one rule: **only a thin layer of adapter classes touches BlueJ.** Everything else is plain Java that can be tested without opening BlueJ.

| Layer | Classes | Responsibility |
|---|---|---|
| Entry point | [HelloExtension](API-Reference#helloextension) | Loaded by BlueJ; creates and wires everything; registers listeners |
| Adapters | [BlueJLifecycleAdapter](API-Reference#bluejlifecycleadapter), [BlueJExecutionAdapter](API-Reference#bluejexecutionadapter) | Receive BlueJ callbacks and translate them into plain calls |
| Logic | [LifecycleTracker](API-Reference#lifecycletracker), [ExecutionTracker](API-Reference#executiontracker) | Decide which event to produce, keep counters |
| Data | [LifecycleEvent](API-Reference#lifecycleevent), [ExecutionEvent](API-Reference#executionevent), [InvocationInfo](API-Reference#invocationinfo) and the enums | Immutable descriptions of what happened |
| Output boundary | [TelemetryEvent](API-Reference#telemetryevent), [EventSink](API-Reference#eventsink), [ConsoleSink](API-Reference#consolesink) | Where events leave the module (the team's queue plugs in here) |

## 2. Overall class diagram

Classes marked `BlueJ API` belong to BlueJ; everything else is ours.

```mermaid
classDiagram
    direction TB

    class Extension {
        <<BlueJ API>>
    }
    class PackageListener {
        <<BlueJ API interface>>
        +packageOpened(PackageEvent ev)
        +packageClosing(PackageEvent ev)
    }
    class ClassListener {
        <<BlueJ API interface>>
        +classStateChanged(ClassEvent ev)
        +classNameChanged(ClassEvent ev)
        +classRemoved(ClassEvent ev)
    }
    class InvocationFinishedListener {
        <<BlueJ API interface>>
        +invocationFinished(InvocationFinishedEvent ev)
    }

    class HelloExtension {
        +startup(BlueJ bluej)
        +terminate()
    }
    class BlueJLifecycleAdapter {
        -LifecycleTracker tracker
    }
    class BlueJExecutionAdapter {
        -ExecutionTracker tracker
    }

    class LifecycleTracker {
        -EventSink sink
        -LongSupplier clock
        -long settleMillis
        +projectOpened(String project, Collection existingClasses)
        +projectClosed(String project)
        +classStateChanged(String project, String className, boolean compiled, boolean hasError)
        +classRenamed(String project, String oldName, String newName)
        +classRemoved(String project, String className)
    }
    class ExecutionTracker {
        -EventSink sink
        -LongSupplier clock
        -int totalRuns
        +invocationFinished(InvocationInfo info)
        +getTotalRuns() int
    }

    class TelemetryEvent {
        <<interface>>
        +getEventType() String
        +getTimestamp() long
        +getTarget() String
    }
    class EventSink {
        <<interface>>
        +accept(TelemetryEvent event)
    }
    class ConsoleSink {
        +accept(TelemetryEvent event)
    }

    class LifecycleEvent {
        -LifecycleEventType type
        -long timestamp
        -String project
        -String className
        -String detail
    }
    class ExecutionEvent {
        -ExecutionKind kind
        -long timestamp
        -InvocationInfo info
    }
    class InvocationInfo {
        <<record>>
        String project
        String className
        String objectName
        String methodName
        int parameterCount
        ExecutionOutcome outcome
        String resultType
    }
    class LifecycleEventType {
        <<enumeration>>
        PROJECT_OPENED
        PROJECT_CLOSED
        CLASS_CREATED
        CLASS_MODIFIED
        CLASS_RENAMED
        CLASS_DELETED
    }
    class ExecutionKind {
        <<enumeration>>
        CONSTRUCTOR
        INSTANCE_METHOD
        STATIC_METHOD
        MAIN_METHOD
        UNKNOWN
    }
    class ExecutionOutcome {
        <<enumeration>>
        COMPLETED
        EXCEPTION
        TERMINATED
        UNKNOWN
    }

    HelloExtension --|> Extension
    HelloExtension ..> BlueJLifecycleAdapter : creates and registers
    HelloExtension ..> BlueJExecutionAdapter : creates and registers
    HelloExtension ..> ConsoleSink : creates

    BlueJLifecycleAdapter ..|> PackageListener
    BlueJLifecycleAdapter ..|> ClassListener
    BlueJExecutionAdapter ..|> InvocationFinishedListener

    BlueJLifecycleAdapter --> LifecycleTracker : calls
    BlueJExecutionAdapter --> ExecutionTracker : calls
    BlueJExecutionAdapter ..> InvocationInfo : builds

    LifecycleTracker --> EventSink : emits to
    ExecutionTracker --> EventSink : emits to
    LifecycleTracker ..> LifecycleEvent : creates
    ExecutionTracker ..> ExecutionEvent : creates

    ConsoleSink ..|> EventSink
    LifecycleEvent ..|> TelemetryEvent
    ExecutionEvent ..|> TelemetryEvent
    EventSink ..> TelemetryEvent : accepts

    LifecycleEvent --> LifecycleEventType
    ExecutionEvent --> ExecutionKind
    ExecutionEvent --> InvocationInfo
    InvocationInfo --> ExecutionOutcome
```

## 3. How an event flows at run time

This sequence shows a student running `divide(4, 0)` on an object `calc1`.

```mermaid
sequenceDiagram
    actor Student
    participant BlueJ
    participant Adapter as BlueJExecutionAdapter
    participant Tracker as ExecutionTracker
    participant Sink as EventSink

    Student->>BlueJ: runs divide(4, 0) on calc1
    BlueJ->>Adapter: invocationFinished(event)
    Adapter->>Adapter: read names, parameter count, outcome
    Adapter->>Tracker: invocationFinished(InvocationInfo)
    Tracker->>Tracker: classify kind, update counters
    Tracker->>Sink: accept(ExecutionEvent)
    Note over Sink: ConsoleSink prints the event, the team queue stores it
```

---

## 4. Design patterns

Three patterns are used in this module (Singleton is not used anywhere).

| # | Pattern | Where it is applied |
|---|---|---|
| 1 | Observer | BlueJ's listener interfaces; `BlueJLifecycleAdapter` and `BlueJExecutionAdapter` are the observers; registration in `HelloExtension.startup` |
| 2 | Adapter | `BlueJLifecycleAdapter` and `BlueJExecutionAdapter` adapt the BlueJ-free trackers to BlueJ's listener interfaces |
| 3 | Strategy | `EventSink` with `ConsoleSink` (and the team's queue) as interchangeable strategies used by both trackers |

### 4.1 Observer

**Intent.** Let objects react to changes in another object without that object knowing who they are.

**Where.** BlueJ is the subject. It offers `addPackageListener`, `addClassListener` and `addInvocationFinishedListener`, and it calls every registered listener when a project opens, a class changes or a run finishes. Our two adapters are concrete observers.

```mermaid
classDiagram
    class BlueJ {
        <<Subject, BlueJ API>>
        +addPackageListener(PackageListener listener)
        +addClassListener(ClassListener listener)
        +addInvocationFinishedListener(InvocationFinishedListener listener)
    }
    class PackageListener {
        <<Observer interface>>
        +packageOpened(PackageEvent ev)
        +packageClosing(PackageEvent ev)
    }
    class ClassListener {
        <<Observer interface>>
        +classStateChanged(ClassEvent ev)
        +classNameChanged(ClassEvent ev)
        +classRemoved(ClassEvent ev)
    }
    class InvocationFinishedListener {
        <<Observer interface>>
        +invocationFinished(InvocationFinishedEvent ev)
    }
    class BlueJLifecycleAdapter {
        <<Concrete observer>>
    }
    class BlueJExecutionAdapter {
        <<Concrete observer>>
    }

    BlueJ o-- PackageListener : notifies
    BlueJ o-- ClassListener : notifies
    BlueJ o-- InvocationFinishedListener : notifies
    BlueJLifecycleAdapter ..|> PackageListener
    BlueJLifecycleAdapter ..|> ClassListener
    BlueJExecutionAdapter ..|> InvocationFinishedListener
```

**Code.** Registration happens in [`HelloExtension.startup`](API-Reference#helloextension):

```java
@Override
public void startup(BlueJ bluej) {
    EventSink sink = new ConsoleSink();

    LifecycleTracker lifecycleTracker = new LifecycleTracker(sink, System::currentTimeMillis);
    BlueJLifecycleAdapter lifecycleAdapter = new BlueJLifecycleAdapter(lifecycleTracker);
    bluej.addPackageListener(lifecycleAdapter);
    bluej.addClassListener(lifecycleAdapter);

    ExecutionTracker executionTracker = new ExecutionTracker(sink, System::currentTimeMillis);
    bluej.addInvocationFinishedListener(new BlueJExecutionAdapter(executionTracker));

    System.out.println("[Telemetry] extension started");
}
```

Annotation:

1. `bluej.addPackageListener(lifecycleAdapter)` and `bluej.addClassListener(lifecycleAdapter)` register the same adapter object for two kinds of notification. BlueJ now calls `packageOpened`, `packageClosing`, `classStateChanged`, `classNameChanged` and `classRemoved` on it.
2. `bluej.addInvocationFinishedListener(new BlueJExecutionAdapter(...))` registers the execution observer. BlueJ calls `invocationFinished` on it after each object creation or method call.
3. The plugin never polls BlueJ. It only reacts, so there is no overhead while the student is idle.

**Benefits.** The plugin adds telemetry without changing BlueJ. BlueJ does not know our classes exist, and more observers (for example a teammate's compile listener) can be registered beside ours without any change to ours. Events arrive exactly when they happen, which gives accurate timestamps.

### 4.2 Adapter

**Intent.** Make a class usable through an interface it does not implement, without changing the class.

**Where.** BlueJ expects objects that implement its listener interfaces (the target interface). Our trackers have a different, BlueJ-free interface made of plain strings and booleans (the adaptee). The adapter classes sit in between: they implement BlueJ's interfaces and delegate to the trackers.

```mermaid
classDiagram
    class BlueJ {
        <<Client, BlueJ API>>
    }
    class ClassListener {
        <<Target interface>>
        +classStateChanged(ClassEvent ev)
        +classNameChanged(ClassEvent ev)
        +classRemoved(ClassEvent ev)
    }
    class BlueJLifecycleAdapter {
        <<Adapter>>
        -LifecycleTracker tracker
    }
    class LifecycleTracker {
        <<Adaptee>>
        +classStateChanged(String project, String className, boolean compiled, boolean hasError)
        +classRenamed(String project, String oldName, String newName)
        +classRemoved(String project, String className)
    }

    BlueJ --> ClassListener : uses
    BlueJLifecycleAdapter ..|> ClassListener
    BlueJLifecycleAdapter --> LifecycleTracker : delegates to
```

The same arrangement applies to `BlueJExecutionAdapter` (target `InvocationFinishedListener`, adaptee `ExecutionTracker`).

**Code.** From [`BlueJLifecycleAdapter`](API-Reference#bluejlifecycleadapter):

```java
@Override
public void classNameChanged(ClassEvent ev) {
    try {
        tracker.classRenamed(projectOf(ev), ev.getOldName(), ev.getBClass().getName());
    } catch (ExtensionException e) {
        System.out.println("[Telemetry] class rename event failed: " + e.getMessage());
    }
}
```

and from [`BlueJExecutionAdapter`](API-Reference#bluejexecutionadapter):

```java
private ExecutionOutcome outcomeOf(InvocationFinishedEvent.EventType type) {
    if (type == null) {
        return ExecutionOutcome.UNKNOWN;
    }
    return switch (type) {
        case NORMAL_EXIT -> ExecutionOutcome.COMPLETED;
        case EXCEPTION_EXIT -> ExecutionOutcome.EXCEPTION;
        case TERMINATED_EXIT -> ExecutionOutcome.TERMINATED;
        case UNKNOWN_EXIT -> ExecutionOutcome.UNKNOWN;
    };
}
```

Annotation:

1. In `classNameChanged`, the BlueJ `ClassEvent` is unpacked into two plain strings (old and new name) plus the project name, and `tracker.classRenamed` receives only those strings. The tracker never sees a BlueJ type.
2. The `catch` block is part of the adapter's job: a failure inside BlueJ's objects is contained here and logged. It cannot reach the tracker or break BlueJ.
3. `outcomeOf` converts BlueJ's own enum into the module's `ExecutionOutcome`. If BlueJ's enum changes, only this method changes.

**Benefits.** The BlueJ dependency is isolated in two classes. The trackers and events can be unit tested with ordinary objects (see [Testing and Evaluation](Testing-and-Evaluation)), and the module could be reused with another host by writing a new adapter.

### 4.3 Strategy

**Intent.** Define a family of interchangeable behaviours behind one interface and let the client choose one.

**Where.** Both trackers need to "do something" with each finished event. That behaviour is `EventSink.accept`. `ConsoleSink` prints the event; the team's queue is another implementation; tests use a lambda that stores events in a list. The trackers (the contexts) do not know which one they hold.

```mermaid
classDiagram
    class LifecycleTracker {
        <<Context>>
        -EventSink sink
    }
    class ExecutionTracker {
        <<Context>>
        -EventSink sink
    }
    class EventSink {
        <<Strategy interface>>
        +accept(TelemetryEvent event)
    }
    class ConsoleSink {
        <<Concrete strategy>>
        +accept(TelemetryEvent event)
    }
    class TeamQueueSink {
        <<Concrete strategy, team queue>>
        +accept(TelemetryEvent event)
    }

    LifecycleTracker --> EventSink
    ExecutionTracker --> EventSink
    ConsoleSink ..|> EventSink
    TeamQueueSink ..|> EventSink
```

**Code.** The strategy interface and one concrete strategy:

```java
public interface EventSink {
    void accept(TelemetryEvent event);
}
```

```java
public class ConsoleSink implements EventSink {
    @Override
    public void accept(TelemetryEvent event) {
        System.out.println("[Telemetry] " + event);
    }
}
```

and the context using it, from [`LifecycleTracker`](API-Reference#lifecycletracker):

```java
private void emit(LifecycleEventType type, String project, String className, String detail) {
    sink.accept(new LifecycleEvent(type, clock.getAsLong(), project, className, detail));
}
```

Annotation:

1. `EventSink` has a single method, so a strategy is easy to write: `ConsoleSink` is four lines.
2. `emit` builds the event and hands it over through `sink.accept(...)`. It does not say where the event goes.
3. The sink is passed into the constructor, so the choice of strategy is made once, in `HelloExtension.startup` (`new ConsoleSink()`), and could be switched to the queue by changing that one line.

**Benefits.** Changing where events go (console, queue, file) needs no change to the trackers. During development the console strategy made every event visible in BlueJ's log, and the unit tests use a list-collecting strategy to check events exactly.

---

## 5. SOLID principles

| Principle | How the design follows it | Where |
|---|---|---|
| **S**ingle Responsibility | Each class has one reason to change. Adapters only translate. Trackers only decide which event to emit. Events only hold data. `ConsoleSink` only prints. | `BlueJLifecycleAdapter`, `LifecycleTracker`, `LifecycleEvent`, `ConsoleSink` |
| **O**pen/Closed | New destinations for events (a queue, a file) are added by writing a new `EventSink`, with no change to the trackers. A teammate's component can also emit events by implementing `TelemetryEvent`. | `EventSink`, `TelemetryEvent` |
| **L**iskov Substitution | Any `EventSink` can replace `ConsoleSink`, and any `TelemetryEvent` can replace a `LifecycleEvent`, without the code that uses them behaving incorrectly. The unit tests substitute a list-collecting sink for the real one. | `LifecycleTrackerTest`, `ExecutionTrackerTest` |
| **I**nterface Segregation | The interfaces are small: `EventSink` has one method and `TelemetryEvent` has three. The adapters implement only the BlueJ listener interfaces they need, and lifecycle and execution observation are split into separate adapters. | `EventSink`, `TelemetryEvent`, the adapters |
| **D**ependency Inversion | The trackers depend on abstractions (`EventSink`, `LongSupplier`), not on `System.currentTimeMillis`, the console or BlueJ. The concrete choices are made at one place, `HelloExtension.startup`. | Tracker constructors |

The dependency-inversion point can be seen in the tracker constructor:

```java
public LifecycleTracker(EventSink sink, LongSupplier clock, long settleMillis) {
    this.sink = sink;
    this.clock = clock;
    this.settleMillis = settleMillis;
}
```

Because the clock is an injected `LongSupplier`, tests can move time by hand and check the five-second settle window without waiting.

**Trade-offs, stated honestly.**

- `HelloExtension` creates concrete classes with `new`. This is deliberate: it is the composition root, the one place that is allowed to know the concrete classes.
- Adding a new kind of lifecycle or execution event means adding a constant to an enum and a branch in a tracker. That is acceptable for a closed, small set of BlueJ events, and it keeps the code easy to follow.

---

## 6. Design decisions

| Decision | Reason |
|---|---|
| Events are immutable (`private final` fields, a record for `InvocationInfo`) | Events cross thread boundaries on their way to the queue; immutable objects are safe to share |
| Trackers' public methods are `synchronized` | BlueJ may deliver callbacks from different threads |
| Tracker output goes through `EventSink` | One integration point with the team's queue |
| Time comes from an injected `LongSupplier` | Makes time-dependent behaviour testable |
| Only the parameter **count** and the result **type** are recorded | Parameter values can contain student data; the Activity 1 scope says personal data is ignored |
| Adapters catch `ExtensionException` and `RuntimeException` and log | Telemetry must never disturb the student's work |
| A class seen for the first time is `CLASS_CREATED`; classes already in a project when it opens are remembered silently | BlueJ has no "class added" event, so creation is inferred from classes the tracker has not seen |
| A five-second "settle window" after a class is created or renamed | See the findings below |

## Findings from real BlueJ sessions that shaped the design

The design was driven by what BlueJ actually sends, which was checked by running the plugin and reading BlueJ's debug log.

| Observation | Evidence | Design response |
|---|---|---|
| BlueJ sends an "uncompiled" class-state signal about 5 ms after a class is created, although the student has not edited it | `CLASS_CREATED` for `Dog` at 1794645400838 ms, then an unwanted `CLASS_MODIFIED` at 1794645400843 ms | The settle window swallows the first "modified" signal after creation |
| BlueJ rewrites the class name inside the source file after a rename, which causes a second signal about 2 seconds later | `CLASS_RENAMED` at 1794645589919 ms, then an unwanted `CLASS_MODIFIED` for `Cat` at 1794645591878 ms | The same settle window after a rename (default 5000 ms, a constructor parameter) |
| Class state events only fire when the compile state changes | Two edits made while a class was already uncompiled produced one `CLASS_MODIFIED` | `CLASS_MODIFIED` is documented as "first edit since the last compile" |
| For a failed or terminated run, the method name is empty | Log line `EXECUTION_EXCEPTION ... object=calc1 method=null params=2` | `kindOf` classifies such runs as `INSTANCE_METHOD` when an object is known, otherwise `UNKNOWN`, instead of mistaking them for constructors |
| Reading the result of a `void` static method throws a `NullPointerException` inside BlueJ's event object | `could not read result: java.lang.NullPointerException` for `greet` and `main` | `BlueJExecutionAdapter.resultTypeOf` and `parameterCountOf` are defensive, so the run is still recorded |
| BlueJ sends a class event for a project that is still opening, which cannot be read | `class state event failed: Project .../exectest is closed` at start-up | The adapter catches `ExtensionException`, logs it and continues; at most one start-up event is lost |
| The API event carries no exception type or message and gives no access to console output | `ResultEvent: EXCEPTION_EXIT BClass=Calc objectName=calc1` and no output fields | Recorded as documented limits in the [Introduction](Introduction#boundaries-what-the-modules-do-and-do-not-do) |

The settle window has one known side effect: a genuine edit made within five seconds of creating or renaming a class is swallowed once. This was accepted because it removes far more false events than real ones, and the window length can be changed in the constructor.
