# 🧪 Testing

This section defines the testing strategy for **NEXUS-9: Escape Laboratory**.

Testing is used to verify that the game functions correctly, that the different components work together, and that the final product meets the defined requirements.

---

# 🎯 Testing Objectives

The main objectives are:

- Verify that the game starts correctly.
- Verify navigation between screens.
- Verify the functionality of each level.
- Verify puzzle validation.
- Verify inventory interactions.
- Verify the timer.
- Verify the scoring system.
- Verify the hint system.
- Verify frontend and backend communication.
- Identify and correct bugs.
- Validate the final project before delivery.

---

# 🔬 Testing Strategy

The project uses several types of testing:

| Testing Type | Purpose |
|---|---|
| Functional Testing | Verify that game functionalities work correctly. |
| Integration Testing | Verify communication between components. |
| UI Testing | Verify interface behavior and navigation. |
| API Testing | Verify backend endpoints. |
| Database Testing | Verify data storage and retrieval. |
| Gameplay Testing | Verify the game experience and level progression. |
| Regression Testing | Verify that new changes do not break existing functionality. |
| Acceptance Testing | Verify that the project meets the defined acceptance criteria. |

---

# 🎮 Functional Testing

Functional testing focuses on the main game features.

The following functionalities should be tested:

- Main menu.
- Tutorial.
- Level selection.
- Level progression.
- Object interaction.
- Puzzle solving.
- Inventory.
- Doors.
- Timer.
- Hints.
- Score.
- Victory screen.
- Defeat screen.

---

# 🧩 Level Testing

Each level should be tested independently.

## Level 1 — Laboratory

The following should be verified:

- The player can enter the level.
- The player can interact with the required objects.
- The power sequence works correctly.
- The computer can be activated.
- The system can be checked.
- The access card is obtained.
- The door can be unlocked.
- The player can progress to Level 2.

---

## Level 2 — Control Room

The following should be verified:

- The player can enter the level.
- The logic puzzle is displayed.
- The correct code is accepted.
- An incorrect code is rejected.
- The appropriate score is applied.
- The Master Code is obtained.
- The door can be opened.
- The player can progress to Level 3.

---

## Level 3 — NEXUS-9 Core

The following should be verified:

- The player can enter the level.
- The pattern puzzles are displayed.
- Correct answers are validated.
- Incorrect answers are rejected.
- The final code is validated.
- The containment protocol is disabled.
- The emergency door is unlocked.
- The victory state is displayed.

---

# 🧪 Test Case Format

Each test case should contain:

```text
Test Case ID
Description
Preconditions
Steps
Expected Result
Actual Result
Status
```

Example:

```text
Test Case ID: TC-001

Description:
Start the game from the main menu.

Preconditions:
The application is installed and running.

Steps:
1. Open the application.
2. Select "Start Game".

Expected Result:
The tutorial or level selection screen is displayed.

Actual Result:
To be completed during testing.

Status:
Pending
```

---

# 📋 Test Cases

| ID | Test | Expected Result |
|---|---|---|
| TC-001 | Start game | Game starts correctly |
| TC-002 | Open tutorial | Tutorial is displayed |
| TC-003 | Select Level 1 | Level 1 loads |
| TC-004 | Solve Level 1 puzzle | Correct answer is accepted |
| TC-005 | Complete Level 1 | Level 2 becomes available |
| TC-006 | Solve Level 2 puzzle | Correct code is accepted |
| TC-007 | Enter incorrect answer | Penalty is applied |
| TC-008 | Complete Level 2 | Level 3 becomes available |
| TC-009 | Solve Level 3 patterns | Correct answers are accepted |
| TC-010 | Enter final code | Escape sequence starts |
| TC-011 | Complete game | Victory screen is displayed |
| TC-012 | Calculate score | Final score is displayed correctly |

---

# 🌐 API Testing

The backend REST API should be tested independently from the frontend.

API testing can be performed using **Postman**.

Example:

```http
GET /api/levels
```

Expected behavior:

```text
HTTP Status: 200 OK
Response: JSON data containing available levels
```

Other endpoints should be tested according to the final API implementation.

