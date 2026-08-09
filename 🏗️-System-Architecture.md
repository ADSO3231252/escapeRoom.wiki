🏗️ System Architecture

«This page describes the technical architecture of Escape Byte, including the relationship between the Unity client, multiplayer services, backend, and PostgreSQL database.»

---

🎯 Architecture Overview

Escape Byte follows a multiplayer, cross-platform and client-server architecture.

The main components are:

┌─────────────────────────────────────────────────────────────┐
│                       ESCAPE BYTE                           │
│                                                             │
│                    🎮 UNITY CLIENT                          │
│                                                             │
│              Unity 6 + C# + URP + Input System              │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │
                    🌐 MULTIPLAYER LAYER
                               │
              ┌────────────────┼────────────────┐
              │                │                │
              ▼                ▼                ▼
        Netcode for       Multiplayer       Unity
        GameObjects        Services        Transport
              │                │                │
              └────────────────┼────────────────┘
                               │
                             Relay
                               │
                               ▼
                    👥 Multiplayer Session
                               │
                               │
                    HTTP / REST API
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                         BACKEND                             │
│                                                             │
│                 Node.js + Express.js                        │
│                                                             │
│  Authentication │ Users │ Games │ Scores │ Leaderboard      │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               │ Sequelize
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                       DATABASE                              │
│                                                             │
│                       PostgreSQL                            │
│                                                             │
│  Users │ Games │ Scores │ Future project entities          │
└─────────────────────────────────────────────────────────────┘

---

🧩 Main Components

The system is divided into four main technical layers:

Layer| Technology| Main Responsibility
🎮 Game Client| Unity 6 / C#| Gameplay and user experience
🌐 Multiplayer| Netcode / Services / Relay| Real-time multiplayer
⚙️ Backend| Node.js / Express| Business logic and REST API
🗄️ Database| PostgreSQL / Sequelize| Persistent data

---

🎮 1. Unity Client

Unity is the main application where the player interacts with the game.

Technologies

Unity 6
C#
URP
Unity Input System

Main responsibilities

The Unity client is responsible for:

- Player movement.
- Camera.
- Interaction.
- Puzzles.
- Levels.
- Timer interface.
- Score interface.
- Inventory.
- Menus.
- HUD.
- Tutorial.
- Results.
- Local game state.
- User input.

---

🧱 Unity Project Structure

The Unity project will follow the following base structure:

Assets/
├── Art/
├── Audio/
├── Materials/
├── Prefabs/
├── Scenes/
├── Scripts/
├── UI/
└── Settings/

Main folders

Folder| Purpose
"Art/"| 3D models, textures and visual assets
"Audio/"| Music and sound effects
"Materials/"| Materials used by the game
"Prefabs/"| Reusable Unity objects
"Scenes/"| Game scenes
"Scripts/"| C# scripts
"UI/"| User interface
"Settings/"| Project configuration

---

🌐 2. Multiplayer Layer

The multiplayer architecture uses the following Unity technologies:

Netcode for GameObjects
Unity Multiplayer Services
Unity Transport
Relay

These technologies provide the foundation for cooperative multiplayer.

---

👥 Multiplayer Flow

The basic multiplayer flow is:

Player
   ↓
Main Menu
   ↓
Lobby
   ↓
Create / Join Session
   ↓
Relay
   ↓
Multiplayer Session
   ↓
Players Connected
   ↓
Game Start
   ↓
Level

---

🏠 Host and Client

Escape Byte will use a host/client session model.

Host

The host is responsible for creating the multiplayer session.

Host
 ↓
Create Session
 ↓
Generate Join Code
 ↓
Share Code
 ↓
Start Game

Client

The client uses the provided code to join an existing session.

Client
 ↓
Enter Join Code
 ↓
Find Session
 ↓
Connect
 ↓
Join Game

---

🔐 Relay

Relay will be used as part of the multiplayer infrastructure.

The intended flow is:

Host
  ↓
Relay
  ↓
Internet
  ↓
Client

The exact implementation will be developed during the multiplayer sprints.

---

👥 Player Limit

The multiplayer system must enforce the project's maximum player limit.

1 player   → ✅ Allowed
2 players  → ✅ Allowed
3 players  → ✅ Allowed
4 players  → ✅ Allowed
5 players  → ❌ Rejected

The maximum capacity is:

«4 players per session.»

---

⚙️ 3. Backend

The backend provides the server-side API used by the project.

Technologies

Node.js
Express.js

The backend will provide REST endpoints for functionalities that require persistent or centralized data.

---

🔌 Backend Responsibilities

The backend is expected to manage:

- Authentication.
- Users.
- Games.
- Scores.
- Leaderboard.
- Persistent data.
- API validation.
- Business logic.
- Communication with PostgreSQL.

---

📁 Backend Structure

The initial backend structure is:

