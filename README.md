# Maze Solver & Pathfinding Visualizer

An interactive web application for visualizing maze generation and pathfinding algorithms. Built with React, TypeScript, and Vite.

## Features

### Maze Generation Algorithms
- **Binary Tree** - Creates mazes using a simple binary tree algorithm
- **Recursive Division** - Generates mazes using recursive division technique
- **Manual Drawing** - Draw your own walls by clicking and dragging

### Pathfinding Algorithms
- **Dijkstra's Algorithm** - Finds the shortest path using weighted edges
- **A* (A-Star)** - Heuristic-based search algorithm for optimal pathfinding
- **Breadth-First Search (BFS)** - Explores all nodes at the present depth before moving to the next level
- **Depth-First Search (DFS)** - Explores as far as possible along each branch before backtracking

### Additional Features
- **Speed Control** - Adjust visualization speed (Slow, Medium, Fast)
- **Interactive Grid** - Click and drag to create or remove walls
- **Visual Feedback** - Color-coded tiles showing:
  - Start position (Green)
  - End position (Red)
  - Walls (Gray)
  - Traversed nodes (Cyan)
  - Final path (Bright Green)

## Getting Started

### Prerequisites
- Node.js (v18 or higher recommended)
- npm or yarn

### Installation

1. Clone the repository:
```bash
git clone <your-repo-url>
cd maze-solver/MazeSolver
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:5173`

### Building for Production

```bash
npm run build
```

The production build will be in the `dist` directory.

## Project Structure

```
src/
├── components/          # React components (Grid, Nav, Tile, etc.)
├── context/             # React context providers
├── hooks/               # Custom React hooks
├── lib/
│   └── algorithm/
│       ├── maze/        # Maze generation algorithms
│       └── PathFinding/ # Pathfinding algorithms
└── utils/               # Utility functions and constants
```

## Technologies Used

- **React 19** - UI library
- **TypeScript** - Type safety
- **Vite** - Build tool and dev server
- **Tailwind CSS** - Styling
- **React Icons** - Icon library

## Scripts

- `npm run dev` - Start development server
- `npm run build` - Build for production
- `npm run lint` - Run ESLint
- `npm run preview` - Preview production build

## License

This project is open source and available under the MIT License.
