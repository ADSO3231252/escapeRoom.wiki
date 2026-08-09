🛠️ Technologies — Escape Byte

«This page documents the technologies, frameworks, tools, and platforms used to develop Escape Byte and explains the role of each one within the project.»

---

🎮 Technology Stack

Escape Byte uses a technology stack designed to support:

- 🎮 Game development.
- 🌐 Multiplayer functionality.
- ⚙️ Backend services.
- 🗄️ Persistent data.
- 📱 Cross-platform deployment.
- 🎨 User interface design.
- 🔀 Version control.
- 📊 Agile project management.

---

🧩 Technology Overview

| Area | Technology | Purpose |
|---|---|---|
| 🎮 Game Engine | Unity 6 | Game development and execution |
| 💻 Programming Language | C# | Gameplay and Unity development |
| 🎨 Rendering | URP | Graphics and rendering pipeline |
| 🎮 Input | Unity Input System | Cross-platform player controls |
| 🌐 Multiplayer | Netcode for GameObjects | Networked gameplay |
| 🌐 Multiplayer Services | Unity Multiplayer Services | Multiplayer session management |
| 🔌 Transport | Unity Transport | Network communication |
| 🔗 Networking | Relay | Multiplayer connectivity |
| ⚙️ Backend Runtime | Node.js | Server-side execution |
| 🌐 Backend Framework | Express.js | REST API |
| 🗄️ Database | PostgreSQL | Persistent data storage |
| 🔄 ORM | Sequelize | Backend/database communication |
| 🎨 Design | Figma | UI/UX and visual design |
| 🔀 Version Control | Git | Source code version control |
| ☁️ Repository | GitHub | Collaboration and source hosting |
| 📊 Project Management | Jira | Tasks, sprints and backlog |
| 🔄 Methodology | Scrum | Agile development methodology |
---

🎮 Unity 6

Unity 6 is the main game engine used to develop Escape Byte.

Main responsibilities

Unity is responsible for:

- Game scenes.
- Player.
- Gameplay systems.
- Physics and collisions.
- Interaction.
- Puzzles.
- User interface.
- Audio.
- Animation.
- Multiplayer integration.
- Platform builds.

Target platforms

🌐 Web
🤖 Android
🍎 iOS

---

💻 C#

C# is the primary programming language used for Unity development.

It will be used to implement:

- Player movement.
- Game states.
- Interaction systems.
- Puzzles.
- Timer.
- Score.
- Inventory.
- UI behavior.
- Multiplayer logic.
- Scene management.
- Game events.

The C# code must remain organized and modular to facilitate collaboration between the Unity and Gameplay teams.

---

🎨 Universal Render Pipeline

Escape Byte uses Universal Render Pipeline (URP).

URP will be used for the game's rendering configuration and visual presentation.

The Unity project must maintain a consistent rendering configuration across the development environment.

---

🎮 Unity Input System

The Unity Input System will be used to handle player input.

This is especially important because Escape Byte targets multiple platforms.

```text
Web

Keyboard
Mouse

Android

Touch

iOS

Touch

Main actions

Move
Look
Interact
Pause
Sprint
```

The Input System provides a common input layer while allowing platform-specific controls.

---

🌐 Netcode for GameObjects

Netcode for GameObjects is part of the multiplayer architecture.

It will be used to manage networked gameplay objects and synchronization between players.

Expected responsibilities include:

- Networked player objects.
- Player spawning.
- Network ownership.
- Network synchronization.
- Multiplayer game state.

---

🌐 Unity Multiplayer Services

Unity Multiplayer Services will provide multiplayer infrastructure for the game.

It will support the creation and management of multiplayer sessions.

The general flow is:

```text
Create Session
      ↓
Generate Session Information
      ↓
Share Join Information
      ↓
Client Joins
      ↓
Players Connected
```

---

🔌 Unity Transport

Unity Transport provides the transport layer used by the multiplayer architecture.

It is part of the communication infrastructure between networked game instances.

The multiplayer stack is therefore structured as:

```text
Netcode for GameObjects
          ↓
Unity Transport
          ↓
Multiplayer Services
          ↓
Relay
```

---

🔗 Relay

Relay is part of the networking architecture used to facilitate multiplayer connectivity.

The intended connection flow is:

```text
Host
  ↓
Relay
  ↓
Internet
  ↓
Client
``` 

The final implementation will be developed and tested during the multiplayer development sprints.

---

⚙️ Node.js

Node.js is the runtime environment used for the backend.

It will execute the server-side application responsible for providing the REST API.

Backend responsibilities

```text
Authentication
Users
Games
Scores
Leaderboard
Business Logic
```

---

🌐 Express.js

Express.js is the backend framework used to build the REST API.

The initial API structure includes:

```text
/api/auth
/api/users
/api/games
/api/scores
/api/leaderboard
```

Express will be responsible for:

- Routing.
- Middleware.
- HTTP requests.
- API responses.
- Request validation.
- Error handling.

---

🗄️ PostgreSQL

PostgreSQL is the relational database management system used by Escape Byte.

It will store persistent project information.

Initial entities include:

```text
Users
Games
Scores
```

Additional entities may be added as the project evolves.

---

🔄 Sequelize

Sequelize is the ORM used to connect the Node.js backend with PostgreSQL.

Its responsibilities include:

- Defining models.
- Mapping JavaScript objects to database tables.
- Managing relationships.
- Executing database operations.
- Handling queries through application models.

General architecture:

```text
Node.js
   ↓
Express.js
   ↓
Sequelize
   ↓
PostgreSQL
```

---

🎨 Figma

Figma is the design tool used by the UX/UI team.

It will be used to create:

- Design System.
- Main Menu.
- Lobby.
- Tutorial.
- HUD.
- Puzzle interfaces.
- Pause screen.
- Results.
- Leaderboard.
- Mobile interfaces.

The Design System will define elements such as:

- Colors.
- Typography.
- Buttons.
- Inputs.
- Cards.
- Icons.
- States.
- Spacing.
- Reusable components.

---

🔀 Git

Git is used for source code version control.

Git allows the development teams to:

- Create branches.
- Track changes.
- Create commits.
- Merge changes.
- Resolve conflicts.
- Work collaboratively.

The project follows a branch-based workflow.

---

☁️ GitHub

GitHub hosts the project's source code and collaboration workflow.

Escape Byte is developed inside a GitHub Organization.

Main branches:

```text
main
develop
team-backend
team-game-design
team-gameplay
team-unity-1
team-unity-2
team-ux-ui
```

The project uses:

- Protected branches.
- Pull Requests.
- Code Reviews.
- Team-based development.

«🚫 The project does not use a "release" branch.»

---

📊 Jira

Jira is used for project management.

The project uses Jira to manage:

- Epics.
- Features.
- User Stories.
- Tasks.
- Sprints.
- Backlog.
- Work tracking.

The project's planning structure is:

```text
Epic
 ↓
Feature
 ↓
User Story
 ↓
Task
```

Jira Tasks are connected to GitHub Issues and Pull Requests whenever applicable.

---

🔄 Scrum

Escape Byte follows the Scrum methodology.

The project is divided into eight sprints:

|Sprint| Dates |
|Sprint 0| 06/08/2026 – 13/08/2026|
|Sprint 1| 14/08/2026 – 27/08/2026|
|Sprint 2| 28/08/2026 – 10/09/2026|
|Sprint 3| 11/09/2026 – 24/09/2026|
|Sprint 4| 25/09/2026 – 08/10/2026|
|Sprint 5| 09/10/2026 – 22/10/2026|
|Sprint 6| 23/10/2026 – 05/11/2026|
|Sprint 7| 06/11/2026 – 19/11/2026|

---

🔗 How the Technologies Work Together

The complete technology flow can be summarized as:
```text
                         🎮 ESCAPE BYTE
                              │
                              ▼
                         UNITY 6
                              │
                    ┌─────────┴─────────┐
                    │                   │
                    ▼                   ▼
               GAMEPLAY             MULTIPLAYER
                    │                   │
                    │          ┌────────┼────────┐
                    │          ▼        ▼        ▼
                    │       Netcode   Services  Relay
                    │          │
                    │       Transport
                    │
                    └──────────┬──────────┘
                               │
                               ▼
                         REST API
                               │
                               ▼
                         NODE.JS
                               │
                               ▼
                         EXPRESS.JS
                               │
                               ▼
                         SEQUELIZE
                               │
                               ▼
                         POSTGRESQL
```
---

🌐 Cross-Platform Technology

The architecture must support:

```text
🌐 Web
🤖 Android
🍎 iOS
```

The main strategy is to keep core gameplay systems independent from platform-specific input and configuration.

```text
                  CORE GAMEPLAY
                       │
                Unity Input System
                       │
          ┌────────────┼────────────┐
          ▼            ▼            ▼
         Web         Android        iOS
      Keyboard +       Touch        Touch
        Mouse
```

---

🧩 Technology by Team

|Team| Main Technologies|
|----|------------------|
|⚙️ Backend| Node.js, Express.js, Sequelize, PostgreSQL|
|🎮 Game Design| Figma, Jira|
|🕹️ Gameplay| Unity 6, C#|
|🧱 Unity 1| Unity 6, C#, URP, Input System|
|🌐 Unity 2| Unity 6, Netcode, Multiplayer Services, Transport, Relay|
|🎨 UX/UI| Figma|
|🧑‍💼 Scrum Master| Jira, GitHub, Scrum|

---

📌 Technology Principles

The project follows these principles when selecting and implementing technologies:

1. Cross-platform

Technologies must support the target platforms whenever possible.

2. Multiplayer-ready

Gameplay systems must be designed considering multiplayer integration.

3. Maintainability

The technology stack must allow the project to evolve across multiple sprints.

4. Team collaboration

Tools must support multiple teams working simultaneously.

5. Separation of responsibilities

Each technology must be used according to its intended responsibility within the architecture.

6. Scalability

The architecture must allow future features, levels, players, and systems to be added without requiring a complete redesign.

---

📚 Related Documentation

- 🏠 "Home" (Home)
- 🎮 "Project Vision" (Project-Vision)
- 📋 "Requirements and Rules" (Requirements-and-Rules)
- 🏗️ "System Architecture" (System-Architecture)
- 🌳 Git and GitHub
- 📊 Jira and Scrum
- 🎮 Game Design
- 🕹️ Gameplay
- 🌐 Multiplayer
- 🧱 Unity
- ⚙️ Backend
- 🗄️ Database
- 🎨 UX/UI

---

«🐶💻 Escape Byte Technology Stack

Unity 6 + C# + Multiplayer + Node.js + Express + PostgreSQL + Sequelize + GitHub + Jira

All technologies work together as part of a single architecture designed for a multiplayer, cross-platform Escape Room experience.»