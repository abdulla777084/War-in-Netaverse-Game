# War in Netaverse Game

## Four people, one working game

<a href="https://dev.java"><img src="docs/badge-java.svg" alt="Java"></a>
<a href="https://docs.oracle.com/javase/tutorial/uiswing/"><img src="docs/badge-java-swing.svg" alt="Java Swing"></a>
<a href="https://junit.org/junit4/"><img src="docs/badge-junit-4.svg" alt="JUnit 4"></a>
<a href="https://docs.github.com/actions"><img src="docs/badge-github-actions.svg" alt="GitHub Actions"></a>

[![Tests](https://github.com/abdulla777084/War-in-Netaverse-Game/actions/workflows/tests.yml/badge.svg)](https://github.com/abdulla777084/War-in-Netaverse-Game/actions/workflows/tests.yml) [![Licence](https://img.shields.io/github/license/abdulla777084/War-in-Netaverse-Game?label=licence)](LICENSE)

**One agreed set of rules kept everyone’s work together.**

<picture><source media="(max-width: 520px)" srcset="docs/overview-small.svg"><source media="(max-width: 1011px)" srcset="docs/overview-medium.svg"><img src="docs/overview.svg" width="100%" alt="Team delivery. Problem: Four people changing one product can easily break each other’s work. Solution: An agreed plan and automated JUnit tests, used to build a Java strategy game. Impact: Four separate parts came together as one working game."></picture>

## Architecture

<picture><source media="(max-width: 520px)" srcset="docs/system-small.svg"><source media="(max-width: 1011px)" srcset="docs/system-medium.svg"><img src="docs/system.svg" width="100%" alt="Architecture. Java Swing: Lets the player give orders. Java interface: One set of rules for the whole team. Java engine: Decides every battle. JUnit 4: Checks the game 68 ways."></picture>

## Built with

| Technology | What it does here |
| --- | --- |
| **Java** | Runs the game and its rules |
| **Java Swing** | Draws the game window |
| **JUnit 4** | Runs the 68 automated tests |
| **GitHub Actions** | Runs the tests after every change |

*University team project, 2023, by Klevi, Jack, Luke and Abdulla*

---

<details>
<summary><b>For the technically curious: how it works and how to set it up</b></summary>
<br>

### How it works, step by step

The first battle, followed through the game. The shared rules let each part be built separately and still fit together.

<picture><source media="(max-width: 520px)" srcset="docs/architecture-small.svg"><source media="(max-width: 1011px)" srcset="docs/architecture-medium.svg"><img src="docs/architecture.svg" width="100%" alt="One example followed through the system. 1. Player’s moves (Java, GameUI): Typed in, Hire Winger, Fight Groaners. 2. Shared rules (Java interface, WIN): Every part agrees to, Hire a force, Fight a battle, Count the coins. 3. Game engine (Java, SpaceWars): Strength, Winger 400, Groaners 150, Winger wins. 4. Result (Shown to the player): Coins, At the start 1,000, Winger hired 800, Battle won 900."></picture>

### How a battle is decided

The engine finds a hired force that’s allowed to fight, then compares its strength with the enemy’s.

<picture><source media="(max-width: 520px)" srcset="docs/turn-small.svg"><source media="(max-width: 1011px)" srcset="docs/turn-medium.svg"><img src="docs/turn.svg" width="100%" alt="The Winger is hired: A force with a strength of 400 800 left. The Groaners lose: Their strength is 150, so the Winger wins 900 left. The Kardassians win: Their strength is 700, so the Winger is destroyed 700 left. The wrong battle costs both the force and the money. "></picture>

### Before starting

- Java 17 or newer. JUnit is already included

### Set it up

1. Download the project.

   ```bash
   git clone https://github.com/abdulla777084/War-in-Netaverse-Game.git
   cd War-in-Netaverse-Game
   ```

2. Build it. On Windows, use `;` instead of `:` between the two file names.

   ```bash
   javac -d out -cp "junit-4.13.1.jar:hamcrest-core-1.3.jar" *.java
   ```

3. Play it in a window.

   ```bash
   java -cp out cwk4.GameGUI
   ```

4. Or play the text version.

   ```bash
   java -cp out cwk4.GameUI
   ```

5. Run the 68 tests.

   ```bash
   java -cp "out:junit-4.13.1.jar:hamcrest-core-1.3.jar" \
     org.junit.runner.JUnitCore Cwk4tests.SetupTest Cwk4tests.BattleTest \
     Cwk4tests.ForceActivationTest Cwk4tests.DisplayBattlesForcesTest
   ```


### Inside the code

| File | What it does |
| --- | --- |
| `WIN` | The agreed list of everything the game must do |
| `SpaceWars` | The game itself |
| `Force` | Holds what every force has in common |
| `Wing`, `StarShip`, `WarBird` | Add each type’s own battle rules |
| `Battle` | One battle, with its enemy, gains and losses |
| `GameGUI`, `GameUI` | The window and text versions |

</details>
