# 💻 Technical Documentation

This section contains the technical documentation for the **NEXUS-9: Escape Laboratory** project.

It describes the system architecture, technologies, frontend, backend, database, REST API, and repository organization.

---

## 🎯 Purpose

The purpose of this documentation is to explain how the technical components of NEXUS-9 are organized and how they communicate with each other.

It is intended for:

- Developers
- Technical team members
- Project reviewers
- Future contributors
- SENA project documentation

---

# 🏗️ System Architecture

NEXUS-9 uses a client-server architecture composed of three main layers:

```text
┌──────────────────────────────┐
│       Presentation Layer     │
│                              │
│      Flutter + Dart          │
│      Game Interface          │
└──────────────┬───────────────┘
               │
               │ REST API
               ▼
┌──────────────────────────────┐
│       Application Layer      │
│                              │
│      Node.js + Express       │
│      REST API / Services     │
└──────────────┬───────────────┘
               │
               │ SQL
               ▼
┌──────────────────────────────┐
│          Data Layer          │
│                              │
│          PostgreSQL          │
│                              │
└──────────────────────────────┘
```

### Main Responsibilities

| Layer | Technology | Responsibility |
|---|---|---|
| Presentation | Flutter / Dart | Game interface and user interaction |
| Application | Node.js / Express | API, business logic and communication |
| Data | PostgreSQL | Persistent project data |

---

# 📱 Frontend

The frontend is developed using **Flutter** and **Dart**.

Flutter is responsible for the game interface and the interaction between the player and the application.

## Main Responsibilities

The frontend handles:

- Main menu.
- Tutorial.
- Level selection.
- Game screens.
- Player interaction.
- Puzzle interfaces.
- Inventory.
- Timer.
- Hints.
- Score display.
- Victory screen.
- Defeat screen.
- Navigation between levels.

---

# 📂 Flutter Structure

The main frontend structure is organized as follows:

```text
frontend/
└── lib/
    ├── main.dart
    ├── config/
    ├── models/
    ├── screens/
    ├── levels/
    │   ├── level_01/
    │   ├── level_02/
    │   └── level_03/
    ├── systems/
    ├── services/
    └── widgets/
```

---

## 📁 Main Frontend Folders

### `config/`

Contains application configuration.

Examples:

```text
API configuration
Environment configuration
Application constants
```

---

### `models/`

Contains the data models used by the application.

Examples:

```text
Player
Level
Puzzle
Item
Score
```

---

### `screens/`

Contains the main application screens.

Examples:

```text
Main Menu
Tutorial
Level Selection
Game Screen
Victory Screen
Defeat Screen
```

---

### `levels/`

Contains the implementation of the three game levels.

```text
levels/
├── level_01/
├── level_02/
└── level_03/
```

Each level should contain its own specific gameplay components.

---

### `systems/`

Contains reusable systems that control the game.

```text
systems/
├── GameManager
├── LevelManager
├── PuzzleManager
├── InventoryManager
├── TimerManager
├── ScoreManager
└── HintManager
```

---

### `services/`

Contains services used to communicate with the backend.

Examples:

```text
ApiService
ScoreService
ProgressService
```

---

### `widgets/`

Contains reusable Flutter interface components.

Examples:

```text
Buttons
Dialogs
Cards
HUD components
Inventory components
Puzzle components
```

---

# 🖥️ Backend

The backend is developed using:

- Node.js
- Express.js

The backend provides a REST API used by the frontend.

## Main Responsibilities

The backend handles:

- API requests.
- Communication with PostgreSQL.
- User information.
- Level information.
- Puzzle information.
- Items.
- Player progress.
- Scores.

---

# 📂 Backend Structure

The backend follows a modular organization.

A suggested structure is:

```text
backend/
├── src/
│   ├── controllers/
│   ├── routes/
│   ├── models/
│   ├── services/
│   ├── middleware/
│   ├── config/
│   └── app.js
├── package.json
└── .env
```

---

## 📁 Backend Components

### Controllers

Controllers process incoming requests and generate responses.

Example:

```text
LevelController
PuzzleController
ScoreController
ProgressController
```

---

### Routes

Routes define the available API endpoints.

Example:

```text
/api/levels
/api/puzzles
/api/scores
/api/progress
```

---

### Models

Models represent the database entities used by the backend.

Examples:

```text
User
Level
Puzzle
Item
Progress
Score
```

---

### Services

Services contain reusable application logic.

Examples:

```text
ScoreService
ProgressService
LevelService
```

---

### Middleware

Middleware is used for common request-processing operations.

Examples:

```text
Authentication
Validation
Error handling
```

---

# 🗄️ Database

