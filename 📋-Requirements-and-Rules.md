📋 Requirements and Rules

«This page documents the general rules, restrictions, and requirements that must be followed during the development of Escape Byte.»

---

🎯 Objective

Define the rules and conditions that Escape Byte must follow to ensure a consistent experience aligned with the project's vision.

These rules serve as a reference for the following teams:

- 🎮 Game Design
- 🕹️ Gameplay
- 🧱 Unity
- 🌐 Multiplayer
- ⚙️ Backend
- 🎨 UX/UI

---

👥 Player Rules

Escape Byte must support both single-player and cooperative games.

Number of Players| Status
1| ✅ Allowed
2| ✅ Allowed
3| ✅ Allowed
4| ✅ Allowed
5| ❌ Rejected

Main Rule

«🔴 The absolute maximum is 4 players per game session.»

If a session already has four players, a fifth player must not be allowed to join.

Expected message:

The game is full.
Maximum 4 players.

---

🎮 General Game Rules

Rule| Definition
Genre| Escape Room
Perspective| First Person
Game Mode| Cooperative
Players| 1–4
Story| Linear
Levels| 6
Price| Free
Age Rating| 14+
Time System| Yes
Scoring System| Yes
Global Leaderboard| Yes
Inventory| Yes
Tutorial| Yes
Checkpoints| No

---

⏱️ Time Rule

The game must include a time system to control the duration of each game session.

The timer must:

- Start when the game begins.
- Display minutes and seconds.
- Perform a countdown.
- Support pausing.
- Support resuming.
- Detect when it reaches "00:00".
- Trigger the corresponding event when the time expires.

Time Expired

When the timer reaches:

00:00

the game must enter the corresponding defeat condition.

---

⏸️ Pause Rule

The game must include a pause button.

The pause system must allow the player to temporarily stop the experience and resume it afterward.

The final implementation must consider both single-player and cooperative multiplayer modes.

---

🏆 Scoring System

Escape Byte will include a scoring system to evaluate the player's performance during the game.

The score may consider factors such as:

- ⏱️ Time used.
- 🧩 Puzzles completed.
- ❌ Mistakes.
- 💡 Hints used.
- 🏁 Game result.

---

🌎 Global Leaderboard

Escape Byte will include a global leaderboard.

Entry Requirement

«⭐ 800 points or more → eligible for the global leaderboard.»

Players who obtain fewer than 800 points must not appear in the global leaderboard.

The leaderboard must contain at least:

Data
Position
Player
Score
Time

---

🚫 Checkpoints

Escape Byte will not have checkpoints.

There will be no intermediate save points from which the player can continue after losing a game.

---

🔄 Defeat Rule

When the player loses:

❌ DEFEAT
    ↓
🔄 RESTART
    ↓
🏁 GAME START

The player must restart the experience from the beginning.

Important

«Losing a game means starting the experience again from the beginning.»

---

💾 Auto-Save

The project includes an auto-save system.

Rule

«Auto-save may only occur when the player is stopped.»

Auto-save must not be used as a replacement for checkpoints.

---

🧩 Puzzles

Puzzles are one of the main elements of the game.

They must be related to:

- Programming.
- Logic.
- Problem solving.
- Programming concepts.

Challenges must be integrated into the story and allow the player to progress through the different levels.

---

📖 Story

The game's story will be:

«Linear»

This means that the main events and levels will follow a predefined sequence.

General progression:

Introduction
    ↓
Tutorial
    ↓
Level 1
    ↓
Level 2
    ↓
Level 3
    ↓
Level 4
    ↓
Level 5
    ↓
Level 6
    ↓
Results
    ↓
Leaderboard

---

🐶 Main Character

The main character defined for the project is:

«🐶 Female Jack Russell»

The protagonist will be part of the game's narrative experience.

---

🔞 Content Restrictions

Escape Byte is intended for an audience aged 14 and older.

