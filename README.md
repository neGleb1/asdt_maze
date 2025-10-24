# asdt_maze
Advanced software development course exercise 2

## Description
All assignments are done.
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

