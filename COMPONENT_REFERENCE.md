# Component Reference Guide

## App Component

### Overview
The `App` component is the main functional component that provides a complete to-do list interface. It manages task state and provides functionality to add new tasks.

### Import Statement
```javascript
import App from './App1';
```

### Component Signature
```typescript
function App(): JSX.Element
```

### Props
This component does not accept any props.

### State Management

#### State Variables

```javascript
const [tasks, setTasks] = useState<string[]>([]);
const [input, setInput] = useState<string>("");
```

| State | Type | Default | Description |
|-------|------|---------|-------------|
| `tasks` | `string[]` | `[]` | Array containing all todo items |
| `input` | `string` | `""` | Current value of the input field |

### Methods

#### `addTask()`

**Signature:**
```javascript
const addTask = (): void => {
  if (input.trim()) {
    setTasks([...tasks, input]);
    setInput("");
  }
};
```

**Description:** Validates and adds a new task to the tasks array.

**Logic Flow:**
1. Trim whitespace from input value
2. Check if trimmed input is not empty
3. If valid, append input to tasks array using spread operator
4. Clear input field by setting to empty string
5. React automatically re-renders component with updated state

**Usage Example:**
```javascript
// Triggered by button click
<button onClick={addTask}>Add Task</button>
```

### Event Handlers

#### Input Change Handler
```javascript
onChange={(e) => setInput(e.target.value)}
```

**Description:** Updates the input state whenever the user types in the text field.

**Parameters:**
- `e: React.ChangeEvent<HTMLInputElement>` - The change event object

### JSX Structure

```jsx
<div style={{ margin: "50px", fontFamily: "Arial, sans-serif" }}>
  <h1>React To-Do List</h1>
  <div>
    <input
      type="text"
      value={input}
      placeholder="Enter a task"
      onChange={(e) => setInput(e.target.value)}
      style={{ padding: "8px", marginRight: "10px", fontSize: "16px" }}
    />
    <button 
      onClick={addTask} 
      style={{ padding: "8px 12px", fontSize: "16px" }}
    >
      Add Task
    </button>
  </div>
  <ul style={{ marginTop: "20px", fontSize: "18px" }}>
    {tasks.map((task, index) => (
      <li key={index} style={{ margin: "10px 0" }}>
        {task}
      </li>
    ))}
  </ul>
</div>
```

### Styling Properties

#### Container Styles
```javascript
{
  margin: "50px",
  fontFamily: "Arial, sans-serif"
}
```

#### Input Field Styles
```javascript
{
  padding: "8px",
  marginRight: "10px", 
  fontSize: "16px"
}
```

#### Button Styles
```javascript
{
  padding: "8px 12px",
  fontSize: "16px"
}
```

#### List Styles
```javascript
// Unordered list
{
  marginTop: "20px",
  fontSize: "18px"
}

// List items
{
  margin: "10px 0"
}
```

### Usage Examples

#### Basic Usage
```jsx
import React from 'react';
import App from './App1';

function TodoApp() {
  return <App />;
}
```

#### Wrapped in Container
```jsx
import React from 'react';
import App from './App1';

function Dashboard() {
  return (
    <div className="dashboard">
      <header>
        <h1>My Dashboard</h1>
      </header>
      <main>
        <App />
      </main>
    </div>
  );
}
```

#### Multiple Instances
```jsx
import React from 'react';
import App from './App1';

function MultiTodoApp() {
  return (
    <div style={{ display: 'flex', gap: '20px' }}>
      <div>
        <h2>Personal Tasks</h2>
        <App />
      </div>
      <div>
        <h2>Work Tasks</h2>
        <App />
      </div>
    </div>
  );
}
```

### Accessibility Considerations

#### Current Accessibility Features
- Semantic HTML elements (`<h1>`, `<ul>`, `<li>`)
- Form controls with appropriate types
- Placeholder text for guidance

#### Missing Accessibility Features
- No ARIA labels
- No keyboard navigation support
- No screen reader announcements for task additions
- No focus management

#### Accessibility Improvements
```jsx
// Enhanced version with accessibility
<div style={{ margin: "50px", fontFamily: "Arial, sans-serif" }}>
  <h1 id="todo-title">React To-Do List</h1>
  <div role="form" aria-labelledby="todo-title">
    <label htmlFor="task-input" className="sr-only">
      Enter a new task
    </label>
    <input
      id="task-input"
      type="text"
      value={input}
      placeholder="Enter a task"
      onChange={(e) => setInput(e.target.value)}
      onKeyPress={(e) => e.key === 'Enter' && addTask()}
      aria-describedby="task-help"
      style={{ padding: "8px", marginRight: "10px", fontSize: "16px" }}
    />
    <span id="task-help" className="sr-only">
      Press Enter or click Add Task button to add item
    </span>
    <button 
      onClick={addTask}
      aria-label={`Add task: ${input}`}
      disabled={!input.trim()}
      style={{ padding: "8px 12px", fontSize: "16px" }}
    >
      Add Task
    </button>
  </div>
  <ul 
    style={{ marginTop: "20px", fontSize: "18px" }}
    aria-live="polite"
    aria-label={`Task list with ${tasks.length} items`}
  >
    {tasks.map((task, index) => (
      <li key={index} style={{ margin: "10px 0" }}>
        {task}
      </li>
    ))}
  </ul>
</div>
```

### Performance Considerations

#### Current Performance Characteristics
- **Re-renders:** Component re-renders on every input change and task addition
- **Key Usage:** Uses array index as key (not ideal for dynamic lists)
- **Memory:** Minimal memory usage for small task lists