The project uses **PostgreSQL** as its relational database management system.

The database stores persistent information required by the application.

## Main Entities

The project includes the following main entities:

```text
Users
Levels
Puzzles
Items
Progress
Scores
```

---

# 🧩 Database Structure

A simplified representation is:

```text
┌──────────────┐
│    Users     │
└──────┬───────┘
       │
       │
       ▼
┌──────────────┐
│   Progress   │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│    Levels    │
└──────┬───────┘
       │
       ▼
┌──────────────┐
│   Puzzles    │
└──────────────┘

┌──────────────┐
│    Scores    │
└──────────────┘

┌──────────────┐
│    Items     │
└──────────────┘
```

The complete database model should be documented separately in the database diagrams.

---

# 🌐 REST API

The backend exposes REST API endpoints that allow the Flutter application to communicate with the server.

## Communication Flow

```text
Flutter Application
        │
        │ HTTP Request
        ▼
Node.js / Express
        │
        │ Database Query
        ▼
PostgreSQL
        │
        │ Data
        ▼
Node.js / Express
        │
        │ JSON Response
        ▼
Flutter Application
```

---

# 📡 API Examples

Example endpoint for retrieving levels:

```http
GET /api/levels
```

Example endpoint for retrieving a specific level:

```http
GET /api/levels/:id
```

Example endpoint for retrieving puzzles:

```http
GET /api/puzzles/:levelId
```

Example endpoint for saving a score:

```http
POST /api/scores
```

Example endpoint for player progress:

```http
GET /api/progress/:userId
```

> The final API endpoints should be updated if the implementation changes during development.

---

# 🔐 Environment Configuration

Sensitive configuration values should not be stored directly in the source code.

The backend uses environment variables.

Example:

```env
PORT=3000
DATABASE_URL=your_database_connection
JWT_SECRET=your_secret
```

The `.env` file must not be committed to the repository.

The project should include an example environment file:

```text
.env.example
```

---

# 🔄 Frontend and Backend Integration

The integration between Flutter and the backend follows this process:

```text
Player
  ↓
Flutter Interface
  ↓
Service
  ↓
REST API
  ↓
Node.js / Express
  ↓
PostgreSQL
  ↓
Node.js / Express
  ↓
JSON Response
  ↓
Flutter Interface
  ↓
Player
```

This separation allows the frontend and backend teams to work independently while maintaining a defined communication interface.

---

# 📁 Repository Structure

The complete project repository is organized as follows:

```text
NEXUS-9/
├── frontend/
├── backend/
├── database/
├── docs/
├── mockups/
├── .github/
├── README.md
├── .gitignore
├── CONTRIBUTING.md
└── LICENSE
```

---

# 📚 Documentation Structure

The documentation is organized inside the `docs/` directory:

```text
docs/
├── api/
├── architecture/
├── database/
├── diagrams/
├── evidence/
├── game-design/
├── levels/
├── manuals/
├── requirements/
└── testing/
```

---

# 🔧 Development Tools

The project uses the following development tools:

| Tool | Purpose |
|---|---|
| Visual Studio Code | Code development |
| Flutter | Frontend framework |
| Dart | Frontend programming language |
| Node.js | Backend runtime |
| Express.js | REST API framework |
| PostgreSQL | Database |
| Git | Version control |
| GitHub | Repository and collaboration |
| Jira | Project management |
| Figma | UX/UI design |
| Postman | API testing |
| Draw.io | UML diagrams |

---

# 🔄 Development Workflow

The technical development follows this general workflow:

```text
Requirement
    ↓
User Story
    ↓
Design
    ↓
Development
    ↓
Testing
    ↓
Code Review
    ↓
Integration
    ↓
Documentation
```

Each team should follow the Git workflow defined in the project documentation.

---

# 📌 Technical Principles

The project should follow these principles:

### Modularity

Components should be separated according to their responsibilities.

### Reusability

Reusable components should be created whenever possible.

### Maintainability

The code should be organized and easy to understand.

### Separation of Responsibilities

Frontend, backend, database, and documentation should maintain clear responsibilities.

### Version Control

All development should be managed using Git and GitHub.

### Documentation

Important technical decisions and implementations should be documented.

---

# 📚 Related Documentation

- [Project Overview](Project-Overview)
- [Team & Responsibilities](Team-&-Responsibilities)
- [Game Design](Game-Design)
- [Levels](Levels)
- [UX/UI & Assets](UX-UI-&-Assets)
- [UML Diagrams & Modeling](UML-Diagrams-&-Modeling)
- [Git & Development Workflow](Git-&-Development-Workflow)
- [Testing](Testing)
- [Documentation & Delivery](Documentation-&-Delivery)