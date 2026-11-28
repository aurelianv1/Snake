# Snake

The classic Snake game made in **Unity** (2022.3) with C#. Works with a keyboard on desktop and with
swipe gestures on mobile.

## Features

- Main menu scene with a Play button
- Grid-based movement; the snake grows every time it eats
- Food respawns at a random position inside the play area
- Hitting a wall or your own tail resets the game

## Controls

| Input | Action |
|---|---|
| `W` `A` `S` `D` | Change direction |
| Swipe (mobile) | Change direction |

## Project structure

```
Assets/
├── menu.unity           main menu
├── Scenes/Snake.unity   game scene
├── MainMenu.cs          loads the game scene
├── Snake.cs             movement, growth, collisions, swipe input
├── Food.cs              random food placement
└── SnakeSegment.prefab  body segment
```

## Running

1. Open the project folder in Unity Hub with Unity **2022.3.44f1** (or a newer 2022.3 LTS).
2. Open `Assets/menu.unity` and press Play.

To build for Android, add both scenes in *File → Build Settings* with the menu first.
