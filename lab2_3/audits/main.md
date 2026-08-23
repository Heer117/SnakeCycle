# Code Smell Audit — `main`

Baseline commit: `b9ea0e0` (`main`)

Review rules applied:
- Report only findings with a concrete `file:line` location.
- Use C1–C4 confidence.
- Treat design/code-smell findings as maintainability concerns, not correctness bugs.
- Do not edit the source during this audit.

## Findings

### 1. Large Class — `Game`
- **Location:** `snakeCycle.cpp:544-853`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** `Game` owns game state, input handling, collision/game rules, scoring, speed/level calculation, rendering coordination, restart/game-over flow, and lifecycle/terminal setup.
- **Why it is a smell:** The class has several independent responsibilities and is difficult to change or test in isolation. A change to input, game rules, or presentation can require modifying the same class.
- **Likely refactoring:** Extract responsibilities into smaller collaborators.

### 2. Long Method — `Game::processInput`
- **Location:** `snakeCycle.cpp:690-745`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method handles Windows input, Unix escape sequences, movement mapping, pause, and quit behavior.
- **Why it is a smell:** Multiple platform-specific and game-level responsibilities are mixed in one method, making changes and testing harder.
- **Likely refactoring:** Extract platform/input decoding and game-command handling.

### 3. Long Method — `Game::showWelcomeScreen`
- **Location:** `snakeCycle.cpp:604-641`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method contains a large block of terminal layout, colors, instructional text, cursor movement, input flushing, and blocking input.
- **Why it is a smell:** Presentation construction and input waiting are combined in one method.
- **Likely refactoring:** Extract rendering sections and input waiting.

### 4. Long Method — `Game::update`
- **Location:** `snakeCycle.cpp:747-772`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method coordinates pause/game-over state, movement, speed calculation, wall collision, self collision, food collision, scoring, growth, and food regeneration.
- **Why it is a smell:** Several distinct game rules are coordinated in one method.
- **Likely refactoring:** Extract collision and food-handling operations while keeping `update` as orchestration.

### 5. Large Class — `GameBoard`
- **Location:** `snakeCycle.cpp:348-541`
- **Confidence:** C3
- **Severity:** LOW (design smell)
- **Evidence:** `GameBoard` contains board dimensions, rendering of border/snakes/food/header/pause messages, screen-state caching, and position validation.
- **Why it is a smell:** Rendering and game-board state are tightly combined, increasing the cost of changes to presentation.
- **Likely refactoring:** Separate terminal presentation from board/game-state concerns.

### 6. Long Parameter List — `GameBoard::displayHeader`
- **Location:** `snakeCycle.cpp:444`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method takes six parameters: `score`, `highScore`, `length`, and `level` plus the object context; after the Lab-1 feature this list grows further.
- **Why it is a smell:** Callers must supply several related pieces of display state individually.
- **Likely refactoring:** Introduce a small display/statistics value object or preserve whole objects.

### 7. Long Parameter List — `Food::generateFood`
- **Location:** `snakeCycle.cpp:250`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method receives `width`, `height`, and `snakeBody`.
- **Why it is a smell:** Food generation depends on several pieces of board/occupancy state that are passed separately.
- **Likely refactoring:** Pass a board/occupancy abstraction or encapsulate food placement.

### 8. Dead Code — `Game::isRunning`
- **Location:** `snakeCycle.cpp:821`
- **Confidence:** C4
- **Severity:** LOW
- **Evidence:** The method returns `gameRunning`, but no call to `isRunning()` exists in the repository.
- **Why it is a smell:** An unused public method adds API surface without serving current behavior.
- **Likely refactoring:** Remove it after confirming no external consumer exists.

## Findings deliberately NOT posted as confirmed smells

These are plausible catalog candidates, but they were rejected after context review and are recorded for Section 4 of the assignment.

1. **Switch Statements — `Snake::move`, `snakeCycle.cpp:305` — rejected.** The switch is over the `Direction` enum and directly maps each movement direction to a coordinate change. It is a compact, appropriate representation of a small closed set of directions, not a complex type-code dispatch.
2. **Data Class — `Position`, `snakeCycle.cpp:232-237` — rejected.** `Position` is a small value object with meaningful equality/inequality behavior. Having two coordinates does not by itself make it a harmful Data Class.
3. **Switch Statements — `Game::processInput`, `snakeCycle.cpp:695-712` — rejected.** The key switch maps a fixed set of keyboard commands to actions. Replacing this small input mapping with polymorphism would add complexity without a demonstrated benefit.

## Summary

The strongest baseline design concerns are the size/responsibility of `Game`, the long orchestration methods, and parameter lists that expose several pieces of state. The `isRunning` method is a concrete dead-code candidate. The rejected candidates above were kept out of the confirmed findings because the surrounding code provides a reasonable explanation for them.
