# Wasteram Terminal Simulator™ Wiki

## Overview

Wasteram Terminal Simulator™ is a Python-based terminal game developed by Breamm (Tunva). It simulates a command-line environment filled with humorous commands, hidden features, ASCII art, achievements, and mini-games.

The project combines a fake operating system experience (Wasteram + SolnaMOS) with interactive gameplay elements such as unlocking achievements, installing apps, and exploring commands.

---

## Features

* Command-based gameplay
* Achievement system with unlock tracking
* Save system using `save.json`
* ASCII art rendering
* Fake OS environment (SolnaMOS)
* Mini-games (coinflip)
* App installation system
* Sound effects using `winsound`
* YouTube and web integrations

---

## Installation

### Requirements

* Python 3.x
* Windows OS (required for `winsound` and `cls` command)

### Run the Game

#### Play from ZIP (Recommended for Players)

1. Download the game ZIP file.
2. Extract the ZIP anywhere on your computer.
3. Open the extracted folder.
4. Double-click:

```
WASTERAM.exe
```

5. The game will launch automatically.

Notes:

* No Python installation required
* Works on Windows only

#### For Developers (Optional)

If you want to rebuild the executable:

```
pip install pyinstaller
pyinstaller --onefile main.py
```

Then run the `.exe` from the `dist` folder.

---

## Core Systems

### 1. Command System

The game is driven entirely by user input commands.

Example:

```
Wasteram/Terminal> hello
```

### 2. Achievement System

Achievements are stored in a dictionary and saved to `save.json`.

Each achievement contains:

* Name
* Unlock status

Example achievements:

* First Command
* Hello World
* Coin Winner
* Installed App

### 3. Save System

Game progress is saved automatically using JSON.

Saved data includes:

* Achievements
* Installed apps
* Player name
* Total play time

### 4. App System

Players can install and open apps.

Available apps:

* solna
* testing
* minigame

Commands:

```
command install solna
command Enter solna
```

### 5. SolnaMOS

A secondary terminal system inside the game.

Features:

* Separate command loop
* Custom interface
* Player naming system

Commands:

* help
* clear
* exit
* atsmos

### 6. Mini-game System

Includes a coin flip game.

Command:

```
coinflip
```

Win or lose results unlock different achievements.

---

## Command List

### Basic Commands

* command → Show command list
* hello → Prints "Hello World"
* clear → Clears the terminal
* exit → Exit the game
* test → Run test sequence

### Fun Commands

* what 9+10 → Meme response
* kim jong un → Opens video
* squidward yell → Opens video
* burger → Opens video
* homero → Opens video
* pigeon → Opens video

### Silent Movie Zone

* smo 1
* smo 2
* smo 3
* smo 4

### Utility Commands

* command print → Print custom text
* command load → Loading animation
* command randomNum → Generate random number
* command scream → Opens scream video
* command sudo → Joke command

### Math Commands

* command plusNum
* command minusNum
* command divNum
* command mutiNum

Only accepts numeric input.

### Draw Commands

```
command draw
```

Available drawings:

* cabbit
* earth
* Solna
* Wasteram

### Profile & Progress

* command profile → Show play time and achievements
* command progress → Show achievement list

### App Commands

* command install <app>
* command Enter <app>

---

## ASCII Art System

The game includes multiple ASCII art renders:

* Cabbit
* Earth
* Solna
* Wasteram logo

These are displayed using command-based triggers.

---

## Sound System

Uses `winsound.Beep()` for:

* Intro music
* Achievement unlock sounds

---

## File Structure

```
WASTERAM.exe
save.json
```

---

## Known Limitations

* Windows-only features (`winsound`, `cls`)
* No error handling for non-integer numeric inputs beyond `isdigit()`
* Limited scalability for command parsing

---

## Credits

Developer: Breamm (Tunva)

---

## Modding Policy

Players are allowed to modify (mod) the game for personal use, learning, and creative purposes.

You can:

* Edit the source code
* Add new commands or features
* Customize visuals and behavior

However:

* Do not use this game or its code for harmful, malicious, or illegal activities
* Do not redistribute modified versions in a way that harms others or misrepresents the original project

---

## Notes

This project is intended as a fun and experimental terminal simulation. It blends humor, memes, and basic programming systems into a single interactive experience.
