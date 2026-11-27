# Extended ConnectX

A customizable, terminal-based multiplayer game inspired by Connect Four. Extended ConnectX expands the classic game with configurable board dimensions, player counts, winning conditions, and two interchangeable board storage implementations.

Developed as a team software engineering project for **CPSC 2150 — Fall 2024** at Clemson University by **Pixels and Pointers**.

## Features

- Local, turn-based multiplayer for 2–10 players.
- Custom player tokens with duplicate-token checking.
- Configurable boards from 3 × 3 to 100 × 100.
- Configurable winning sequence length from 3 to 25 tokens.
- Horizontal, vertical, and diagonal win detection.
- Tie detection and validation of full or out-of-range columns.
- Two selectable board implementations: fast and memory-efficient.
- Replay functionality without restarting the application.
- Automated unit tests, UML diagrams, and Javadoc documentation.

## Technology Stack

| Technology | Purpose |
| --- | --- |
| Java 17 | Core application development |
| JUnit 4.13.1 | Automated unit testing |
| Hamcrest 1.3 | Test dependency |
| UML / diagrams.net | Class design and architecture |
| Javadoc | API documentation and software contracts |
| Git / GitHub | Version control and collaboration |

## Architecture

The application separates terminal interaction from game board logic. Both board implementations share a common interface, allowing the game to select a storage strategy at runtime without changing the gameplay flow.

```mermaid
classDiagram
    IGameBoard <|.. AbsGameBoard
    AbsGameBoard <|-- GameBoard
    AbsGameBoard <|-- GameBoardMem
    GameScreen ..> IGameBoard
    GameScreen ..> GameBoard
    GameScreen ..> GameBoardMem
    GameBoardMem ..> BoardPosition
    GameBoard ..> BoardPosition
```

| Class | Responsibility |
| --- | --- |
| `IGameBoard` | Defines the board contract and shared gameplay logic, including win and tie detection. |
| `AbsGameBoard` | Provides shared board rendering behavior. |
| `GameBoard` | Stores the board in a two-dimensional character array. |
| `GameBoardMem` | Stores placed tokens in a map of characters to lists of board positions. |
| `BoardPosition` | Represents a row and column on the board. |
| `GameScreen` | Handles configuration, terminal input, player turns, and replay. |

### Board Storage Strategies

| | Fast mode (`F`) | Memory-efficient mode (`M`) |
| --- | --- | --- |
| Data structure | `char[][]` | `HashMap<Character, List<BoardPosition>>` |
| Storage | Allocates the entire board | Records occupied positions |
| Design goal | Direct cell access | Avoid storing empty cells explicitly |
| Trade-off | Allocates space for empty cells | Position searches and collection overhead |

These are design objectives rather than benchmark results. Actual memory consumption and execution speed depend on board size and occupancy.

## Repository Structure

```text
project-1-connect4-pixels-and-pointers/
├── cpsc2150/extendedConnectX/
│   ├── models/
│   │   ├── IGameBoard.java
│   │   ├── AbsGameBoard.java
│   │   ├── BoardPosition.java
│   │   ├── GameBoard.java
│   │   └── GameBoardMem.java
│   ├── views/
│   │   └── GameScreen.java
│   └── tests/
│       ├── TestGameBoard.java
│       ├── TestGameBoardMem.java
│       └── Testplan.pdf
├── docs/                  # Generated Javadoc
├── lib/                   # Bundled JUnit and Hamcrest JARs
├── Requirements.pdf
├── UMLs.drawio
└── UMLs.jpg
```

## Getting Started

### Prerequisites

- Java Development Kit (JDK) 17 or newer.
- A terminal or Java IDE.

JUnit and Hamcrest are included in the repository; no additional dependency installation is required.

Download or clone the repository, open a terminal in its root, and enter the project directory:

```sh
cd project-1-connect4-pixels-and-pointers
```

### Compile and Run

```sh
javac -d out cpsc2150/extendedConnectX/models/*.java cpsc2150/extendedConnectX/views/*.java
java -cp out cpsc2150.extendedConnectX.views.GameScreen
```

### How to Play

1. Choose the number of players (2–10).
2. Assign each player a unique single-character token, such as `X` or `O`.
3. Enter the desired number of rows and columns (3–100 each).
4. Choose a winning sequence length (3–25). For a standard game, use 6 rows, 7 columns, and 4 tokens to win. Choose a winning length no greater than the smaller board dimension to satisfy the documented board contract.
5. Select `F` for fast mode or `M` for memory-efficient mode.
6. Players take turns entering a zero-based column number to drop their token into the lowest available position.
7. The game ends when a player connects the required number of tokens or the board fills without a winner.
8. Enter `Y` to play again or `N` to exit.

## Unit Testing

The project includes 76 JUnit tests, split evenly between the array-based and map-based implementations. The tests exercise board operations and gameplay logic.

Compile the source and tests from the project directory:

```sh
javac -cp "lib/*" -d out cpsc2150/extendedConnectX/models/*.java cpsc2150/extendedConnectX/views/*.java cpsc2150/extendedConnectX/tests/*.java
```

Run on Windows:

```sh
java -cp "out;lib/*" org.junit.runner.JUnitCore cpsc2150.extendedConnectX.tests.TestGameBoard cpsc2150.extendedConnectX.tests.TestGameBoardMem
```

Run on macOS or Linux:

```sh
java -cp "out:lib/*" org.junit.runner.JUnitCore cpsc2150.extendedConnectX.tests.TestGameBoard cpsc2150.extendedConnectX.tests.TestGameBoardMem
```

**Verified result:** All 76 tests passed when the uploaded source was compiled with OpenJDK 21 targeting Java 17 (`javac --release 17`) and executed with the bundled JUnit 4.13.1 library.

## Documentation

- [UML class diagram](project-1-connect4-pixels-and-pointers/UMLs.jpg)
- [Editable UML diagram](project-1-connect4-pixels-and-pointers/UMLs.drawio)
- [Project requirements](project-1-connect4-pixels-and-pointers/Requirements.pdf)
- [Javadoc index](project-1-connect4-pixels-and-pointers/docs/index.html) — open locally in a browser for rendered documentation.
- [Test plan](project-1-connect4-pixels-and-pointers/cpsc2150/extendedConnectX/tests/Testplan.pdf)

## Individual Contributions — Cody Martin

Source comments identify contributions to six Java classes, including:

- Refactoring token placement and position lookup in `GameBoardMem`.
- Improving board rendering alignment in `AbsGameBoard`.
- Refining object comparison, string representation, and naming in `BoardPosition`.
- Updating method parameters and constructor contracts in `GameBoard`.
- Simplifying logic and refining method contracts in `IGameBoard`.
- Extracting reusable replay-prompt logic in `GameScreen` to reduce duplication.

## Known Limitations and Future Improvements

- The winning-length prompt displays 3–100, but the implementation accepts 3–25.
- The terminal interface does not gracefully handle all nonnumeric or empty inputs.
- The setup does not enforce the documented relationship between winning length and board dimensions.
- The application currently supports local terminal gameplay only.
- Future improvements could include stronger input validation, a graphical interface, and performance benchmarks comparing board implementations.

## Contributors

**Pixels and Pointers**

- Pierson Rinchere — `piers0n`
- Angel Feliz — `Afelizg`
- Lena Blankenbaker — `lblankenbaker`
- Ryan Harvey — `rjharve`
- Cody Martin — contributor identified in source comments

This repository represents collaborative academic work. No project-wide open-source license was identified in the supplied repository.
