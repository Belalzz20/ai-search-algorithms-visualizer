# AI Search Algorithms Visualizer

## Overview

An interactive Python desktop application designed to demonstrate fundamental artificial intelligence search algorithms through custom graph construction, pathfinding, and graph visualization.

The application allows users to define nodes, weighted edges, heuristic values, and start and goal states through a graphical user interface.

## Implemented Algorithms

| Algorithm | Search Type |
|---|---|
| Breadth-First Search (BFS) | Uninformed Search |
| Depth-First Search (DFS) | Uninformed Search |
| Uniform Cost Search (UCS) | Uninformed Search |
| Greedy Best-First Search | Informed Search |
| A* Search | Informed Search |

## Key Features

- Interactive graphical user interface.
- Custom graph construction.
- Directed and weighted edges.
- Configurable heuristic values.
- Selection of start and goal nodes.
- Search path display.
- Graph visualization with edge-cost labels.
- Object-oriented implementation using the Strategy design pattern.

## Technologies Used

- Python
- Tkinter
- NetworkX
- Matplotlib
- Object-Oriented Programming
- Graph Search Algorithms

## Installation

Install the required dependencies:

```bash
pip install -r requirements.txt
```

## Running the Application

```bash
python mnn.py
```

## How It Works

1. Select a search algorithm.
2. Create graph nodes.
3. Assign heuristic values when using informed search algorithms.
4. Connect nodes and specify edge costs.
5. Enter the start and goal nodes.
6. Click Search to display the resulting path.
7. Click Visualize Graph to display the graph structure.

## Limitations

The application is an educational prototype. Priority queue tie handling and cost updates require further improvements to ensure reliable behavior across all graph configurations.

## Project Purpose

This project was developed to demonstrate classical artificial intelligence search strategies, graph-based problem-solving, and interactive Python application development.


## Application Preview

### Main Interface

![Main Interface](interface.png)

### Graph Visualization

![Graph Visualization](graph-visualization.png)