src/
├── app.js
├── routes/
│   ├── auth.routes.js
│   ├── users.routes.js
│   ├── games.routes.js
│   ├── scores.routes.js
│   └── leaderboard.routes.js
├── controllers/
├── models/
├── middleware/
└── config/

The routes defined for the project are:

/api/auth
/api/users
/api/games
/api/scores
/api/leaderboard

---

🗄️ 4. Database

The project uses:

PostgreSQL

as its relational database management system.

Sequelize will be used as the ORM between the Node.js backend and PostgreSQL.

---

🔗 Database Communication

The communication flow is:

Unity
  │
  │ HTTP / REST
  ▼
Express.js
  │
  │ Sequelize
  ▼
PostgreSQL

The database is responsible for persistent information that must remain available beyond a single game session.

---

📊 Initial Data Model

The initial architecture includes entities related to:

User
Game
Score

User

Stores player account information.

Game

Stores information about game sessions.

Score

Stores player scores and game results.

These entities will evolve as the project requirements are implemented.

---

🔄 Unity ↔ Backend Communication

Unity and the backend will communicate through REST APIs when persistent or centralized information is required.

General flow:

🎮 Unity
   │
   │ HTTP Request
   ▼
⚙️ Express API
   │
   │ Business Logic
   ▼
🗄️ PostgreSQL
   │
   │ Response
   ▼
⚙️ Express API
   │
   │ JSON Response
   ▼
🎮 Unity

---

🔐 Authentication Architecture

Authentication will be handled by the backend.

General flow:

Player
   ↓
Login
   ↓
Unity
   ↓
POST /api/auth/login
   ↓
Express
   ↓
Validate credentials
   ↓
Generate authentication token
   ↓
Return response
   ↓
Unity

Protected API endpoints will require valid authentication.

---

🔀 Separation of Responsibilities

One of the main architectural principles is to avoid putting all functionality inside a single system.

Unity

Responsible for:

Gameplay
Presentation
Input
Scenes
Player interaction
Local game experience

Multiplayer

Responsible for:

Players
Network synchronization
Sessions
Connections
Multiplayer state

Backend

Responsible for:

Authentication
API
Business logic
Persistent operations
Scores
Leaderboard

PostgreSQL

Responsible for:

Persistent data
Users
Games
Scores
Relationships

---

🌐 Cross-Platform Architecture

Escape Byte must support:

🌐 Web
🤖 Android
🍎 iOS

The architecture therefore separates platform-dependent input from the core gameplay systems.

Input

                 Input System
                      │
        ┌─────────────┼─────────────┐
        ▼             ▼             ▼
       Web          Android         iOS
        │             │             │
 Keyboard + Mouse   Touch          Touch

The Unity Input System will be used to manage these platform differences.

---

🔄 Game Session Architecture

A simplified game session can be represented as:

                  CREATE SESSION
                        │
                        ▼
                      LOBBY
                        │
                        ▼
                PLAYERS CONNECT
                        │
                        ▼
                  GAME START
                        │
                        ▼
                     LEVEL
                        │
              ┌─────────┴─────────┐
              │                   │
              ▼                   ▼
          PUZZLES              TIMER
              │                   │
              └─────────┬─────────┘
                        ▼
                    GAME END
                        │
                        ▼
                    RESULTS
                        │
                        ▼
                   LEADERBOARD

---

🧩 Architecture Principles

The development of Escape Byte should follow these principles:

1. Separation of responsibilities

Each system should have a clearly defined purpose.

2. Reusability

Gameplay systems should be designed to be reused across multiple levels.

3. Scalability

The architecture must allow new levels, puzzles and features to be added in future sprints.

4. Multiplayer compatibility

Gameplay systems should be designed with multiplayer integration in mind.

5. Cross-platform compatibility

Features must consider Web, Android and iOS from the beginning.

6. Maintainability

Code and project structures should remain organized and understandable for the entire team.

---

🚧 Current Architecture Status

The architecture will evolve throughout the project.

Sprint 0

Initial foundations:

- GitHub.
- Backend structure.
- PostgreSQL connection.
- Unity project.
- Multiplayer foundation.
- Scenes.
- Input System.
- UX/UI Design System.

Sprint 1

Expected progression:

- Authentication.
- Game and score models.
- Initial API.
- Main Menu.
- Tutorial.
- Level 1.
- Interaction system.
- Initial puzzles.
- Multiplayer lobby.
- Player synchronization.

---

📚 Related Documentation

- 🏠 "Home" (Home)
- 🎮 "Project Vision" (Project-Vision)
- 📋 "Requirements and Rules" (Requirements-and-Rules)
- 🛠️ Technologies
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

«🐶💻 Architecture Principle

Escape Byte is a Multiplayer + Cross-Platform + Unity + Backend + PostgreSQL project.

Every technical decision should consider how it will evolve across future sprints and how it will integrate with the rest of the system.»