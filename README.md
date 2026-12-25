# Fish Fillets Puzzle Game

A puzzle game in **Java**, inspired by the classic *Fish Fillets*. The player controls a big fish and a small fish, and both must leave each level by pushing objects and avoiding falling weights, bombs, crabs and traps.

Project of the *Object-Oriented Programming* course at ISCTE-IUL. The course provided the base for the graphical interface.

## Contents

- [How to play](#how-to-play)
- [Objects](#objects)
- [Architecture](#architecture)
- [Object-oriented design](#object-oriented-design)
- [Levels and scores](#levels-and-scores)
- [Running the game](#running-the-game)
- [Known limitations](#known-limitations)
- [What this project taught](#what-this-project-taught)

## How to play

| Key | Action |
| :--- | :--- |
| Arrows | Move the current fish |
| Space | Switch between the big and the small fish |

- The big fish can push heavy objects, and several objects in a row. The small fish can only push light ones, but fits through walls with holes.
- Too much weight above a fish crushes it. The small fish cannot hold one heavy object, and the big fish cannot hold two.
- The oxygen starts at 50. A normal move uses 1, and pushing an object uses 5. When it ends, the level restarts.

## Objects

| Object | Behaviour |
| :--- | :--- |
| Stone, anchor | Heavy, fall and break trunks. A stone releases a crab the first time it is pushed sideways |
| Cup | Light, and also fits through walls with holes |
| Buoy | Light, and drifts instead of only falling |
| Bomb | Explodes when it falls on an object, and destroys what is next to it |
| Trap | Kills the big fish, but the small fish can pass |
| Crab | Moves at random. It kills the small fish and is killed by the big fish |
| Portal | Takes the fish to the other portal |

## Architecture

```mermaid
flowchart LR
    W[ImageGUI: window and keys] -->|notifies| E[GameEngine]
    E --> R[Room: current level]
    R --> O[Game objects]
    F[(Level files)] --> R
    E --> S[ScoreBoard]
    S --> T[(tabelas.txt)]
```

After each successful move, the engine moves the enemies, applies gravity and then checks whether a fish was crushed or the level is finished.

## Object-oriented design

All objects extend `GameObject`. The two fish share the class `GameCharacter`. Interfaces describe what each object can do:

| Interface | Meaning |
| :--- | :--- |
| `Gravity` | Has a weight and can fall |
| `Pushable` | Can be pushed. Extends `Gravity` |
| `FixedObject` | Never moves, and decides who can pass through it |
| `Enemy` | Moves by itself |
| `SmallObject` | Fits through walls with holes |
| `NotExplodable` | Does not make a falling bomb explode |

Two design patterns are also used: **Observer**, so that the window can notify the engine, and **Singleton**, for the window and for each fish.

The class diagram is in `src/objects/UML.drawio`.

## Levels and scores

Levels are text files with 10 lines of 10 characters in the `rooms` folder. Each letter is an object, such as `W` for a wall or `B` for the big fish.

At the end of the game, the name, moves, time and attempts are saved in `tabelas.txt`. The game then shows the 10 best results, ordered by attempts, time and moves.

## Running the game

```bash
git clone https://github.com/Romeiro151/Fish-Fellet-Game.git
cd Fish-Fellet-Game
javac -encoding UTF-8 -d bin -sourcepath src src/pt/iscte/poo/game/Main.java
java -cp bin pt.iscte.poo.game.Main
```

Run it from the project folder, so that the game finds the images and the levels.

## Known limitations

- There are two levels.
- Running out of oxygen restarts the level but does not count as a new attempt.
- Both levels are loaded at the start and share the same two fish. Depending on the order in which the files are read, the fish can start the first level in the positions of the second.
- The key can be placed in a level, but it does not do anything yet.

## What this project taught

- How to use inheritance, polymorphism and interfaces to give objects different behaviours.
- How to organise a game loop with movement, gravity and collisions.
- How to load levels from files and save results.
