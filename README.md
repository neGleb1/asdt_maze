# asdt_maze
Advanced software development course exercise 2

## Description
A C++ program that simulates multiple rats navigating through a maze using either pthreads or processes.
The program demonstrates concurrent programming concepts with shared memory and synchronization.

## Compilation
```bash
g++ -w -pthread -o maze maze.cpp
```

## Default: thread mode with 2 rats
```bash
./maze
```

## Thread mode with 3 rats
```bash
./maze 3
```

## Thread mode with 2 rats
```bash
./maze säikeet
```

## Process mode with 2 rats
```bash
./maze prosessit
```

## Process mode with 4 rats
```bash
./maze prosessit 4
```

## Assignments
First 8 assignments complete:
1. Create multiple child processes (rats) that navigate the maze independently.
Parent process waits for all rats to reach the exit.

2. Create multiple threads (rats) that navigate the maze independently.
Main thread waits for all rats to complete.

3. Implement shared memory between processes for a rat position map (2D array) that stays consistently updated with exclusive write access.

4. Implement shared position map between threads that stays consistently updated with exclusive access.

5. Implement suspend functionality to capture frozen maze states by periodically freezing child processes and saving position snapshots to file.

6. Implement thread suspend functionality (without signals) where main thread acts like parent process from Assignment 5.

7. Implement bounded buffer (ring buffer) between processes - parent as producer writing messages to rats (consumers).

8. Implement bounded buffer between threads - similar to Assignment 7 but using threads.

