# The Submerged City

A point-and-type adventure game in Java. You explore an abandoned underwater city and must reach the lighthouse before your oxygen runs out.

| Start | Victory |
|---|---|
| ![Start of the game](docs/images/start.png) | ![Reaching the lighthouse](docs/images/victory.png) |

Built with Java and Swing as a first-year object-oriented programming project at ESIEE Paris. It starts from the *World of Zuul* teaching framework by Michael Kölling and David J. Barnes, adapted by D. Bureau. The story, map and game mechanics below are my own additions.

## Run it

You need a JDK, version 8 or later.

```
git clone https://github.com/thibault-lmd/adventure-game-java.git
cd adventure-game-java/src
javac -encoding UTF-8 *.java
java Main
```

With BlueJ: open the `src` folder as a project, then create a `Game` object.

## How to play

Use the buttons to move, or type commands in the text field. Item names are case-sensitive.

| Command | Effect |
|---|---|
| `go <direction>` | Move north, south, east, west, up or down |
| `look`, `back` | Describe the room, return to the previous one |
| `take`, `drop`, `items` | Manage your inventory |
| `eat Bottle`, `eat Cookie` | Refill your oxygen to 30 moves, double your carrying capacity |
| `unlock <key>` | Open a locked door |
| `charge Beamer`, `fire Beamer` | Save a room, then teleport back to it |
| `help`, `quit` | List the commands, end the game |

You start with 5 moves of oxygen, so find the bottle first. Monsters cost 2 extra moves, or 1 if you carry the fins.

To watch a full winning run, type `test gagne`.

<details>
<summary>Map (spoilers)</summary>

```mermaid
graph TD
    Start[Entrance] -->|down, one way| HQ[General Quarter<br/>Bottle, Cookie]
    HQ <--> Street[Street<br/>Beamer]
    Street <--> Chest[Chest room<br/>Fins]
    Street <--> Transporter[Transporter<br/>exits to a random room]
    HQ <--> M1[Monster]
    HQ <-->|locked: Key1| M2[Monster]
    M1 -->|one way| K1[Key room<br/>Key1]
    M2 <--> K1
    M2 <--> Street2[Second street]
    Street2 <--> M3[Monster]
    M3 <--> K2[Key room<br/>Key2]
    Street2 <-->|locked: Key2| Tower[Lighthouse<br/>Victory]
```

</details>

## How the code is organised

| Class | Role |
|---|---|
| `Main`, `Game` | Entry point, connects the engine to the window |
| `GameEngine` | Builds the world and runs each command |
| `UserInterface` | Swing window: image, text log, buttons |
| `Player` | Position, inventory, weight limit, oxygen |
| `Room`, `Door` | Map, exits, locked doors |
| `TransporterRoom` | A `Room` that overrides its exits to send you somewhere random |
| `Item`, `Beamer`, `ItemList` | Objects, with `Beamer` extending `Item` |
| `RoomRandomizer` | Random destinations, which a test can force |
| `Parser`, `Command`, `CommandWords` | Turn typed text into commands |

Two choices worth a look:

- **Going back** uses a `Stack` of visited rooms. It refuses to return through a one-way passage.
- **Scripted runs**: `test <file>` plays the commands in a text file, and `alea <room>` fixes the random destination during a script.

The full project report (in French) is in [`docs/report-fr.pdf`](docs/report-fr.pdf).

## What I learned

This project is how I came to understand several core parts of Java:

- **`HashMap`**: each room stores its exits as direction → neighbouring room, so adding a new direction needs no new code. Items and locked doors are also looked up by name.
- **`Stack`**: the rooms visited are stacked, which makes the `back` command simple.
- **Inheritance and overriding**: `Beamer` extends `Item`, and `TransporterRoom` extends `Room` and overrides how its exits work.
- **Splitting responsibilities**: the window, the game engine and the player are separate classes, each with its own job.
- **Event-driven interfaces**: Swing buttons and the text field use an `ActionListener` to send commands to the engine.

## Author

Thibault Lam-Detrait
