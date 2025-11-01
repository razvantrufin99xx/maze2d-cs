# 2D Maze Game

A simple 2D maze game created in C# using Windows Forms. The game features:

- Randomly generated mazes using recursive backtracking algorithm
- Player movement using arrow keys
- Three NPCs with random movement
- Clear visual distinction between player (blue), NPCs (red), and exit (green)

## How to Play

1. Use arrow keys to move the player (blue circle)
2. Avoid the NPCs (red circles)
3. Try to reach the exit (green square)

## Requirements

- .NET Core 10.0 or later
- Windows OS

## Building and Running

To build and run the game:

```bash
dotnet build
dotnet run
```

## Project Structure

- `Program.cs` - Entry point of the application
- `GameForm.cs` - Main game window and input handling
- `MazeGame.cs` - Core game logic and maze generation
- `Characters.cs` - Player and NPC class definitions