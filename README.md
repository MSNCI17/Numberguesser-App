# NumberGuesser App

Windows console application written in C# / .NET - Simple number guessing game. 

### Version
1.0.0

## Setup & Compilation

### Prerequisites
- **Windows**: Visual Studio 2015 or later, or .NET Framework 4.5.2+
- **Linux/Mac**: Mono or .NET SDK

### Compile on Windows
1. Open `NumberGuesser.sln` in Visual Studio
2. Click **Build > Build Solution** (or press Ctrl+Shift+B)
3. The compiled `.exe` will be in `bin/Debug/` or `bin/Release/`

### Compile on Linux/Mac (using Mono)
```bash
cd /path/to/Numberguesser-App-master
mcs -out:NumberGuesser.exe Program.cs Properties/AssemblyInfo.cs
```

### Compile on Linux/Mac (using .NET SDK)
```bash
dotnet build NumberGuesser.csproj -c Debug
```

## Running the Game

### Windows
```
bin/NumberGuesser.exe
```

### Linux/Mac (with Mono)
```bash
mono NumberGuesser.exe
```

### Linux/Mac (with .NET)
```bash
dotnet run
```

## How to Play

1. **Enter Your Name**: The game will ask for your name and greet you
2. **Guess a Number**: A random number between 1 and 10 is selected. Try to guess it!
3. **Input Validation**: Make sure to enter a valid number (1-10). Non-numeric input will be rejected
4. **Feedback**: 
   - ❌ Wrong number → Try again
   - ✅ Correct number → You win!
5. **Play Again**: After winning, choose to play another round (Y) or exit (N)

## Game Features

- **Random Number Generation**: Each game generates a new random number
- **Input Validation**: Only accepts numeric input
- **Color-Coded Messages**: 
  - Green for app info
  - Red for error messages
  - Yellow for success messages
- **Multiple Rounds**: Play as many times as you want!