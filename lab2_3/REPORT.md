# Lab 2_3 — Group A__

---

## 1. Tool and install route — [3]

|                                     |                                                         |
| ----------------------------------- | ------------------------------------------------------- |
| Agent used for run 2                | TO FILL IN — name the CLI/agent actually used for Run 2 |
| `ubiquitous-language` install route | TO FILL IN — state the actual route used                |
| `refactoring/` pack install route   | TO FILL IN — state the actual route used                |

No installation failure is recorded in the submitted materials.

---

## 2. What I changed in the glossary — [4]

I reviewed the generated glossary and kept the domain terms that match the actual codebase: Player, Snake, Food, Board, Position, Direction, Score, Collision, Game Over, Pause, and Restart.

I clarified the distinction between **Player** and **Snake** because the code represents players through their snakes rather than through separate Player objects. I also separated **Score** from **Food Value**, since Score belongs to a player while Food Value is the number of points awarded by a food item.

I clarified **Board vs screen** by using Board for the game area and Console for terminal interaction. I also recorded the terminology drift where the domain concept Player is represented by `snake1` and `snake2` in the implementation.

---

## 3. Smell delta — [6]

Reports: `lab2_3/audits/main.md` (the code as received) and `lab2_3/audits/lab1-head.md` (after the Lab-1 PR).

|                                       | count | representative site (`file:line`)                  |
| ------------------------------------- | ----: | -------------------------------------------------- |
| Smells my Lab-1 PR **introduced**     |     2 | `snakeCycle.cpp:728-741`, `snakeCycle.cpp:843-855` |
| Smells my Lab-1 PR **left untouched** |     6 | `snakeCycle.cpp:570-943`                           |
| Smells my Lab-1 PR **removed**        |     0 | —                                                  |

The two introduced findings were duplicate player-specific input routing and duplicate player-specific food handling. The six existing design concerns remained present after the Lab-1 multiplayer change: Large Class, Long Method(s), GameBoard responsibility/size, long display parameters, and the Food parameter-list issue.

---

## 4. Rejected candidates — [6]

| smell reported   | `file:line`              | why it does not hold                                                                                                                                                                          |
| ---------------- | ------------------------ | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Switch Statement | `snakeCycle.cpp:305`     | The switch operates on the small closed `Direction` enum and directly maps each direction to a coordinate change. It is simple and appropriate here rather than a harmful type-code dispatch. |
| Data Class       | `snakeCycle.cpp:232-237` | `Position` is a small value object with meaningful equality and inequality behavior. Having two coordinates does not by itself make it a harmful Data Class.                                  |
| Switch Statement | `snakeCycle.cpp:695-712` | The switch maps a fixed set of keyboard commands to movement actions. Replacing this small mapping with polymorphism would add complexity without a demonstrated benefit.                     |

---

## 5. Commit map — [7]

| # | sha     | subject                          | what it is         |
| - | ------- | -------------------------------- | ------------------ |
| 1 | 73817d2 | Add ubiquitous language glossary | glossary           |
| 2 | ab3ea92 | Add code smell audits            | smell report       |
| 3 | 9998fd1 | Centralize snake count           | the refactor alone |
| 4 | c58826d | Add second player                | the feature alone  |

---

## 6. Two-run measurement — [4]

Run 1 is the Lab-1 `feat/multiplayer` branch. Run 2 is commit 4 alone.

|                                          | Run 1 (Lab 1)                                      | Run 2 (commit 4)                              |
| ---------------------------------------- | -------------------------------------------------- | --------------------------------------------- |
| Smells introduced                        | 2                                                  | 0                                             |
| Lines changed, `git diff --shortstat -w` | 1 file changed, 186 insertions(+), 96 deletions(-) | 1 file changed, 1 insertion(+), 1 deletion(-) |
| Lines changed, **raw** (no `-w`)         | 1 file changed, 186 insertions(+), 96 deletions(-) | 1 file changed, 1 insertion(+), 1 deletion(-) |
| Functions reached                        | 16                                                 | Not recorded                                  |
| Prompts to working code                  | 6                                                  | Not recorded                                  |
| Wall-clock time                          | Not recorded                                       | Not recorded                                  |

Commit 3 (the refactor) on its own: **1 file changed, 136 insertions(+), 41 deletions(-) with `-w`; 1 file changed, 178 insertions(+), 83 deletions(-) raw.**

The Run-1 LLM log records that the final multiplayer implementation was produced at Prompt 6, after the earlier temporary implementation was reverted. The final measured Lab-1 implementation changed one C++ file, with 186 insertions and 96 deletions across 16 modified functions.

---

## 7. Analysis Q1–Q2 — [5]

**Q1. Which smell did commit 3 actually fix?**

Commit 3 addressed the duplication/design problem around the number of snakes. Before the refactor, the multiplayer design could represent the snakes separately and required code to know how many snakes existed. Commit 3 centralized that information in `SNAKE_COUNT` and used the snake collection consistently. The cost of changing the number of snakes is therefore concentrated in one declaration instead of being scattered across the implementation.

**Q2. Compare commit 4 to your Lab-1 diff.**

The Lab-1 implementation required a large change: 186 insertions and 96 deletions across 16 functions. Commit 4 itself changed only one line, because the refactoring in Commit 3 had already created the structure needed for multiple snakes. The feature therefore became much cheaper to express. What did not change is that the actual feature still requires the game to support two snakes; the difference is that the design now expresses the number of snakes in one place.

---

## 8. Analysis Q3–Q4 — [5]

**Q3. Go back through your Lab-1 `LLM-LOG.md`. Did the assistant ever suggest restructuring before adding the feature?**

Yes. The Lab-1 session included analysis of the existing architecture before implementation, but the final implementation prompt explicitly said to preserve the existing architecture and make only the required multiplayer changes. The assistant identified the single-snake assumptions and affected functions, but the final feature was still implemented largely within the existing structure. A prompt explicitly requiring design-first refactoring before feature implementation would have produced the approach used in this lab earlier.

**Q4. How do you know commit 3 did not change behaviour?**

I do not have a complete behavioural proof. I verified that the refactored code compiles, but compilation alone does not prove behavioural equivalence. To actually establish that the refactor preserved behaviour, I would need a repeatable test suite or a before/after behavioural test covering movement, food, scoring, collisions, pause, restart, game-over behaviour, and other existing functionality, and then run the same tests against both versions.

---

## If you did not finish

The implementation and four required commits were completed. The assignment checker confirmed the required four-commit structure and the required audit files. The remaining submission work is to complete the report with the exact Run-1/Run-2 measurements that are not recorded in the available logs, run the checker again, and then open the required pull request.
