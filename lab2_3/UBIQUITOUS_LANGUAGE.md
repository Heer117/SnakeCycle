# Ubiquitous Language

## Core game entities

| Term | Definition | Aliases to avoid | In code |
| --- | --- | --- | --- |
| **Snake** | A player-controlled moving body made of ordered positions. | snake object, player snake | `Snake` — `snakeCycle.cpp:274` |
| **Food** | An item placed on the board that can be consumed by a snake to increase its score and length. | item, reward | `Food` — `snakeCycle.cpp:242` |
| **Board** | The rectangular play area in which snakes move and food is placed. | game area, screen | `GameBoard` — `snakeCycle.cpp:349` |
| **Position** | An `(x, y)` coordinate representing a location in the game board. | coordinate pair, point | `Position` — `snakeCycle.cpp:232` |
| **Direction** | The movement direction currently assigned to a snake. | movement, heading | `Direction` — `snakeCycle.cpp:239` |
| **Player** | One participant controlling one snake and having an individual score and length. | user, snake | Player 1/2 are represented by `snake1` and `snake2` — `snakeCycle.cpp:573-574` |

## Scoring and progression

| Term | Definition | Aliases to avoid | In code |
| --- | --- | --- | --- |
| **Score** | The number of points earned by a player by consuming food. | points total, value | Player scores are increased using food value — `snakeCycle.cpp:822-832` |
| **High Score** | The highest score reached by either player during the game. | best score | `highScore` is updated from the maximum player score — `snakeCycle.cpp:595-597` |
| **Level** | A game progression state derived from the maximum player score and used to determine game speed. | stage, difficulty | `currentLevel` and level calculation — `snakeCycle.cpp:599-604` |
| **Food Value** | The number of points awarded when a particular food item is consumed. | food points | `Food::value` and `getValue()` — `snakeCycle.cpp:247-270` |

## Game events and states

| Term | Definition | Aliases to avoid | In code |
| --- | --- | --- | --- |
| **Collision** | A condition in which a snake reaches an invalid position or another snake/body segment. | crash, hit | Wall, self, and cross-snake collision checks — `snakeCycle.cpp:789-817` |
| **Game Over** | The game state reached when one or both players lose through collision. | game ended, loss | `gameOver` and game-over handling — `snakeCycle.cpp:577`, `snakeCycle.cpp:809-817` |
| **Pause** | A game state in which normal movement updates stop temporarily. | stop, freeze | `paused` prevents updates — `snakeCycle.cpp:809` |
| **Restart** | Resetting both snakes, scores, game state, level, and food so a new game can begin. | reset game, new game | `restart()` — `snakeCycle.cpp:878-891` |

## Relationships

- A **Game** contains two **Snakes**, represented as Player 1 and Player 2 — `snakeCycle.cpp:573-574`.
- A **Snake** consists of an ordered collection of **Positions** — `snakeCycle.cpp:276`, `snakeCycle.cpp:323`.
- A **Food** occupies one **Position** on the **Board** — `snakeCycle.cpp:244`, `snakeCycle.cpp:267`.
- A **Player** has an individual **Score** and snake length — `snakeCycle.cpp:497-520`.
- A **Food** has a **Food Value**; consuming it increases the corresponding player's **Score** and grows that player's **Snake** — `snakeCycle.cpp:821-832`.
- A **Collision** can cause **Game Over** for Player 1, Player 2, or both — `snakeCycle.cpp:789-817`.

## Example dialogue

> **Dev:** "What happens when a **Player** moves their **Snake** into a wall?"
>
> **Domain expert:** "That is a **Collision**, so that player loses."
>
> **Dev:** "And when the Snake reaches **Food**?"
>
> **Domain expert:** "The player receives the Food's **Food Value**, and the Snake grows."
>
> **Dev:** "Can both players lose from the same collision?"
>
> **Domain expert:** "Yes. If both Snake heads occupy the same Position, both players lose and the game reaches **Game Over**."

## Flagged ambiguities

- **Snake vs Player:** The code uses `snake1` and `snake2` to represent the two participants' snakes, while the UI calls them "Player 1" and "Player 2" (`snakeCycle.cpp:672-674`). These are related but distinct concepts: a **Player** controls a **Snake**.
- **Board vs screen:** `GameBoard` represents the rectangular play area, while `Console` handles terminal rendering and input. Therefore, **Board** should be used for the game area and **Console** for the terminal interface (`snakeCycle.cpp:349`, `snakeCycle.cpp:33`).
- **Score vs Food Value:** Both are numeric values but have different meanings. **Score** belongs to a player, while **Food Value** is the number of points awarded by a food item (`snakeCycle.cpp:247`, `snakeCycle.cpp:573-575`).
- **Pause vs Game Over:** Both prevent normal movement, but **Pause** is temporary and controlled by the player, while **Game Over** results from a losing collision (`snakeCycle.cpp:809`, `snakeCycle.cpp:811-817`).

## Code drift

| Canonical term | Called in code | Location | Note |
| --- | --- | --- | --- |
| **Board** | `GameBoard` | `snakeCycle.cpp:349` | The domain concept is the game Board; the implementation name also emphasizes that it renders the board. |
| **Player** | `snake1` / `snake2` | `snakeCycle.cpp:573-574` | The code models each player's snake directly rather than having a separate Player domain object. The UI explicitly uses Player 1 and Player 2. |
| **Food Value** | `value` | `snakeCycle.cpp:247` | The domain meaning is specifically the number of points awarded by Food; the implementation uses the generic field name `value`. |
| **High Score** | `highScore` | `snakeCycle.cpp:579` | The implementation matches the canonical term closely. |

## Summary

The core domain vocabulary is centered on **Player**, **Snake**, **Food**, **Board**, **Position**, **Score**, **Collision**, and game states such as **Pause** and **Game Over**. The main terminology issue is that the implementation represents players through their snakes (`snake1` and `snake2`) instead of a distinct Player concept. The glossary keeps the domain term **Player** separate from **Snake** because the UI explicitly distinguishes the two concepts.
