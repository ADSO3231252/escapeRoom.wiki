# 📐 UML Diagrams & Modeling

This section contains the UML diagrams and software modeling documentation for **NEXUS-9: Escape Laboratory**.

The diagrams help visualize the structure, behavior, architecture, and interaction between the different components of the system.

---

## 🎯 Purpose

The UML diagrams are used to:

- Represent the structure of the game and software system.
- Describe the interaction between users and the application.
- Visualize the main classes and their relationships.
- Represent the flow of gameplay and system processes.
- Describe communication between frontend, backend, and database.
- Support the development and documentation of the project.
- Facilitate communication between development teams.

---

# 📊 UML Diagram Overview

The project includes the following UML diagrams:

| Diagram | Purpose |
|---|---|
| Use Case Diagram | Represents the interaction between the player and the system. |
| Class Diagram | Represents the main classes and their relationships. |
| Activity Diagram | Represents the flow of gameplay and processes. |
| Sequence Diagrams | Represents communication between system components. |
| Component Diagram | Represents the main software components. |
| Deployment Diagram | Represents how the system is deployed. |

---

# 👤 Use Case Diagram

The Use Case Diagram represents the main interaction between the **Player** and NEXUS-9.

## Main Actor

**Player**

The player interacts with the game to complete the laboratory challenges and escape.

## Main Use Cases

The player can:

- Start the game.
- View the tutorial.
- Select a level.
- Explore the laboratory.
- Interact with objects.
- Solve puzzles.
- Use inventory items.
- Request hints.
- Open doors.
- Complete levels.
- Progress to the next level.
- View the final score.
- Complete the escape.

### General Flow

```text
                ┌─────────────────────┐
                │       PLAYER        │
                └──────────┬──────────┘
                           │
          ┌────────────────┼────────────────┐
          │                │                │
          ▼                ▼                ▼
     Start Game       View Tutorial    Select Level
          │                │                │
          └────────────────┼────────────────┘
                           ▼
                    Explore Level
                           │
                           ▼
                   Interact with Objects
                           │
                           ▼
                     Solve Puzzle
                           │
                    ┌──────┴──────┐
                    │             │
                 Correct       Incorrect
                    │             │
                    ▼             ▼
                  Reward        Penalty
                    │
                    ▼
                Open Door
                    │
                    ▼
               Next Level
                    │
                    ▼
               Final Escape
```

---

# 🧱 Class Diagram

The Class Diagram represents the main entities and systems that make up the game.

## Main Classes

### Player

Represents the player character.

Main attributes may include:

```text
Player
-------------------------
- id
- name
- currentLevel
- score
- inventory
-------------------------
+ move()
+ interact()
+ solvePuzzle()
+ useItem()
```

### Level

Represents each game level.

```text
Level
-------------------------
- id
- name
- difficulty
- objective
- completed
-------------------------
+ start()
+ complete()
+ reset()
```

### Puzzle

Represents an educational challenge.

```text
Puzzle
-------------------------
- id
- question
- answer
- difficulty
- attempts
-------------------------
+ showPuzzle()
+ validateAnswer()
+ reset()
```

### Item

Represents an object that can be collected and used.

```text
Item
-------------------------
- id
- name
- description
- type
-------------------------
+ use()
```

### Score

Represents the player's score.

```text
Score
-------------------------
- levelScore
- totalScore
- penalties
- bonuses
-------------------------
+ addPoints()
+ subtractPoints()
+ calculateTotal()
```

---

# ⚙️ Game Systems

The game also contains several systems responsible for controlling gameplay.

| System | Responsibility |
|---|---|
| GameManager | Controls the general game state. |
| LevelManager | Controls level loading and progression. |
| PuzzleManager | Controls puzzles and answer validation. |
| InventoryManager | Controls collected items. |
| TimerManager | Controls the game timer. |
| ScoreManager | Calculates and updates the score. |
| HintManager | Controls the hint system. |

### General Relationship

```text
                 GameManager
                      │
        ┌─────────────┼─────────────┐
        │             │             │
        ▼             ▼             ▼
 LevelManager   PuzzleManager   ScoreManager
        │             │             │
        ▼             ▼             ▼
      Level         Puzzle         Score
                      │
                      ▼
                 HintManager

        InventoryManager
              │
              ▼
             Item

        TimerManager
```

---

# 🔄 Activity Diagram

The Activity Diagram represents the general gameplay process.

