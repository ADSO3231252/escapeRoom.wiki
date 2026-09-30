# 🌿 Git & Development Workflow

This section defines the Git and GitHub workflow used by the NEXUS-9: Escape Laboratory development team.

The workflow is designed to keep the repository organized, protect stable code, and allow multiple teams to work simultaneously.

---

# 🎯 Purpose

The Git workflow helps the team:

- Organize development.
- Separate features and responsibilities.
- Protect stable branches.
- Facilitate collaboration.
- Track changes.
- Review code before integration.
- Reduce conflicts.
- Maintain a clear project history.

---

# 🌳 Branch Strategy

The project uses the following branch structure:

```text
main
└── develop
    ├── team/backend
    ├── team/game-design
    ├── team/gameplay
    ├── team/flutter-1
    ├── team/flutter-2
    └── team/ux-ui
```

---

# 🔵 Main Branch

```text
main
```

The `main` branch contains the stable version of the project.

### Rules

- Do not develop directly on `main`.
- Changes must be reviewed before integration.
- Only tested and stable code should reach `main`.
- The branch represents an official project version.

---

# 🟢 Develop Branch

```text
develop
```

The `develop` branch is the main integration branch for development.

It contains the combined work from the different teams before the project is considered stable enough for `main`.

### Rules

- Feature development should not be performed directly on `develop`.
- Team branches are integrated into `develop`.
- Code should be tested before integration.
- Conflicts should be resolved before merging.

---

# 👥 Team Branches

Each development team has a dedicated branch:

```text
team/backend
team/game-design
team/gameplay
team/flutter-1
team/flutter-2
team/ux-ui
```

These branches allow each team to integrate the work of its members before sending it to `develop`.

---

# 🌱 Feature Branches

Individual functionalities should be developed using feature branches.

Feature branches must be created from the corresponding team branch.

Example:

```text
team/gameplay
      │
      ├── feature/inventory-system
      ├── feature/puzzle-system
      └── feature/timer-system
```

For example:

```bash
git checkout team/gameplay
git pull origin team/gameplay

git checkout -b feature/inventory-system
```

---

# 🔄 Development Flow

The general workflow is:

```text
develop
   ↓
Team Branch
   ↓
Feature Branch
   ↓
Development
   ↓
Testing
   ↓
Pull Request
   ↓
Team Branch
   ↓
Pull Request
   ↓
develop
   ↓
Testing
   ↓
main
```

---

# 💻 Basic Git Workflow

Before starting work:

```bash
git checkout develop
git pull origin develop
```

Switch to the appropriate team branch:

```bash
git checkout team/gameplay
git pull origin team/gameplay
```

Create a feature branch:

```bash
git checkout -b feature/my-feature
```

---

# ✏️ Making Changes

After implementing the functionality:

```bash
git status
```

Review the modified files.

Then add the changes:

```bash
git add .
```

Create a commit:

```bash
git commit -m "feat: add puzzle interaction system"
```

Push the feature branch:

```bash
git push -u origin feature/my-feature
```

---

# 🔀 Pull Requests

Pull Requests are used to review and integrate code.

## Feature → Team

When a feature is completed:

```text
feature/my-feature
        ↓
team/gameplay
```

The team reviews the implementation before merging it.

---

## Team → Develop

When the team has completed and tested its work:

```text
team/gameplay
        ↓
develop
```

The integration should be reviewed before merging.

---

## Develop → Main

When the project reaches a stable milestone:

```text
develop
   ↓
main
```

Only tested and approved changes should be integrated into `main`.

---

# 📝 Commit Convention

Commits should use clear and descriptive messages.

The recommended format is:

```text
type: description
```

## Common Types

| Type | Purpose |
|---|---|
| `feat` | New functionality |
| `fix` | Bug correction |
| `docs` | Documentation |
| `style` | Formatting or visual changes |
| `refactor` | Code restructuring |
| `test` | Tests |
| `chore` | Maintenance tasks |

---

# 📌 Commit Examples

### New functionality

```bash
git commit -m "feat: add level selection screen"
```

### Bug fix

```bash
git commit -m "fix: correct puzzle answer validation"
```

### Documentation

```bash
git commit -m "docs: update level 2 documentation"
```

### Refactoring

```bash
git commit -m "refactor: reorganize game systems"
```

### Testing

```bash
git commit -m "test: add puzzle validation tests"
```

---

# 🚫 What Not to Do

The following practices should be avoided:

### Do not work directly on `main`

```text
❌ main → development
```

### Do not use unclear commits

```text
❌ "changes"
❌ "update"
❌ "fix stuff"
```

### Do not commit sensitive information

Examples:

```text
.env
API keys
Passwords
Private credentials
```

### Do not merge untested functionality

Every feature should be tested before integration.

---

# 🧪 Testing Before Integration

Before creating a Pull Request, developers should verify:

- The application starts correctly.
- The implemented functionality works.
- Existing functionality was not broken.
- No unnecessary files were added.
- No sensitive information was committed.
- The code follows the project's organization.
- The branch is synchronized with its target branch when necessary.

---

# ⚔️ Merge Conflicts

When a merge conflict occurs:

```text
1. Identify the conflicting files.
2. Open the files.
3. Review both changes.
4. Decide which code should remain.
5. Remove conflict markers.
6. Test the application.
7. Commit the resolution.
```

Typical conflict markers are:

```text
<<<<<<< HEAD
Current branch changes
=======
Incoming changes
>>>>>>> branch-name
```

After resolving the conflict:

```bash
git add .
git commit -m "fix: resolve merge conflict"
```

---

# 🔐 Repository Protection

The following branches should be protected:

```text
main
develop
```

Recommended protections include:

- Pull Request required.
- Code review required.
- Direct pushes restricted.
- Tests must pass before merging when automated tests are available.

---

# 👥 Team Responsibilities

Each team is responsible for maintaining its branch.

| Team | Branch |
|---|---|
| Backend | `team/backend` |
| Game Design | `team/game-design` |
| Gameplay | `team/gameplay` |
| Flutter 1 | `team/flutter-1` |
| Flutter 2 | `team/flutter-2` |
| UX/UI | `team/ux-ui` |

Team members should coordinate changes before modifying shared files.

---

# 📦 Recommended Development Cycle

For each functionality:

```text
1. Select User Story
        ↓
2. Create Feature Branch
        ↓
3. Develop Functionality
        ↓
4. Test Functionality
        ↓
5. Commit Changes
        ↓
6. Push Branch
        ↓
7. Create Pull Request
        ↓
8. Code Review
        ↓
9. Merge into Team Branch
        ↓
10. Integration into Develop
```

---

# 📋 Branch Naming

Recommended formats:

### Team branches

```text
team/backend
team/game-design
team/gameplay
team/flutter-1
team/flutter-2
team/ux-ui
```

### Feature branches

```text
feature/login
feature/level-1
feature/puzzle-system
feature/inventory-system
feature/timer
feature/score-system
```

### Bug fixes

```text
fix/puzzle-validation
fix/navigation-error
fix/api-connection
```

---

# 📚 Related Documentation

- [Project Overview](Project-Overview)
- [Team & Responsibilities](Team-&-Responsibilities)
- [User Stories](User-Stories)
- [Technical Documentation](Technical-Documentation)
- [UML Diagrams & Modeling](UML-Diagrams-&-Modeling)
- [Project Management](Project-Management)
- [Testing](Testing)