# React To-Do List - API Documentation

## Project Overview

A simple, interactive React To-Do List application that allows users to add and view tasks. Built with React 19 and modern JavaScript features.

## Table of Contents

- [Installation & Setup](#installation--setup)
- [Project Structure](#project-structure)
- [Components](#components)
- [APIs & Functions](#apis--functions)
- [Styling](#styling)
- [Usage Examples](#usage-examples)
- [Development](#development)

## Installation & Setup

### Prerequisites
- Node.js (version 14 or higher)
- npm or yarn package manager

### Installation
```bash
npm install
```

### Running the Application
```bash
npm start
```

### Building for Production
```bash
npm build
```

### Running Tests
```bash
npm test
```

## Project Structure

```
/workspace/
├── App1.js          # Main application component
├── index.js         # Application entry point
├── style.css        # CSS styles (calculator-themed, but unused)
├── package.json     # Project configuration and dependencies
└── README.md        # This documentation
```

## Components

### App Component

**File:** `App1.js`  
**Type:** React Functional Component  
**Export:** Default export (though not explicitly exported in current code)

#### Description
The main application component that renders a complete to-do list interface with input field, add button, and task list.

#### Props
This component accepts no props.

#### State Variables

| Variable | Type | Initial Value | Description |
|----------|------|---------------|-------------|
| `tasks` | `Array<string>` | `[]` | Array of task strings |
| `input` | `string` | `""` | Current input field value |

#### Methods

##### `addTask()`
- **Type:** `() => void`
- **Description:** Adds a new task to the tasks array if input is not empty
- **Behavior:** 
  - Validates input is not empty or whitespace-only
  - Adds trimmed input to tasks array
  - Clears input field after adding

#### JSX Structure
```jsx
<div> {/* Main container */}
  <h1>React To-Do List</h1>
  <div> {/* Input section */}
    <input /> {/* Task input field */}
    <button>Add Task</button>
  </div>
  <ul> {/* Task list */}
    {tasks.map(...)} {/* Rendered tasks */}
  </ul>
</div>
```

#### Example Usage
```jsx
import App from './App1';

function MyApp() {
  return <App />;
}
```

### Root Application Setup

**File:** `index.js`  
**Type:** Application bootstrapper

#### Description
Entry point that renders the App component into the DOM using React 18+ createRoot API.

#### Dependencies
- `react` - Core React library
- `react-dom/client` - React DOM client for rendering

#### Code Structure
```jsx
import { StrictMode } from "react";
import { createRoot } from "react-dom/client";
import App from "./App1";

const rootElement = document.getElementById("root");
const root = createRoot(rootElement);

root.render(
  <StrictMode>
    <App />
  </StrictMode>
);
```

## APIs & Functions

### Public Functions

#### `addTask()`
**Scope:** App component method  
**Signature:** `() => void`

**Description:** Handles adding new tasks to the to-do list.

**Algorithm:**
1. Check if input value is not empty after trimming whitespace
2. If valid, spread existing tasks and append new task
3. Clear input field
4. Update tasks state

**Example:**
```javascript
// Internal usage within App component
const addTask = () => {
  if (input.trim()) {
    setTasks([...tasks, input]);
    setInput("");
  }
};
```

### State Management APIs

#### `useState` Hooks

##### Tasks State
```javascript
const [tasks, setTasks] = useState([]);
```
- **Initial Value:** Empty array `[]`
- **Type:** `Array<string>`
- **Setter:** `setTasks`
- **Purpose:** Manages the list of to-do items

##### Input State
```javascript
const [input, setInput] = useState("");
```
- **Initial Value:** Empty string `""`
- **Type:** `string`
- **Setter:** `setInput`
- **Purpose:** Manages the current input field value

## Styling

### CSS Classes and Styles

**File:** `style.css`

**Note:** The current CSS is calculator-themed and doesn't match the to-do list component. The App component uses inline styles instead.

#### Inline Styles Used in App Component

##### Main Container
```css
{
  margin: "50px",
  fontFamily: "Arial, sans-serif"
}
```

##### Input Field
```css
{
  padding: "8px",
  marginRight: "10px",
  fontSize: "16px"
}
```

##### Add Button
```css
{
  padding: "8px 12px",
  fontSize: "16px"
}
```

##### Task List
```css
{
  marginTop: "20px",
  fontSize: "18px"
}
```

##### List Items
```css
{
  margin: "10px 0"
}
```

### Available CSS Classes (Unused)

The `style.css` file contains calculator-themed styles that aren't currently used:

- `.calculator` - Main calculator container
- `.screen` - Display screen area
- `.buttons` - Button grid layout
- `.clear` - Clear button styling
- Responsive breakpoints for mobile devices

## Usage Examples

### Basic Implementation

```jsx
import React from 'react';
import ReactDOM from 'react-dom/client';
import App from './App1';

// Render the to-do app
const root = ReactDOM.createRoot(document.getElementById('root'));
root.render(<App />);
```

### Integration Example

```jsx
import React from 'react';
import App from './App1';

function Dashboard() {
  return (
    <div>
      <h1>My Dashboard</h1>
      <App /> {/* Embed the to-do list */}
    </div>
  );
}
```

### Customization Example

To customize the component, you would need to modify the inline styles or extract them to CSS classes:

```jsx
// Modified version with custom styling
function CustomApp() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState("");

  const addTask = () => {
    if (input.trim()) {
      setTasks([...tasks, input]);
      setInput("");
    }
  };

  return (
    <div className="todo-container">
      <h1 className="todo-title">My Custom To-Do List</h1>
      <div className="input-section">
        <input
          type="text"
          value={input}
          placeholder="Enter a task"
          onChange={(e) => setInput(e.target.value)}
          className="task-input"
        />
        <button onClick={addTask} className="add-button">
          Add Task
        </button>
      </div>
      <ul className="task-list">
        {tasks.map((task, index) => (
          <li key={index} className="task-item">
            {task}
          </li>
        ))}
      </ul>
    </div>
  );
}
```

## Development

### Scripts Available

| Script | Command | Description |
|--------|---------|-------------|
| Start | `npm start` | Runs development server |
| Build | `npm build` | Creates production build |
| Test | `npm test` | Runs test suite |
| Eject | `npm eject` | Ejects from Create React App |

### Dependencies

#### Production Dependencies
- `react`: ^19.0.0 - Core React library
- `react-dom`: ^19.0.0 - React DOM rendering
- `react-scripts`: ^5.0.0 - Create React App scripts

#### Development Dependencies
- `@types/react`: 19.0.0 - TypeScript types for React
- `@types/react-dom`: 19.0.0 - TypeScript types for React DOM
- `loader-utils`: 3.2.1 - Webpack loader utilities
- `typescript`: 5.7.2 - TypeScript compiler

### Browser Support

Supports modern browsers based on browserslist configuration:
- Coverage: >0.2% market share
- Excludes: Dead browsers, IE <= 11, Opera Mini

### Known Issues & Limitations

1. **Export Issue:** The App component is not explicitly exported from `App1.js`
2. **Styling Mismatch:** `style.css` contains calculator styles but the app uses inline styles
3. **No Task Deletion:** Users cannot remove or edit tasks once added
4. **No Persistence:** Tasks are lost on page refresh
5. **Duplicate Rendering:** App is rendered both in `index.js` and at the end of `App1.js`

### Suggested Improvements

1. Add proper export statement to `App1.js`
2. Implement task deletion and editing functionality
3. Add local storage persistence
4. Create proper CSS classes instead of inline styles
5. Add input validation and error handling
6. Implement task completion toggling
7. Add task filtering (all, active, completed)

## API Reference Summary

### Components
- **App**: Main to-do list component with task management functionality

### Functions
- **addTask()**: Adds new tasks to the list with validation

### State Variables
- **tasks**: Array of task strings
- **input**: Current input field value

### Event Handlers
- **onChange**: Updates input state on text field changes
- **onClick**: Triggers task addition on button click

### Styling
- Inline styles for layout and typography
- Calculator-themed CSS classes available but unused