```text
        ┌───────────────┐
        │  Start Level  │
        └───────┬───────┘
                │
                ▼
       ┌──────────────────┐
       │  Explore Area    │
       └────────┬─────────┘
                │
                ▼
       ┌──────────────────┐
       │ Find Object      │
       └────────┬─────────┘
                │
                ▼
       ┌──────────────────┐
       │ Interact         │
       └────────┬─────────┘
                │
                ▼
       ┌──────────────────┐
       │ Solve Puzzle     │
       └────────┬─────────┘
                │
                ▼
       ┌──────────────────┐
       │ Correct Answer?  │
       └────────┬─────────┘
                │
          ┌─────┴─────┐
          │           │
         YES          NO
          │           │
          ▼           ▼
      ┌───────┐   ┌─────────┐
      │Reward │   │ Penalty │
      └───┬───┘   └────┬────┘
          │            │
          └─────┬──────┘
                │
                ▼
        ┌───────────────┐
        │ Unlock Door   │
        └───────┬───────┘
                │
                ▼
        ┌───────────────┐
        │ Next Level?   │
        └───────┬───────┘
                │
          ┌─────┴─────┐
          │           │
         YES          NO
          │           │
          ▼           ▼
    Next Level    Final Escape
```

---

# 🔗 Sequence Diagram

The Sequence Diagram represents communication between the player, Flutter application, backend, and database.

## General System Interaction

```text
Player
  │
  │ Start Game
  ▼
Flutter Frontend
  │
  │ Request Data
  ▼
REST API
  │
  ▼
Node.js / Express
  │
  │ Query
  ▼
PostgreSQL
  │
  │ Response
  ▼
Node.js / Express
  │
  │ API Response
  ▼
Flutter Frontend
  │
  │ Display Data
  ▼
Player
```

The frontend handles the game interface and gameplay, while the backend provides REST API services and communicates with PostgreSQL.

---

# 🧩 Component Diagram

The Component Diagram represents the main software components of NEXUS-9.

```text
┌─────────────────────────────┐
│      Flutter Frontend       │
│                             │
│  ┌────────┐  ┌──────────┐  │
│  │ Screens│  │ Game     │  │
│  │        │  │ Systems  │  │
│  └────────┘  └──────────┘  │
└──────────────┬──────────────┘
               │
               │ REST API
               ▼
┌─────────────────────────────┐
│      Node.js / Express      │
│                             │
│  ┌────────┐  ┌──────────┐  │
│  │ Routes │  │ Services │  │
│  └────────┘  └──────────┘  │
└──────────────┬──────────────┘
               │
               │ SQL
               ▼
┌─────────────────────────────┐
│         PostgreSQL          │
│                             │
│ Users │ Levels │ Puzzles    │
│ Items │ Progress │ Scores   │
└─────────────────────────────┘
```

---

# 🖥️ Deployment Diagram

The Deployment Diagram represents where the different parts of the system operate.

```text
┌──────────────────────────┐
│      Player Device       │
│                          │
│  ┌────────────────────┐  │
│  │   Flutter App      │  │
│  │                    │  │
│  │  NEXUS-9 Game      │  │
│  └─────────┬──────────┘  │
└────────────┼─────────────┘
             │
             │ Internet / HTTP
             ▼
┌──────────────────────────┐
│       Backend Server     │
│                          │
│   Node.js + Express      │
│                          │
└────────────┬─────────────┘
             │
             │ PostgreSQL
             ▼
┌──────────────────────────┐
│      Database Server     │
│                          │
│       PostgreSQL         │
│                          │
└──────────────────────────┘
```

---

# 📁 Diagram Organization

The UML diagrams should be stored in the following repository structure:

```text
docs/
└── diagrams/
    ├── activity/
    ├── class/
    ├── component/
    ├── deployment/
    ├── sequence/
    └── use-case/
```

Each folder should contain the corresponding diagram and, when necessary, its editable source file.

### Recommended file formats

```text
.png
.svg
.drawio
.pdf
```

For editable diagrams, the original **Draw.io** file should be preserved whenever possible.

---

# 🛠️ Recommended Tools

The following tools can be used to create the diagrams:

- Draw.io
- Figma
- Lucidchart
- PlantUML

The team should maintain a consistent visual style across all diagrams.

---

# 📌 Diagram Development Process

The recommended workflow is:

```text
Define Requirements
        ↓
Identify Actors
        ↓
Identify Classes
        ↓
Identify Processes
        ↓
Design UML Diagrams
        ↓
Review Diagrams
        ↓
Validate with Implementation
        ↓
Store in Repository
```

The diagrams should be reviewed before the final project integration to ensure that they represent the implemented system.

---

# 📚 Related Documentation

- [Project Overview](Project-Overview)
- [Team & Responsibilities](Team-&-Responsibilities)
- [User Stories](User-Stories)
- [Game Design](Game-Design)
- [Levels](Levels)
- [UX/UI & Assets](UX-UI-&-Assets)
- [Technical Documentation](Technical-Documentation)
- [Git & Development Workflow](Git-&-Development-Workflow)