# 📋 Project Management

This section describes the project management methodology used to develop **NEXUS-9: Escape Laboratory**.

The project follows an agile approach based on **Scrum**, using **Jira** for planning, task management, progress tracking, and team coordination.

---

# 🎯 Purpose

Project management helps the team:

- Organize development activities.
- Define responsibilities.
- Track project progress.
- Manage tasks and priorities.
- Identify blockers.
- Coordinate the six development teams.
- Monitor project milestones.
- Maintain visibility of the project status.

---

# 🔄 Scrum Methodology

The project uses Scrum principles to organize the development process.

The main Scrum activities are:

```text
Product Backlog
       ↓
Sprint Planning
       ↓
Development
       ↓
Daily Scrum
       ↓
Sprint Review
       ↓
Sprint Retrospective
       ↓
Next Sprint
```

---

# 👥 Scrum Roles

## Scrum Master

The Scrum Master is responsible for facilitating the Scrum process and helping the team maintain an organized workflow.

Main responsibilities include:

- Organizing Scrum activities.
- Facilitating meetings.
- Monitoring blockers.
- Supporting communication between teams.
- Following project progress.
- Supporting Jira organization.
- Coordinating project integration.
- Supporting the final delivery.

---

## Development Teams

The project is divided into six development teams:

| Team | Main Responsibility |
|---|---|
| Backend | API, server and database |
| Game Design | Story, levels and puzzles |
| Gameplay | Game mechanics and systems |
| Flutter 1 | Main frontend and Level 1 |
| Flutter 2 | Levels 2–3 and integration |
| UX/UI | Interface, visual identity and assets |

---

# 📋 Jira

Jira is used as the main project management platform.

The project board contains the tasks required to plan, develop, test, and document NEXUS-9.

## Jira Project

The project is organized using:

- Epics
- Stories
- Tasks
- Subtasks
- Bugs
- Sprints

---

# 🧩 Project Epics

The project contains the following main epics:

| # | Epic |
|---|---|
| 1 | Design and Planning |
| 2 | UX/UI and Assets |
| 3 | Core Game Systems |
| 4 | Level 1 |
| 5 | Level 2 |
| 6 | Level 3 |
| 7 | Backend and Database |
| 8 | Integration |
| 9 | Testing and Quality |
| 10 | Documentation and Delivery |

---

# 📌 Jira Workflow

Tasks follow a workflow similar to:

```text
Backlog
   ↓
To Do
   ↓
In Progress
   ↓
Review
   ↓
Done
```

### Backlog

Tasks that have been identified but have not yet been scheduled.

### To Do

Tasks selected for development.

### In Progress

Tasks currently being developed.

### Review

Tasks that require verification or review.

### Done

Tasks that have been completed and validated.

---

# 🏃 Sprint Planning

Before starting a sprint, the team identifies:

- Objectives.
- User stories.
- Tasks.
- Priorities.
- Team responsibilities.
- Expected deliverables.

The selected tasks are added to the sprint in Jira.

---

# 📅 One-Week Development Plan

The project includes a one-week development plan.

| Day | Main Activities |
|---|---|
| Day 1 | Planning, architecture and level design |
| Day 2 | Core systems and UI |
| Day 3 | Level 1 development |
| Day 4 | Levels 2 and 3 |
| Day 5 | Integration |
| Day 6 | Testing and fixes |
| Day 7 | Documentation and final delivery |

---

# 📅 Day 1 — Planning

Main activities:

- Define project architecture.
- Review requirements.
- Define level structure.
- Organize Jira tasks.
- Assign responsibilities.
- Review Git branches.
- Define development priorities.

---

# ⚙️ Day 2 — Core Systems

Main activities:

- Implement basic game systems.
- Create navigation.
- Develop main UI components.
- Configure frontend structure.
- Begin backend integration.

---

# 🧪 Day 3 — Level 1

Main activities:

- Implement Laboratory environment.
- Implement the Level 1 puzzle.
- Add interactions.
- Add reward system.
- Test level progression.

---

# 🧩 Day 4 — Levels 2 and 3

Main activities:

- Implement Control Room.
- Implement NEXUS-9 Core.
- Add Level 2 logic puzzle.
- Add Level 3 pattern puzzles.
- Implement final escape sequence.

---

# 🔗 Day 5 — Integration

Main activities:

- Integrate frontend components.
- Integrate gameplay systems.
- Connect frontend and backend.
- Verify navigation.
- Resolve integration problems.

---

# 🧪 Day 6 — Testing

Main activities:

- Test all levels.
- Test puzzles.
- Test scoring.
- Test timer.
- Test inventory.
- Test hints.
- Identify and fix bugs.

---

# 📚 Day 7 — Documentation and Delivery

Main activities:

- Complete technical documentation.
- Complete game documentation.
- Review UML diagrams.
- Review GitHub Wiki.
- Prepare final evidence.
- Verify project requirements.
- Prepare the final project delivery.

---

# 🚧 Blocker Management

When a team encounters a blocker, it should be communicated as soon as possible.

Example:

```text
Team: Flutter 1
Blocker: Backend endpoint unavailable
Impact: Level 1 cannot retrieve required data
Action: Coordinate with Backend team
Status: Pending
```

The Scrum Master helps coordinate the resolution between teams.

---

# 📊 Progress Tracking

Project progress can be monitored through:

- Jira board.
- Sprint progress.
- Completed tasks.
- Open bugs.
- Pull Requests.
- Git branches.
- Integration status.
- Testing results.

---

# 🔗 Team Coordination

The teams must communicate when their work depends on another team.

Example:

```text
UX/UI
   ↓
Provides interface designs
   ↓
Flutter Teams
   ↓
Implement interface
   ↓
Gameplay
   ↓
Integrates game mechanics
   ↓
Backend
   ↓
Provides required API
```

---

# 📌 Project Management Principles

The project follows these principles:

- Clear responsibilities.
- Continuous communication.
- Incremental development.
- Frequent testing.
- Visible progress.
- Early identification of blockers.
- Documentation of important decisions.
- Controlled integration.

---

# 📚 Related Documentation

- [Home](Home)
- [Project Overview](Project-Overview)
- [Team & Responsibilities](Team-&-Responsibilities)
- [User Stories](User-Stories)
- [Game Design](Game-Design)
- [Levels](Levels)
- [Technical Documentation](Technical-Documentation)
- [Git & Development Workflow](Git-&-Development-Workflow)
- [Testing](Testing)
- [Documentation & Delivery](Documentation-&-Delivery)