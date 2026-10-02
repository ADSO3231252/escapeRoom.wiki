# Level 4 - La Terminal Cifrada

**Team:** Flutter Team 1
**Members:** Luiyer Gamaiel, Karen Herrera, Jhoan Marín, Johan Esteban Lemus, Jhoan Almario
**Platform:** Android and iOS (Flutter)

## About the level

Luna enters a dark room. The only light comes from a terminal that asks for a password. To open the door she has to solve three puzzles in order:

| # | Puzzle | What the player does | Answer |
|---|---|---|---|
| 1 | Binary message | Turns four groups of 8 bits into letters | LUNA |
| 2 | Caesar cipher | Moves each letter two positions back (NWPC) | LUNA |
| 3 | Final password | Joins the word with the sector number | LUNA4 |

The player needs Key 3 to enter and gets Key 4 at the end.

The level has a time limit of 5 minutes. Wrong answers do not take time away. If the time runs out, the player can try the level again.

## User stories

Each story is next to the view where it happens. Jira tasks are under the label `level4`.

Priority: **High** = needed to finish the level. **Medium** = makes the level better.

---

### View 1 - Dark Room

<img width="1300" height="816" alt="level4-01-dark-room" src="https://github.com/user-attachments/assets/9a2ba434-a661-4cc6-9b7c-5c7cfc2e3a2a" />

**US-L4-01 Enter the level with Key 3** (High)
As a player, I want to enter Level 4 only after I get Key 3, so that I follow the order of the story.

- With Key 3, Level 4 opens when Level 3 is finished.
- Without Key 3, Level 4 stays locked.
- If there is a saved game in Level 4, the player continues there.

**US-L4-02 Explore the dark room** (High)
As a player, I want to move Luna around a dark room where only the terminal is lit, so that I understand what to do.

- The room is dark and the terminal is the only thing with light.
- The message "La sala está a oscuras. Solo una terminal ilumina el lugar." shows up.
- Luna cannot go through the walls or the closed door.
- The door has a red light because it is locked.

**US-L4-03 Use the terminal** (High)
As a player, I want to get close to the terminal and tap it, so that I can start working on the password.

- When Luna is close, the hint "Toca la terminal" appears.
- If Luna is far, tapping the terminal does nothing.
- If Luna is close, tapping the terminal opens the terminal view.

---

### View 2 - Locked Terminal

<img width="1300" height="816" alt="level4-02-locked-terminal" src="https://github.com/user-attachments/assets/f381d022-9161-4da0-8e85-01c418310e3e" />

**US-L4-04 See the locked terminal** (High)
As a player, I want to see that the terminal is locked and asks for a password, so that I know what I have to solve.

- The terminal shows ACCESS DENIED and ENTER PASSWORD.
- The player can close the terminal and go back to the room without losing progress.
Saving to the server depends on the backend team. Level 4 shows the notice only.

**US-L4-05 See the time left during the level** (Medium)
As a player, I want to see the time left, so that I know how much I have to finish.

- The timer stays visible in the room and in the terminal.
- The level has a limit of 5 minutes.
- If the time reaches zero, the "time is up" screen shows up with a retry button.

---

### View 3 - Binary Message

<img width="1300" height="816" alt="level4-03-binary-message" src="https://github.com/user-attachments/assets/9fa8c46e-6dad-44d7-857b-9c353677d3ca" />

**US-L4-06 Solve the binary message** (High)
As a player, I want to translate a binary message, so that I find the first word of the password.

- The screen shows `01001100 01010101 01001110 01000001` and four boxes for the answer.
- Writing LUNA solves the puzzle and opens puzzle 2.
- Lowercase letters are also accepted.
- Any other word shows the error message.

**US-L4-07 See the puzzle progress** (Medium)
As a player, I want to know which puzzle I am on, so that I know how much is left.

- The terminal shows 1/3, 2/3 or 3/3.
- The number changes when a puzzle is solved.

---

### View 4 - Caesar Cipher

<img width="1300" height="816" alt="level4-04-caesar-cipher" src="https://github.com/user-attachments/assets/f271ffea-a1f1-4287-a29c-4dde5b10acd2" />

**US-L4-08 Solve the Caesar cipher** (High)
As a player, I want to decode a text by moving its letters, so that I confirm the key word.

- The screen shows the text NWPC and the hint "Retrocede dos posiciones".
- Writing LUNA solves the puzzle and opens puzzle 3.
- Puzzle 2 cannot be opened before puzzle 1 is solved.

**US-L4-09 Ask for hints** (High)
As a player, I want to ask for a hint when I am stuck, so that I can keep playing.

- The **?** button shows a hint for the current puzzle.
- Tapping **?** again shows the next hint.
- After the last hint, the first one shows up again.

---

### View 5 - Wrong Password

<img width="1300" height="816" alt="level4-05-wrong-password" src="https://github.com/user-attachments/assets/11ba51b0-0617-4b32-b9bc-ff6c3624b36c" />

