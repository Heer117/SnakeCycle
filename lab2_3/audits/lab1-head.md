# Code Smell Audit — Lab 1 Head

Lab-1 commit: `6b610a5` (`feat/multiplayer`)

Review rules applied:
- Report only findings with a concrete `file:line` location.
- Use C1–C4 confidence.
- Treat design/code-smell findings as maintainability concerns, not correctness bugs.
- This report describes the Lab-1 code after the second-player feature was added.

## Findings

### 1. Large Class — `Game`
- **Location:** `snakeCycle.cpp:570-943`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** `Game` now owns two snakes, two scores, player-loss state, input handling for two players, collision rules, food handling, rendering coordination, game-over handling, restart, and lifecycle.
- **Why it is a smell:** The feature increased the amount of state and branching inside an already multi-responsibility class. Future multiplayer-related changes must touch the same class in several places.
- **Likely refactoring:** Extract player state/behavior and collision or game-rule services.

### 2. Long Method — `Game::processInput`
- **Location:** `snakeCycle.cpp:720-775`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method handles platform-specific keyboard decoding plus separate movement mappings for both players, pause, and quit.
- **Why it is a smell:** The second player duplicated movement-routing logic inside an already platform-specific method.
- **Likely refactoring:** Extract input decoding and player-command routing.

### 3. Long Method — `Game::update`
- **Location:** `snakeCycle.cpp:777-856`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method moves both snakes, updates speed, checks wall/self/cross-player/head-to-head collisions, records the losing player, checks food for both players, updates scores, grows snakes, and regenerates food.
- **Why it is a smell:** Several distinct game rules are now combined, and the method contains near-symmetric Player 1/Player 2 logic.
- **Likely refactoring:** Extract collision handling and player-specific food handling.

### 4. Large Class — `GameBoard`
- **Location:** `snakeCycle.cpp:348-569`
- **Confidence:** C3
- **Severity:** LOW (design smell)
- **Evidence:** The class now stores separate cached scores and lengths for both players and renders the expanded multiplayer statistics/control panel in addition to border, snake, food, and pause UI.
- **Why it is a smell:** The multiplayer feature increased the presentation state maintained by this class.
- **Likely refactoring:** Extract statistics/presentation state.

### 5. Long Parameter List — `GameBoard::displayHeader`
- **Location:** `snakeCycle.cpp:447`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method takes six independent values: `score1`, `score2`, `highScore`, `length1`, `length2`, and `level`.
- **Why it is a smell:** The multiplayer feature expanded an already parameter-heavy display API with multiple related values.
- **Likely refactoring:** Introduce a statistics/display-state object.

### 6. Long Parameter List / Data Clump — `Food::generateFood`
- **Location:** `snakeCycle.cpp:250`
- **Confidence:** C4
- **Severity:** LOW (design smell)
- **Evidence:** The method now takes `width`, `height`, `body1`, and `body2`, with the two snake bodies repeatedly passed together from game setup, food consumption, and restart.
- **Why it is a smell:** The feature exposed the occupancy of multiple snakes as separate parameters rather than one abstraction.
- **Likely refactoring:** Introduce a board/occupancy abstraction or parameter object.

### 7. Duplicate Code — player-specific input routing
- **Location:** `snakeCycle.cpp:728-741` and `snakeCycle.cpp:736-741`
- **Confidence:** C3
- **Severity:** LOW
- **Evidence:** Player-specific direction mappings are repeated in both Windows and Unix input branches, and the pause/quit mappings are also repeated.
- **Why it is a smell:** Future changes to controls can require edits in multiple platform branches.
- **Likely refactoring:** Normalize decoded keys before routing them to player actions.

### 8. Duplicate Code — player-specific food handling
- **Location:** `snakeCycle.cpp:843-855`
- **Confidence:** C4
- **Severity:** LOW
- **Evidence:** The Player 1 and Player 2 food branches perform the same sequence: add food value, grow the snake, mark food eaten, store old food position, and regenerate food.
- **Why it is a smell:** The same behavior is duplicated with only the selected player changed.
- **Likely refactoring:** Extract a helper that applies food consumption to a selected player.

### 9. Divergent Change — `Game`
- **Location:** `snakeCycle.cpp:720-856`
- **Confidence:** C3
- **Severity:** LOW
- **Evidence:** The multiplayer feature required changes to `Game` for input, movement, collision detection, scoring, food consumption, game-over state, and rendering coordination.
- **Why it is a smell:** The same class is being modified for several different reasons as the feature grows.
- **Likely refactoring:** Move player-specific behavior and game rules into focused collaborators.

## Findings deliberately NOT posted as confirmed smells

1. **Switch Statements — `Snake::move`, `snakeCycle.cpp:305-310` — rejected.** This is a simple closed enum-to-movement mapping, not complex type-code behavior.
2. **Data Class — `Position`, `snakeCycle.cpp:232-237` — rejected.** It is a value object with equality semantics and a clear domain role.
3. **Large Class — `Snake`, `snakeCycle.cpp:274-346` — rejected.** Although it has several methods, those methods all belong to the single Snake abstraction and its state; splitting it merely because it has multiple methods would not demonstrate a concrete maintenance benefit.

## Summary

Compared with `main`, Lab 1 increases the structural pressure around `Game`, `GameBoard`, `Food::generateFood`, and input/update logic. The clearest new duplication is the symmetric Player 1/Player 2 behavior in `update`, and the clearest parameter-list growth is in `displayHeader` and `generateFood`.
