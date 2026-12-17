# Prompt 01 - Project definition

I want to develop a Console application in C# with .NET 10 with concurrent, asynchronous and parallel programming.

The project is called ZombieShelter. It is a console-based management simulation set during a zombie apocalypse. The player runs a shelter and has to keep it alive as long as possible, while supplies run out, guards are never enough and hordes arrive at the worst moments. The simulation runs on its own with accelerated time, and from a text menu the player can intervene at any time: send out new scavenger squads, assign more guards, check the shelter status or change the speed.

## What the system should manage

- Scavenger squads: they leave the shelter to look for food, water, medicine and ammunition. They do not always come back, and not always with full hands.
- Storage: limited capacity for each resource. When it is full, returning squads must wait.
- Citizens: every day they consume food and water. If those are missing, they suffer and may die.
- Guards: they take turns on the wall posts, which are fewer than needed.
- Attacks: every so often a horde arrives. The outcome depends on how many posts are covered and how much ammunition is left.
- Event log: it reports what happens in the shelter in real time.
- Final statistics screen.

## Constraints

- C#, .NET 10, Console application, text menu and text output only.
- Solution with two projects: ZombieShelter.Domain (logic, no Console dependencies) and ZombieShelter.Console (menu and rendering).
- The project must cover at least three of these areas, in a way that is coherent with the problem: concurrency (Thread/Task, lock, Interlocked), asynchronous programming (async/await, Task.WhenAll, error handling), producers and consumers (bounded queues/buffers), synchronization on limited resources (SemaphoreSlim, mutual exclusion, deadlock prevention). Parallel programming (Parallel.For/ForEach, sequential vs parallel timing) is optional.

## Console output

The output is text only, ASCII, no emoji, but meant to be pleasant to look at: boxes, status bars and colors. The main screen is a dashboard that refreshes while the simulation runs (supplies as colored bars, living citizens, guards on duty, last events at the bottom), plus a text menu to intervene at any time. The detailed layout will be defined in a later prompt; for now I only need the architecture to account for it (for example: a single component that writes to the console, and a domain layer that exposes its state without depending on the UI).

## Problems I want to provoke on purpose and then solve

1. Race condition: two squads update the supplies at the same time and the numbers do not add up.
2. Deadlock: two squads block each other, one holding the gate key and the other holding the armory key.
3. Starvation: food runs out too fast and some citizens are left without.

My idea is to have a "naive" version (with the bug) and a "safe" version
(fixed) for each problem, selectable at runtime, so that I can show and
measure the difference.

## What I need from you

Before writing any code:

1. Analyze the problem and tell me if anything in the description is unclear  or contradictory.
2. List the functional requirements.
3. List the non-functional requirements.
4. Propose an architecture (components, responsibilities, how they communicate).
5. Identify the concurrency problems for each component: shared state, race conditions, blocking points.
6. Identify possible deadlocks and starvation scenarios, and how the safe versions could avoid them.
7. Suggest which synchronization primitive fits each case and why.
8. Point out design choices that would make the simulation reproducible and testable (for example a seed for randomness and an injectable clock).
9. Ask me any question you need before going further.

For now do not write code. I want to discuss the solution first.