#### Performance Optimizations
```jsx
import React, { useState, useCallback, useMemo } from 'react';

function OptimizedApp() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState("");

  // Memoize the add task function
  const addTask = useCallback(() => {
    if (input.trim()) {
      setTasks(prevTasks => [...prevTasks, input]);
      setInput("");
    }
  }, [input]);

  // Memoize input change handler
  const handleInputChange = useCallback((e) => {
    setInput(e.target.value);
  }, []);

  // Memoize task list rendering
  const taskList = useMemo(() => 
    tasks.map((task, index) => (
      <li key={`task-${index}-${task}`} style={{ margin: "10px 0" }}>
        {task}
      </li>
    )), [tasks]
  );

  return (
    <div style={{ margin: "50px", fontFamily: "Arial, sans-serif" }}>
      <h1>React To-Do List</h1>
      <div>
        <input
          type="text"
          value={input}
          placeholder="Enter a task"
          onChange={handleInputChange}
          style={{ padding: "8px", marginRight: "10px", fontSize: "16px" }}
        />
        <button onClick={addTask} style={{ padding: "8px 12px", fontSize: "16px" }}>
          Add Task
        </button>
      </div>
      <ul style={{ marginTop: "20px", fontSize: "18px" }}>
        {taskList}
      </ul>
    </div>
  );
}
```

### Testing Examples

#### Unit Test Structure
```javascript
import { render, screen, fireEvent } from '@testing-library/react';
import App from './App1';

describe('App Component', () => {
  test('renders todo list heading', () => {
    render(<App />);
    expect(screen.getByText('React To-Do List')).toBeInTheDocument();
  });

  test('adds task when button is clicked', () => {
    render(<App />);
    const input = screen.getByPlaceholderText('Enter a task');
    const button = screen.getByText('Add Task');
    
    fireEvent.change(input, { target: { value: 'Test task' } });
    fireEvent.click(button);
    
    expect(screen.getByText('Test task')).toBeInTheDocument();
  });

  test('clears input after adding task', () => {
    render(<App />);
    const input = screen.getByPlaceholderText('Enter a task');
    const button = screen.getByText('Add Task');
    
    fireEvent.change(input, { target: { value: 'Test task' } });
    fireEvent.click(button);
    
    expect(input.value).toBe('');
  });

  test('does not add empty tasks', () => {
    render(<App />);
    const input = screen.getByPlaceholderText('Enter a task');
    const button = screen.getByText('Add Task');
    
    fireEvent.change(input, { target: { value: '   ' } });
    fireEvent.click(button);
    
    expect(screen.queryByText('   ')).not.toBeInTheDocument();
  });
});
```

### Extension Examples

#### Enhanced Todo with Delete Functionality
```jsx
function EnhancedApp() {
  const [tasks, setTasks] = useState([]);
  const [input, setInput] = useState("");

  const addTask = () => {
    if (input.trim()) {
      setTasks([...tasks, { id: Date.now(), text: input, completed: false }]);
      setInput("");
    }
  };

  const deleteTask = (id) => {
    setTasks(tasks.filter(task => task.id !== id));
  };

  const toggleTask = (id) => {
    setTasks(tasks.map(task => 
      task.id === id ? { ...task, completed: !task.completed } : task
    ));
  };

  return (
    <div style={{ margin: "50px", fontFamily: "Arial, sans-serif" }}>
      <h1>Enhanced To-Do List</h1>
      <div>
        <input
          type="text"
          value={input}
          placeholder="Enter a task"
          onChange={(e) => setInput(e.target.value)}
          style={{ padding: "8px", marginRight: "10px", fontSize: "16px" }}
        />
        <button onClick={addTask} style={{ padding: "8px 12px", fontSize: "16px" }}>
          Add Task
        </button>
      </div>
      <ul style={{ marginTop: "20px", fontSize: "18px" }}>
        {tasks.map((task) => (
          <li key={task.id} style={{ 
            margin: "10px 0", 
            display: "flex", 
            alignItems: "center",
            textDecoration: task.completed ? "line-through" : "none"
          }}>
            <input 
              type="checkbox" 
              checked={task.completed}
              onChange={() => toggleTask(task.id)}
              style={{ marginRight: "10px" }}
            />
            <span style={{ flex: 1 }}>{task.text}</span>
            <button 
              onClick={() => deleteTask(task.id)}
              style={{ 
                marginLeft: "10px", 
                padding: "2px 6px", 
                backgroundColor: "#ff4444",
                color: "white",
                border: "none",
                borderRadius: "3px"
              }}
            >
              Delete
            </button>
          </li>
        ))}
      </ul>
    </div>
  );
}
```

### Common Issues and Solutions

#### Issue: Tasks disappear on page refresh
**Solution:** Implement localStorage persistence
```javascript
const [tasks, setTasks] = useState(() => {
  const saved = localStorage.getItem('tasks');
  return saved ? JSON.parse(saved) : [];
});

useEffect(() => {
  localStorage.setItem('tasks', JSON.stringify(tasks));
}, [tasks]);
```

#### Issue: Duplicate tasks can be added
**Solution:** Add duplicate validation
```javascript
const addTask = () => {
  if (input.trim() && !tasks.includes(input.trim())) {
    setTasks([...tasks, input.trim()]);
    setInput("");
  }
};
```

#### Issue: Poor performance with many tasks
**Solution:** Implement virtualization for large lists
```javascript
import { FixedSizeList as List } from 'react-window';

const TaskItem = ({ index, style }) => (
  <div style={style}>
    <li style={{ margin: "10px 0" }}>
      {tasks[index]}
    </li>
  </div>
);

// In render:
<List
  height={200}
  itemCount={tasks.length}
  itemSize={35}
>
  {TaskItem}
</List>
```