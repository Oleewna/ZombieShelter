# Zombie Shelter

Zombie Shelter is a terminal-based management game set during a zombie apocalypse. The player keeps a shelter alive for as long as possible while supplies run low, guard posts remain understaffed, and hordes arrive at dangerous moments.

The simulation is designed to run automatically with accelerated time. The console menu allows the player to intervene, start or stop the simulation, inspect shelter status, send scavenger squads, assign guards, change speed, and view final statistics.

## Project status

The repository currently contains the initial project and documentation scaffold:

- The solution targets .NET 10 and contains two projects.
- `ZombieShelter.Domain` is the intended home for simulation and domain logic, with no console dependencies.
- `ZombieShelter.Console` is the intended executable project for the text menu and console rendering.
- Planning documents describe the requirements, architecture, and AI-assisted workflow.
- The application currently prints `Hello, World!`; the shelter simulation itself has not been implemented yet.

## Planned game mechanics

- **Scavenger squads** leave the shelter to search for food, water, medicine, and ammunition. Expeditions take time and can return empty-handed or fail to return.
- **Storage** has a limited capacity for each resource. A scavenger squad cannot unload resources beyond the available storage.
- **Citizens** consume food and water each day. Shortages cause suffering and, eventually, death.
- **Guards** rotate between wall posts, with fewer posts available than guards or zombies require.
- **Attacks** occur periodically. Their outcome depends on post coverage, guard readiness, and available ammunition.
- **Event log** records important shelter activity in real time.
- **Final statistics** summarize the shelter's survival run.

## Intended console experience

The interface is text-only, uses ASCII characters, and avoids emoji. The final design will include a bordered main menu, a live dashboard, colored supply bars, and an event log.

```text
+==================================================+
|           Z O M B I E   S H E L T E R            |
+==================================================+
|  [1] Start simulation                            |
|  [2] Stop simulation                             |
|  [3] Shelter status                              |
|  [4] Add scavenger / guard                       |
|  [5] Change speed                                |
|  [6] Final statistics                            |
|  [0] Exit                                        |
+==================================================+
```

The shelter dashboard will refresh while the simulation runs and show supplies, citizens, guards on duty, the current day, and recent events.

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
| [d12] ATTACK! A horde of 40 zombies reached wall |
| [d12] Defense successful, -25 ammunition         |
+--------------------------------------------------+
```

## Intended concurrent programming scenarios

The project is intended to exercise synchronization and concurrent state safely and reproducibly:

1. **Race condition:** Multiple scavenger squads update shared supplies concurrently.
2. **Deadlock:** Two squads block each other while waiting for gate and armory resources.
3. **Starvation:** Some citizens or teams repeatedly lose access to limited food or posts.

For each scenario, the design will support comparison between naive and safe implementations selected at runtime. The safe versions are intended to demonstrate techniques such as locks or `Interlocked` operations, `SemaphoreSlim`, bounded queues, ordered lock acquisition, and cancellation or timeout handling.

## Architecture

- `src/ZombieShelter.Console/` contains the executable application, menu, keyboard input, and console rendering.
- `src/ZombieShelter.Domain/` contains the simulation model and concurrency logic, without dependencies on console APIs.
- `docs/` contains project requirements and architecture documentation.
- `docs/AI_USAGE.md` records the AI tools and models used during development.
- `prompts/` contains reproducible project prompts.
- `ZombieShelter.slnx` is the .NET solution file.

The console project should communicate with a domain state snapshot rather than directly owning or rendering shared mutable state. This separation keeps the domain testable and prevents UI concerns from leaking into simulation logic.

## Technology

- C#
- .NET 10
- Console application
- ASCII and text-only output
- GitHub repository
- AI-assisted development

## Documentation

- [`docs/REQUIREMENTS.md`](docs/REQUIREMENTS.md) - project goals and functional/non-functional requirements
- [`docs/ARCHITECTURE.md`](docs/ARCHITECTURE.md) - repository structure and component responsibilities
- [`docs/AI_USAGE.md`](docs/AI_USAGE.md) - AI tools used by the project
- [`prompts/01-project-definition.md`](prompts/01-project-definition.md) - original project definition prompt

## Run

From the repository root:

```powershell
dotnet run --project src/ZombieShelter.Console
```

## Build

Build the entire solution:

```powershell
dotnet build ZombieShelter.slnx
```
