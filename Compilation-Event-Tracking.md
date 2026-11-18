# Compilation Event Tracking

**Author:** Josiah Alexis

## Purpose
Records every compile a student triggers in BlueJ: whether it succeeded, and for each error its
code, category, line number and message.

## Classes (package `comp3607_project.compile`, plus `adapter`)

| Class | Responsibility |
|---|---|
| `BlueJCompileAdapter` | Implements BlueJ's `CompileListener`. Forwards callbacks to the tracker. Ignores warnings and automatic (non-user) compiles. Derives the project name from the folder holding the source files. |
| `CompileTracker` | BlueJ-independent logic. Assigns an attempt id per compile, emits one `CompileEvent` per error or one per success, and always records a failed attempt even if BlueJ sent no error callback. |
| `CompileEvent` | Immutable `TelemetryEvent`. Created through the factories `CompileEvent.success(...)` and `CompileEvent.error(...)`. |
| `CompileErrorClassifier` | Maps a javac message to a javac-style code (e.g. `cant.resolve`) and a category (SYNTAX, SYMBOL, TYPE, OTHER). |
| `ClassificationRule` | One rule: message fragments mapped to a code and category. |

## Flow
1. BlueJ calls `compileStarted`, which starts a new attempt id.
2. Each `compileError` gives one `COMPILE_ERROR` event (code, category, line, message). All errors in the same compile share one attempt id.
3. `compileSucceeded` gives one `COMPILE_SUCCESS` event.
4. `compileFailed` closes the attempt. If no error callback arrived, it records an `unknown` error.
5. Events go to the shared `EventSink`.

## Error classification
BlueJ gives only the message text, not the javac code, so the classifier matches fragments in order:

| Category | Examples (code) |
|---|---|
| SYMBOL | `cannot find symbol` (cant.resolve), `already defined` (already.defined) |
| TYPE | `incompatible types` (prob.found.req), `missing return statement` (missing.ret.stmt) |
| SYNTAX | `';' expected` (expected), `reached end of file while parsing` (premature.eof) |
| OTHER | anything unrecognised (`unknown`) |

Rules are checked in order, so specific ones come first (`cannot find symbol` before the generic `expected`).

## Design
- **Adapter:** `BlueJCompileAdapter` isolates BlueJ types from the rest of the code.
- **Rule-based classification (Open/Closed):** a new error type is one new line in the rule list.
- **Single responsibility:** the adapter translates, the tracker holds state, the classifier classifies, the event holds data.
- **Dependency inversion:** the tracker depends on `EventSink` and a `LongSupplier` clock, so it is testable without BlueJ.

## Tests
`CompileErrorClassifierTest` (including real BlueJ messages), `CompileTrackerTest` (attempt ids, several errors per attempt, failure without error callback) and `CompileEventTest` (event types, targets, factories, `toString`). The adapter is excluded from coverage because it needs BlueJ's classes, and was verified manually in BlueJ.

## Limitations
- Classifier patterns come from javac's wording. Messages not covered become `unknown`/OTHER.
- The project name is the source folder's name, and only the first file of a compile is reported as the target.
- Warnings are not recorded.