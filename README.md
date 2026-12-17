# Zombie Shelter

Zombie Shelter is a terminal-based survival management simulation set during a zombie apocalypse. The player manages a shelter, allocating limited resources and personnel while citizens consume supplies and periodic hordes attack the walls.

The console application is being designed to run an accelerated simulation while allowing the player to inspect the shelter, send scavenger squads, assign guards, change the simulation speed, and stop or exit the game.

## Objectives

The main objective is to keep the shelter operating for as long as possible.

- Balance food, water, medicine, and ammunition.
- Send scavenger squads to recover limited resources.
- Protect citizens through guard assignments and wall defenses.
- Respond to shortages, scavenger failures, and zombie attacks.
- Demonstrate safe handling of shared state in concurrent and asynchronous programs.
- Compare naive and synchronized implementations of common concurrency problems.

## Implemented Features

The repository currently contains a .NET solution scaffold:

- A `.NET 10` solution with separate domain and console projects.
- `ZombieShelter.Domain`, prepared for simulation logic without console dependencies.
- `ZombieShelter.Console`, the executable text application.
- Project documentation for requirements, architecture, and AI-assisted development.
- A basic console entry point that currently prints `Hello, World!`.

The following features are defined as planned work and are not fully implemented yet:

- Interactive text menu and live shelter dashboard.
- Scavenger expeditions and storage management.
- Citizen resource consumption and survival outcomes.
- Guard assignments and periodic zombie attacks.
- Real-time event logging and final statistics.
- Runtime selection of naive and safe concurrency scenarios.

## Planned Application Interface

The interface will use text only, ASCII characters, and no emoji. A typical dashboard could look like this:

```text
+--------------------------------------------------+
| DAY 12 / 30                  STATUS: SURVIVING   |
+--------------------------------------------------+
| Food       [##############------]  70/100        |
| Water      [########------------]  40/100        |
| Medicine   [###-----------------]  15/100        |
| Ammunition [##########----------]  50/100        |
+--------------------------------------------------+
| Living citizens: 18   Guards on duty: 3/5        |
+--------------------------------------------------+
| EVENT LOG                                        |
| [d12] Scavenger #2 returned with 12 food         |
| [d12] ATTACK! A horde reached the wall           |
| [d12] Defense successful, -25 ammunition         |
+--------------------------------------------------+
```

## Technologies

- C#
- .NET 10
- .NET console applications
- ASCII and text-only output
- GitHub
- AI-assisted development

## Concurrent, Asynchronous, and Parallel Programming

The planned domain design includes all three programming models:

- **Concurrent programming:** shared shelter state will be protected with locks or `Interlocked` operations. `SemaphoreSlim` will control access to limited resources such as storage, gate access, and the armory.
- **Asynchronous programming:** scavenger expeditions and accelerated simulation tasks will use `async` and `await`. Independent operations may use `Task.WhenAll`, bounded queues, cancellation, and timeout handling.
- **Parallel programming:** where workloads are independent, `Parallel.For` or `Parallel.ForEach` can be used to process tasks and compare parallel and sequential timing.
- **Reproducible execution:** scenarios should use an injectable random seed and clock to produce repeatable test runs.
- **State isolation:** the console project will consume domain snapshots instead of directly mutating shared domain state.

Three scenarios will demonstrate and explain synchronization problems:

1. **Race condition:** multiple scavenger squads update the same supplies concurrently.
2. **Deadlock:** squads compete for gate and armory resources while holding conflicting resources.
3. **Starvation:** repeated requests allow some teams or citizens to acquire limited resources more often than others.

Each scenario will offer naive and safe implementations so their behavior and synchronization techniques can be compared at runtime.

## Project Structure

```text
ZombieShelter/
├── src/
│   ├── ZombieShelter.Domain/       # Simulation model and domain logic
│   └── ZombieShelter.Console/      # Menu, input, and console rendering
├── docs/
│   ├── REQUIREMENTS.md             # Functional and non-functional requirements
│   └── ARCHITECTURE.md             # System structure and responsibilities
├── prompts/
│   └── 01-project-definition.md    # Original project definition
└── ZombieShelter.slnx               # .NET solution file
```

## Build and Run

### Prerequisites

- .NET 10 SDK
- PowerShell or another terminal
- Windows, Linux, or macOS

### Build the solution

From the repository root:

```powershell
dotnet build ZombieShelter.slnx
```

### Run the console application

```powershell
dotnet run --project src/ZombieShelter.Console
```

At the current scaffold stage, the application prints:

```text
Hello, World!
```

## Usage Example

A complete interactive session is planned to look similar to this:

```text
[1] Start simulation
[2] Stop simulation
[3] Shelter status
[4] Send scavenger squad
[5] Assign guards
[6] Change speed
[7] Final statistics
[0] Exit

Select an option: 1
Simulation started.

Select an option: 4
Scavenger squad sent. Estimated return: 3 game hours.

Select an option: 3
Living citizens: 18
Food: 70/100
Water: 40/100
Guards on duty: 3/5
```

## Documentation

- [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) - project goals and requirements
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) - repository structure and component responsibilities
- [`docs/AI_USAGE.md`](docs/AI_USAGE.md) - AI tools and models used during development
- [`prompts/01-project-definition.md`](prompts/01-project-definition.md) - original project definition
