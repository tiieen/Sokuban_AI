<div align="center">

# Sokoban AI

### A 2D Puzzle Game Using Python, Pygame and Hill-Climbing Search

![Python](https://img.shields.io/badge/Python-3.x-3776AB?logo=python&logoColor=white)
![Pygame](https://img.shields.io/badge/Pygame-2D%20Game-2F6B4F)
![Algorithm](https://img.shields.io/badge/AI-Hill%20Climbing-E67E22)
![Project](https://img.shields.io/badge/Type-University%20Team%20Project-blue)
![Status](https://img.shields.io/badge/Status-Completed-success)

</div>


## Project Overview

**Sokoban AI** is a university team project developed using Python and Pygame.

The project recreates the classic Sokoban puzzle game, in which the player must push boxes onto designated target positions while avoiding blocked or unsolvable states.

In addition to manual gameplay, the project explores the use of the **Hill-Climbing search algorithm** to find possible solutions for Sokoban maps.

Through this project, our team practiced Python programming, game development, problem decomposition and fundamental Artificial Intelligence search techniques.


## Project Objectives

The main objectives of the project were to:

- Develop a functional 2D Sokoban game using Python.
- Use Pygame to create the game interface and handle player interaction.
- Represent the puzzle as a state-space search problem.
- Implement the Hill-Climbing algorithm for automated puzzle solving.
- Design a heuristic function to evaluate possible game states.
- Manage maps, test cases, checkpoints and saved game data.
- Practice teamwork, task allocation, testing and source-code integration.


## Game Objective

The objective of Sokoban is to move all boxes onto the target positions.

The player can move around the map and push a box into an adjacent empty space. However, boxes cannot be pulled.

Because of this rule, each move must be planned carefully. Pushing a box into a corner or blocked position may make the level impossible to complete.

A level is completed when all boxes are placed on their corresponding target positions.


## Main Features

- Grid-based Sokoban gameplay.
- Player movement and box-pushing mechanics.
- Collision handling between the player, boxes and walls.
- Multiple game maps and test cases.
- Visual game interface developed with Pygame.
- Game assets stored in a separate folder.
- Save-game data managed using JSON.
- Map creation and processing utilities.
- Hill-Climbing algorithm for automated puzzle solving.
- Checkpoint storage for testing and development.


## AI Approach

The project applies the **Hill-Climbing algorithm** to explore possible moves and search for a state that is closer to the goal.

The general search process includes:

1. Representing the current positions of the player, boxes, walls and targets.
2. Generating valid neighboring states from possible movements.
3. Evaluating each state using a heuristic function.
4. Selecting the neighboring state with the best evaluation score.
5. Repeating the process until a solution is found or no better state is available.

The heuristic function can evaluate a state based on factors such as the distance between boxes and their nearest target positions.


## Limitations of Hill Climbing

Hill Climbing is simple and relatively easy to implement, but it does not guarantee an optimal solution.

The algorithm may encounter:

- Local optimum states.
- Plateaus where multiple states have similar scores.
- Deadlock positions.
- Repeated or ineffective moves.
- Situations where a solution exists but cannot be reached through greedy improvement.

Therefore, the algorithm is mainly used in this project to demonstrate the application of a basic AI search technique.


## Technologies Used

- **Python**
- **Pygame**
- **JSON**
- **Hill-Climbing Search**
- **Visual Studio / Visual Studio Code**
- **GitHub**


## Repository Structure

```text
Sokuban_AI/
│
├── assets/
│   └── Images and visual resources used by the game
│
├── checkpoints/
│   └── Saved checkpoints used during development
│
├── testcases/
│   └── Sokoban maps and test cases
│
├── Sokuban.py
├── hill_climbing.py
├── support_function.py
├── tao_map.py
├── savegame.json
├── game_DAY_THUNG.pyproj
├── .gitattributes
└── README.md
```

| File/Folder | Description |
|---|---|
| `Sokuban.py` | Main game file and program entry point |
| `hill_climbing.py` | Implementation of the Hill-Climbing search algorithm |
| `support_function.py` | Supporting functions used by the game |
| `tao_map.py` | Utility for creating or processing game maps |
| `savegame.json` | Stores saved game information |
| `assets/` | Contains images and visual game resources |
| `testcases/` | Contains maps and cases used to test the game |
| `checkpoints/` | Contains saved checkpoints created during development |
| `game_DAY_THUNG.pyproj` | Python project configuration file |


## Installation and Usage

### 1. Clone the repository

```bash
git clone https://github.com/tiieen/Sokuban_AI.git
cd Sokuban_AI
```

### 2. Install Pygame

```bash
pip install pygame
```

### 3. Run the game

```bash
python Sokuban.py
```

On some Windows computers, use:

```bash
py Sokuban.py
```


## How to Play

The game is controlled using the keyboard.

Common controls include:

| Key | Action |
|---|---|
| Arrow Up | Move up |
| Arrow Down | Move down |
| Arrow Left | Move left |
| Arrow Right | Move right |

The level is completed when all boxes are moved onto the target positions.

> The exact controls may vary depending on the current version of the game.


## Team Collaboration

This project was completed as part of a university group assignment.

During the development process, team members worked together to:

- Analyze the requirements of the Sokoban game.
- Divide the project into smaller modules.
- Implement gameplay and AI-related functions.
- Create and test game maps.
- Identify and fix errors.
- Integrate individual modules into the final program.
- Prepare the project for demonstration and submission.

The project helped the team improve communication, task coordination, version management and collaborative problem-solving skills.

## My Contribution

**Võ Huỳnh Thủy Tiên**

My contribution to the project included:

- Participating in requirement analysis and solution planning.
- Supporting the implementation and integration of project modules.
- Testing gameplay functions and Sokoban maps.
- Identifying errors and coordinating fixes with team members.
- Organizing project files and preparing the GitHub repository.
- Contributing to project documentation and presentation.

> This repository is used to present the project in my academic and technical portfolio. The project was developed collaboratively by the university team.


## Skills Developed

Through this project, I gained practical experience in:

- Python programming.
- Modular source-code organization.
- Basic 2D game development with Pygame.
- State-space representation.
- Heuristic search algorithms.
- File and JSON data management.
- Testing and debugging.
- Team collaboration and task coordination.
- Technical documentation using GitHub.


## Current Limitations

- Hill Climbing does not guarantee an optimal solution.
- The algorithm may become stuck in a local optimum.
- Deadlock detection can be improved.
- Performance may decrease with larger or more complex maps.
- The user interface can be further improved.
- Automated testing is currently limited.
- The source-code structure can be refactored for easier maintenance.


## Future Improvements

Possible improvements for the project include:

- Implementing automatic deadlock detection.
- Comparing Hill Climbing with BFS, A* and Greedy Best-First Search.
- Improving the heuristic evaluation function.
- Adding a level-selection interface.
- Adding move and push counters.
- Adding sound effects and animations.
- Displaying the AI solving process step by step.
- Adding automated unit tests.
- Improving code structure and documentation.
- Storing completed levels and solution history.


## My Contribution

**Võ Huỳnh Thủy Tiên**

My contribution to the project included:

- Participating in requirement analysis and solution planning.
- Supporting the implementation and integration of project modules.
- Testing gameplay functions and Sokoban maps.
- Identifying errors and coordinating fixes with team members.
- Organizing project files and preparing the GitHub repository.
- Contributing to project documentation and presentation.

> This repository is presented as part of my academic portfolio. The original project was developed collaboratively by a university student team.
## Author Profile

**Võ Huỳnh Thủy Tiên**  
Data Science Student  
Ho Chi Minh City University of Industry and Trade

- GitHub: [tiieen](https://github.com/tiieen)
- Email: vohuynhthuytien1769@gmail.com

---

## Disclaimer

This project was developed for educational purposes as part of a university group assignment.

The repository is presented as part of my academic portfolio, while the original project work and contributions belong to all participating team members.