---

# 🗄️ Database Testing

Database testing verifies that information is correctly stored and retrieved.

The following entities should be verified:

```text
Users
Levels
Puzzles
Items
Progress
Scores
```

Tests should verify:

- Data insertion.
- Data retrieval.
- Data modification.
- Data relationships.
- Required fields.
- Data consistency.

---

# 🎨 UI Testing

The interface should be tested on the supported screen orientations and sizes.

The following elements should be verified:

- Buttons.
- Menus.
- Dialogs.
- HUD.
- Inventory.
- Puzzle interface.
- Score display.
- Timer.
- Navigation.
- Victory screen.
- Defeat screen.

The interface should remain usable and readable on supported devices.

---

# ⏱️ Gameplay Testing

Gameplay testing verifies the complete player experience.

The following flow should be tested:

```text
Main Menu
    ↓
Tutorial
    ↓
Level Selection
    ↓
Level 1
    ↓
Level 2
    ↓
Level 3
    ↓
Final Escape
    ↓
Final Score
```

The complete flow should be possible without unexpected interruptions.

---

# 🐞 Bug Tracking

When a problem is identified, it should be documented.

A bug report should contain:

```text
Bug ID
Title
Description
Steps to Reproduce
Expected Result
Actual Result
Severity
Status
Assigned Team
```

Example:

```text
Bug ID: BUG-001

Title:
Level 2 door does not unlock.

Description:
The door remains locked after entering the correct code.

Steps to Reproduce:
1. Enter Level 2.
2. Solve the puzzle.
3. Enter the correct code.
4. Select the confirmation button.

Expected Result:
The door opens.

Actual Result:
The door remains closed.

Severity:
High

Status:
Open

Assigned Team:
Gameplay
```

---

# 🚦 Bug Severity

Bugs can be classified according to their impact.

| Severity | Description |
|---|---|
| Critical | Prevents the application or game from functioning. |
| High | Prevents an important functionality from working. |
| Medium | Affects a functionality but has a workaround. |
| Low | Minor problem with limited impact. |

---

# 🔄 Regression Testing

Regression testing should be performed after important changes.

For example, after modifying the puzzle system, the team should verify:

```text
Puzzle
  ↓
Score
  ↓
Inventory
  ↓
Door
  ↓
Level Progression
```

This helps identify unintended effects caused by changes.

---

# ✅ Acceptance Criteria

Before final delivery, the project should verify that:

- The game starts correctly.
- The tutorial works.
- The three levels are accessible.
- The puzzles can be solved.
- Incorrect answers produce the defined consequences.
- Rewards are correctly assigned.
- Doors unlock correctly.
- The score is calculated.
- The timer works.
- Hints work.
- The final escape sequence works.
- The victory screen is displayed.
- The backend can communicate with the frontend.
- Required project documentation is complete.

---

# 🏁 Final Testing Process

Before final delivery:

```text
Development
    ↓
Functional Testing
    ↓
Integration Testing
    ↓
Bug Identification
    ↓
Bug Fixing
    ↓
Regression Testing
    ↓
Acceptance Testing
    ↓
Final Validation
    ↓
Project Delivery
```

---

# 📊 Testing Status

The testing status should be tracked during development.

| Area | Status |
|---|---|
| Main Menu | Pending |
| Tutorial | Pending |
| Level 1 | Pending |
| Level 2 | Pending |
| Level 3 | Pending |
| Inventory | Pending |
| Timer | Pending |
| Hints | Pending |
| Scoring | Pending |
| Backend API | Pending |
| Database | Pending |
| Integration | Pending |
| Final Victory Flow | Pending |

The status should be updated as testing is completed.

---

# 📚 Related Documentation

- [Project Overview](Project-Overview)
- [User Stories](User-Stories)
- [Game Design](Game-Design)
- [Levels](Levels)
- [Technical Documentation](Technical-Documentation)
- [UML Diagrams & Modeling](UML-Diagrams-&-Modeling)
- [Git & Development Workflow](Git-&-Development-Workflow)
- [Project Management](Project-Management)
- [Documentation & Delivery](Documentation-&-Delivery)