The game must comply with the following content restrictions:

Content| Allowed
Violence| ❌
Pornography| ❌
Cybercrime| ❌

Rule

«All developed content must remain within the project's defined content restrictions.»

---

💰 Price

Escape Byte will be a:

«🟢 Free-to-play game»

No payment model is currently planned for accessing the game.

---

🌐 Target Platforms

The game must be developed with the following platforms in mind from the beginning:

Platform| Target
🌐 Web| ✅
🤖 Android| ✅
🍎 iOS| ✅

All design and development decisions must consider cross-platform compatibility.

---

⚙️ General Functional Requirements

The following behaviors are part of the general functionality currently defined for the game:

ID| Requirement
RF-01| Allow games with 1 to 4 players.
RF-02| Allow single-player games.
RF-03| Allow cooperative games.
RF-04| Allow interaction with objects.
RF-05| Allow players to solve programming puzzles.
RF-06| Implement a time system.
RF-07| Implement a pause system.
RF-08| Implement a scoring system.
RF-09| Implement a global leaderboard.
RF-10| Implement an inventory system.
RF-11| Implement a tutorial.
RF-12| Allow completion of 6 levels.
RF-13| Restart the game when the player loses.
RF-14| Prevent a fifth player from joining a session.
RF-15| Record the results of a completed game.

«Note: These requirements represent the general scope currently documented. Detailed requirements for each functionality will be developed and linked later to the corresponding Features, User Stories, and Tasks in Jira.»

---

🛠️ General Technical Requirements

The project must use the defined technological architecture.

🎮 Game

Unity 6
C#
URP
Unity Input System

🌐 Multiplayer

Netcode for GameObjects
Unity Multiplayer Services
Unity Transport
Relay

⚙️ Backend

Node.js
Express.js

🗄️ Database

PostgreSQL
Sequelize

🔀 Version Control

Git
GitHub

---

📱 Cross-Platform Compatibility

Features must be designed considering the differences between the target platforms.

Web

Keyboard
Mouse

Android

Touch

iOS

Touch

The input system must use Unity Input System.

---

🌐 Multiplayer Rules

The multiplayer system must respect the following limits:

1 player   → ✅
2 players  → ✅
3 players  → ✅
4 players  → ✅
5 players  → ❌

The session must control the number of connected players and reject new connections when the maximum capacity is reached.

---

📌 Rules Summary

Category| Main Rule
👥 Players| Maximum 4
🎮 Game Mode| Single-player and cooperative
👁️ Perspective| First Person
📖 Story| Linear
🗺️ Levels| 6
⏱️ Time| Countdown
⏸️ Pause| Available
⭐ Score| Available
🏆 Leaderboard| 800+ points
🚫 Checkpoints| Not available
🔄 Defeat| Restart from the beginning
💾 Auto-Save| Only when player is stopped
🐶 Character| Female Jack Russell
🔞 Age| 14+
💰 Price| Free
🚫 Violence| Not allowed
🚫 Pornography| Not allowed
🚫 Cybercrime| Not allowed
🌐 Platforms| Web, Android, iOS

---

🔗 Relationship with Jira

The requirements documented on this page serve as a reference for the project's work structure:

Requirement
    ↓
Epic
    ↓
Feature
    ↓
User Story
    ↓
Task
    ↓
GitHub Issue
    ↓
Pull Request

All implementations must respect the scope established in each Task and maintain the relationship between planning and development.

---

📚 Related Documentation

- 🏠 "Home" (Home)
- 🎮 "Project Vision" (Project-Vision)
- 🏗️ Architecture
- 🎮 Game Design
- 🕹️ Gameplay
- 🌐 Multiplayer
- 🧱 Unity
- ⚙️ Backend
- 🗄️ Database
- 📊 Jira and Scrum

---

«🐶💻 Main Project Rule

All development decisions must respect the vision, rules, and restrictions defined for Escape Byte.»