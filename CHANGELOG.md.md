# BSLib Changelog: Bug Fixes & Improvements

This document describes all changes made to the BSLib codebase during the audit, including bug fixes, improvements, and structural changes.

## Structural Changes

The project structure was reorganized to follow standard Maven conventions. The original archive contained two duplicate source trees (`java/` and `main/java/`) with identical content, as well as POM files with non-standard names (`pombslib-parent.xml` and `pombsl-api.xml`). The corrected project now has a clean layout with a single source tree and properly named `pom.xml` files.

| Before (Original) | After (Fixed) |
|---|---|
| `java/io/github/...` (duplicate) | Removed |
| `main/java/io/github/...` | `bslib-api/src/main/java/io/github/...` |
| `pombslib-parent.xml` | `pom.xml` |
| `pombsl-api.xml` | `bslib-api/pom.xml` |

## Bug Fixes

The following table summarizes all bugs that were identified and fixed.

| File | Bug | Severity | Fix |
|---|---|---|---|
| `Reactive.java` | The `version` field was not `volatile`, meaning GUI polling could miss state updates in multi-threaded scenarios. | High | Made the field `volatile`. |
| `Msg.java` | Locale resolution tried the general language code (e.g., `"ru"`) before the specific locale (e.g., `"ru_ru"`). If both configs existed, the more specific one was never used. | Medium | Reversed the resolution order: full locale first, then language-only. |
| `PluginScanner.java` | Classes that were both `@Command` handlers and `Listener` implementations were only registered as commands. Their event handlers were silently dropped. | High | Removed the mutual exclusion check, allowing a class to be registered in both lists. |
| `ReactiveMenu.java` (DeclarativeMenu) | The `Menu` superclass constructor calls `setup()`, which in `DeclarativeMenu` called `rerender()`. However, the `renderFn` field was not yet assigned (it was set after `super()` returned), so the initial render was always a no-op. | High | Deferred the initial render to after all fields are assigned in the constructor. The `setup()` method is now a no-op, and `rerender()` is called explicitly at the end of the constructor. |
| `States.java` | The `shutdown(Plugin plugin)` method ignored the `plugin` parameter and shut down all state managers for all plugins. | High | Added `getPlugin()` to `StateManager` and implemented proper filtering in `shutdown(Plugin)` so only the specified plugin's managers are affected. |
| `ReactiveBinding.java` | Scoreboard and BossBar builders registered `onSet` listeners on `Reactive` objects but never removed them when `destroy()` was called. This caused listener accumulation (memory leak). | Medium | Tracked all registered listeners and added cleanup logic to the `Destroyable.destroy()` implementation. |

## Improvements

The following enhancements were made to improve the API, developer experience, and robustness of the library.

| File | Improvement | Description |
|---|---|---|
| `Reactive.java` | Added `removeChangeListener()` and `removeSetListener()` | Allows developers to unsubscribe specific listeners, preventing memory leaks in long-lived reactive objects. |
| `ReactiveList.java` | Implemented `Iterable<T>` interface | `ReactiveList` can now be used in `for-each` loops directly (e.g., `for (String s : myList)`). |
| `ReactiveList.java` | Added `forEach()` and `stream()` methods | Enables functional-style iteration and stream processing over the list's elements. |
| `ReactiveList.java` | Added `removeListener()` and `clearListeners()` | Allows cleanup of registered change listeners. |
| `ReactiveMap.java` | Added `keys()`, `values()`, `forEach()` | Provides convenient read-only access to the map's key set and value collection, plus a `BiConsumer`-based iteration method. |
| `ReactiveMap.java` | Added `removeMapListener()`, `removeEntryListener()`, `clearListeners()` | Allows cleanup of registered listeners. |
| `ReactiveMap.java` | Added `toString()` | Provides a human-readable representation for debugging. |
| `ReactiveMap.java` | Fixed `putAll()` to also notify entry listeners | Previously, `putAll()` only notified map-level listeners, not per-entry listeners. |
| `Cooldowns.java` | Added `clearPlayer()`, `cleanup()`, `startCleanupTask()` | `clearPlayer()` removes all cooldowns for a specific player (useful on quit). `cleanup()` removes expired entries from memory. `startCleanupTask()` starts a periodic background task to prevent memory leaks from abandoned cooldowns. |
| `StateManager.java` | Added `getPlugin()` method | Exposes the owning plugin reference, enabling proper filtering in `States.shutdown(Plugin)`. |

## Documentation

A comprehensive documentation suite was created in the `docs/` directory, covering all major modules of the library with practical code examples.

| Document | Description |
|---|---|
| `README.md` | Project overview, features, and getting started guide. |
| `docs/COMMANDS.md` | Command framework with annotations, tab completion, and optional arguments. |
| `docs/GUI.md` | GUI system covering `Menu`, `LayoutMenu`, and `ReactiveMenu`. |
| `docs/REACTIVE.md` | Reactive state system including `Reactive`, `ReactiveList`, `ReactiveMap`, and integrations. |
| `docs/STATE.md` | State persistence engine with `@State`, `@StateKey`, loading, saving, and autosave. |
| `docs/OTHER_MODULES.md` | Messages (`Msg`), Cooldowns, Async Tasks (`Tasks`), and Dependency Injection. |