**US-L4-10 Enter the final password** (High)
As a player, I want to write the final password in the terminal, so that I unlock the exit.

- The terminal shows "LUNA + 4" and a field for the password.
- Writing LUNA4 gives access.
- Spaces before or after the password are ignored.
- An empty field does not count as a failed attempt.

**US-L4-11 Get an error message** (High)
As a player, I want to know clearly when my answer is wrong, so that I can try again.

- The terminal shows ACCESS DENIED in red with the attempt number.
- The boxes turn red and then get cleared.
- There is no limit of attempts. Only the level timer keeps running.

---

### View 6 - Access Granted

<img width="1300" height="816" alt="level4-06-access-granted" src="https://github.com/user-attachments/assets/b7dd51b9-208f-48fe-8f88-7c9fca1db3de" />

**US-L4-12 See the access confirmation** (High)
As a player, I want a clear confirmation when the password is right, so that I know I finished the level.

- The terminal shows ACCESS GRANTED in green.
- The message "ACCESO AL NÚCLEO AUTORIZADO" appears.
- The room lights up and the door opens.

**US-L4-13 Get Key 4** (High)
As a player, I want to receive Key 4 when I finish the level, so that I can enter Level 5.

- Key 4 appears when the door opens.
- The key counter goes from 3/5 to 4/5.
- The key is not given twice if the level is loaded again.

**US-L4-14 Save the progress** (High)
As a player, I want the game to save by itself when I finish the level, so that I do not lose my progress.

- The game saves after the player gets Key 4.
- It saves the level, the difficulty, the keys and the time left.
- The message "Progreso guardado" appears.
- If saving fails, the game tries again and the player is not blocked.

**US-L4-15 Go to Level 5** (High)
As a player, I want to go to the next sector when I walk through the door, so that the story continues.

- Level 5 loads when Luna crosses the open door.
- If the game is still saving, the change of level waits.

---

### All views

**US-L4-16 Play on Android and iOS** (High)
As a player, I want to play the level on my phone, so that I can use the device I have.

- The terminal has its own keys, so the phone keyboard does not cover the screen.
- The level is played in landscape.
- Buttons are big enough to tap easily.

The iOS version uses the same code. It is built on a Mac with Xcode.

## Done means

- The story meets all its points.
- It was tested on Android.
- The code is in its own branch and went into `team/flutter-1` with a reviewed pull request.
- It does not break other levels.

## Screenshots on Android

Taken by Johan Esteban Lemus on a ZTE Blade A35e while testing the level.

### 1. Dark Room

<img width="1280" height="576" alt="level4-android-01-dark-room" src="https://github.com/user-attachments/assets/602dfeb9-302e-4d83-b36c-0cbfea3eb789" />

### 2. Locked Terminal

<img width="1280" height="576" alt="level4-android-02-locked-terminal" src="https://github.com/user-attachments/assets/e3bba7d3-73c4-4b70-b57c-325ad3e263da" />

### 3. Binary Message

<img width="1280" height="576" alt="level4-android-03-binary-message" src="https://github.com/user-attachments/assets/dd98c970-780a-4938-b050-5a14a3ad8258" />

### 4. Caesar Cipher

<img width="1280" height="576" alt="level4-android-04-caesar-cipher" src="https://github.com/user-attachments/assets/1d4770a0-6595-45d0-9b0d-31f1e9a4bc33" />

### 5. Wrong Password

<img width="1600" height="770" alt="level4-android-05-wrong-password" src="https://github.com/user-attachments/assets/7f062340-4d6d-4ad2-85e8-f63012313ed4" />

### 6. Access Granted

<img width="1280" height="576" alt="level4-android-06-access-granted" src="https://github.com/user-attachments/assets/83ac81ca-47df-4943-af2b-a68cc15e5651" />

## Diagrams

### Component diagram

<img width="892" height="502" alt="Diagrama de componentes drawio" src="https://github.com/user-attachments/assets/69fc001d-c90d-40b6-9b35-cb4b5d95b966" />

The level scene contains the terminal. The terminal shows the three puzzles, and the puzzles can ask for hints. When the last puzzle is solved the door opens and the player gets Key 4 for Level 5. The progress is saved in the phone.

### Deployment diagram

<img width="920" height="727" alt="Diagrama de componentes drawio" src="https://github.com/user-attachments/assets/fb071abd-ae79-4ff3-b6e2-0d4252008af5" />

### Class diagram

<img width="1210" height="693" alt="Diagrama de despliegue-drawio" src="https://github.com/user-attachments/assets/099ff310-428b-4336-9f2a-44a09eaa9f4b" />

### Architecture diagram

<img width="1262" height="1071" alt="arquitectura_nivel04 drawio 0" src="https://github.com/user-attachments/assets/72a6a940-07a8-4bc2-9dbd-f3d0e9b87b96" />

### Activity diagram

<img width="712" height="777" alt="activity-diagram drawio" src="https://github.com/user-attachments/assets/1be87f40-a2ac-46d4-8d57-e1723354e16a" />




