# CSS Reference Guide

## Overview

This document provides comprehensive documentation for all CSS classes and styles available in the React To-Do List application. Note that the application currently uses inline styles for the to-do functionality, while `style.css` contains calculator-themed styles that are not currently used.

## File Structure

- `style.css` - Calculator-themed CSS classes (unused)
- Inline styles in `App1.js` - Currently used styles for to-do list

## Calculator CSS Classes (Available but Unused)

### Layout Classes

#### `.calculator`
**Purpose:** Main container for calculator interface  
**Usage:** `<div className="calculator">`

```css
.calculator {
  background-color: rgba(0, 0, 0, 0.7);
  padding: 30px;
  border-radius: 15px;
  box-shadow: 0 4px 15px rgba(0, 0, 0, 0.4);
  width: 360px;
  display: flex;
  flex-direction: column;
  align-items: center;
}
```

**Properties:**
- Semi-transparent black background
- 30px padding on all sides
- 15px border radius for rounded corners
- Drop shadow effect
- Fixed width of 360px
- Flexbox column layout
- Center-aligned items

#### `.screen`
**Purpose:** Display area for calculator screen  
**Usage:** `<div className="screen">`

```css
.screen {
  width: 100%;
  margin-bottom: 20px;
}
```

**Properties:**
- Full width of parent container
- 20px bottom margin

#### `.buttons`
**Purpose:** Grid container for calculator buttons  
**Usage:** `<div className="buttons">`

```css
.buttons {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 10px;
  width: 100%;
}
```

**Properties:**
- CSS Grid layout
- 4 equal columns
- 10px gap between items
- Full width of parent

### Element Styles

#### `input`
**Purpose:** Styling for input fields  
**Scope:** Global element selector

```css
input {
  width: 100%;
  padding: 20px;
  font-size: 36px;
  text-align: right;
  border: none;
  background-color: #fff;
  color: #333;
  border-radius: 10px;
  box-sizing: border-box;
}
```

**Properties:**
- Full width with border-box sizing
- 20px padding
- Large 36px font size
- Right-aligned text
- No border
- White background with dark gray text
- 10px border radius

#### `button`
**Purpose:** Base styling for all buttons  
**Scope:** Global element selector

```css
button {
  padding: 20px;
  font-size: 24px;
  border: none;
  background-color: #4CAF50;
  color: white;
  cursor: pointer;
  border-radius: 10px;
  transition: background-color 0.3s ease, transform 0.2s ease;
}
```

**Properties:**
- 20px padding
- 24px font size
- No border
- Green background (#4CAF50)
- White text
- Pointer cursor
- 10px border radius
- Smooth transitions for hover/active states

**Hover State:**
```css
button:hover {
  background-color: #45a049;
}
```

**Active State:**
```css
button:active {
  transform: scale(0.95);
}
```

### Specialized Classes

#### `.clear`
**Purpose:** Special styling for clear button  
**Usage:** `<button className="clear">`

```css
.clear {
  grid-column: span 4;
  background-color: #e74c3c;
  color: white;
  font-size: 20px;
  transition: background-color 0.3s ease, transform 0.2s ease;
}
```

**Properties:**
- Spans all 4 grid columns
- Red background (#e74c3c)
- White text
- Smaller 20px font size
- Smooth transitions

**Hover State:**
```css
.clear:hover {
  background-color: #c0392b;
}
```

**Active State:**
```css
.clear:active {
  transform: scale(0.95);
}
```

### Global Styles

#### `body`
**Purpose:** Base body styling with gradient background

```css
body {
  font-family: 'Arial', sans-serif;
  display: flex;
  justify-content: center;
  align-items: center;
  min-height: 100vh;
  margin: 0;
  background: linear-gradient(to right, #2193b0, #6dd5ed);
  color: #fff;
}
```

**Properties:**
- Arial font family
- Flexbox centering (horizontal and vertical)
- Full viewport height minimum
- No margin
- Blue gradient background
- White text color

## Responsive Design

### Mobile Breakpoint
**Media Query:** `@media (max-width: 480px)`

#### Calculator Responsive Adjustments
```css
@media (max-width: 480px) {
  .calculator {
    width: 100%;
    padding: 20px;
  }

  input {
    font-size: 28px;
    padding: 15px;
  }

  button {
    font-size: 20px;
    padding: 15px;
  }
}
```

**Changes for Mobile:**
- Calculator takes full width
- Reduced padding (20px instead of 30px)
- Smaller input font size (28px instead of 36px)
- Reduced input padding (15px instead of 20px)
- Smaller button font size (20px instead of 24px)
- Reduced button padding (15px instead of 20px)

## Current Inline Styles (Actually Used)

### Todo App Container
```javascript
{
  margin: "50px",
  fontFamily: "Arial, sans-serif"
}
```

### Input Field
```javascript
{
  padding: "8px",
  marginRight: "10px",
  fontSize: "16px"
}
```

### Add Task Button
```javascript
{
  padding: "8px 12px",
  fontSize: "16px"
}
```

### Task List
```javascript
{
  marginTop: "20px",
  fontSize: "18px"
}
```

### Task List Items
```javascript
{
  margin: "10px 0"
}
```

## CSS Custom Properties (Recommendations)

To improve maintainability, consider converting inline styles to CSS custom properties:

```css
:root {
  /* Colors */
  --primary-color: #4CAF50;
  --primary-hover: #45a049;
  --danger-color: #e74c3c;
  --danger-hover: #c0392b;
  --background-gradient: linear-gradient(to right, #2193b0, #6dd5ed);
  --text-color: #fff;
  --text-dark: #333;
  --bg-white: #fff;
  --bg-overlay: rgba(0, 0, 0, 0.7);

  /* Spacing */
  --spacing-xs: 8px;
  --spacing-sm: 10px;
  --spacing-md: 15px;
  --spacing-lg: 20px;
  --spacing-xl: 30px;
  --spacing-xxl: 50px;

  /* Typography */
  --font-family: 'Arial', sans-serif;
  --font-size-sm: 16px;
  --font-size-md: 18px;
  --font-size-lg: 20px;
  --font-size-xl: 24px;
  --font-size-xxl: 28px;
  --font-size-xxxl: 36px;

  /* Border Radius */
  --radius-sm: 3px;
  --radius-md: 10px;
  --radius-lg: 15px;

  /* Transitions */
  --transition-fast: 0.2s ease;
  --transition-normal: 0.3s ease;

  /* Shadows */
  --shadow-default: 0 4px 15px rgba(0, 0, 0, 0.4);
}
```

## Suggested CSS Classes for Todo App

Based on the current inline styles, here are recommended CSS classes:

```css
/* Todo App Specific Styles */
.todo-app {
  margin: var(--spacing-xxl);
  font-family: var(--font-family);
}

.todo-title {
  color: var(--text-dark);
  margin-bottom: var(--spacing-lg);
}

.todo-input-section {
  display: flex;
  align-items: center;
  margin-bottom: var(--spacing-lg);
}

.todo-input {
  padding: var(--spacing-xs);
  margin-right: var(--spacing-sm);
  font-size: var(--font-size-sm);
  border: 1px solid #ddd;
  border-radius: var(--radius-sm);
  flex: 1;
}

.todo-button {
  padding: var(--spacing-xs) 12px;
  font-size: var(--font-size-sm);
  background-color: var(--primary-color);
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  transition: background-color var(--transition-normal);
}

.todo-button:hover {
  background-color: var(--primary-hover);
}

.todo-list {
  margin-top: var(--spacing-lg);
  font-size: var(--font-size-md);
  list-style: none;
  padding: 0;
}

.todo-item {
  margin: var(--spacing-sm) 0;
  padding: var(--spacing-sm);
  background-color: #f9f9f9;
  border-radius: var(--radius-sm);
  border-left: 3px solid var(--primary-color);
}

/* Enhanced Todo Item with Actions */
.todo-item-enhanced {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: var(--spacing-sm);
  margin: var(--spacing-sm) 0;
  background-color: #f9f9f9;
  border-radius: var(--radius-sm);
  border-left: 3px solid var(--primary-color);
  transition: background-color var(--transition-normal);
}

.todo-item-enhanced:hover {
  background-color: #f0f0f0;
}

.todo-item-completed {
  text-decoration: line-through;
  opacity: 0.6;
  border-left-color: #ccc;
}

.todo-actions {
  display: flex;
  gap: var(--spacing-xs);
}

.todo-delete-btn {
  padding: 2px 6px;
  background-color: var(--danger-color);
  color: white;
  border: none;
  border-radius: var(--radius-sm);
  cursor: pointer;
  font-size: 12px;
  transition: background-color var(--transition-normal);
}

.todo-delete-btn:hover {
  background-color: var(--danger-hover);
}

.todo-checkbox {
  margin-right: var(--spacing-sm);
}

.todo-text {
  flex: 1;
  margin-right: var(--spacing-sm);
}
```

## Usage Examples

### Converting Inline Styles to CSS Classes

**Before (Inline Styles):**
```jsx
<div style={{ margin: "50px", fontFamily: "Arial, sans-serif" }}>
  <h1>React To-Do List</h1>
  <input
    type="text"
    style={{ padding: "8px", marginRight: "10px", fontSize: "16px" }}
    placeholder="Enter a task"
  />
  <button style={{ padding: "8px 12px", fontSize: "16px" }}>
    Add Task
  </button>
  <ul style={{ marginTop: "20px", fontSize: "18px" }}>
    <li style={{ margin: "10px 0" }}>Sample Task</li>
  </ul>
</div>
```

**After (CSS Classes):**
```jsx
<div className="todo-app">
  <h1 className="todo-title">React To-Do List</h1>
  <div className="todo-input-section">
    <input
      type="text"
      className="todo-input"
      placeholder="Enter a task"
    />
    <button className="todo-button">Add Task</button>
  </div>
  <ul className="todo-list">
    <li className="todo-item">Sample Task</li>
  </ul>
</div>
```

### Using Calculator Classes

If you wanted to create a calculator component using the existing CSS:

```jsx
<div className="calculator">
  <div className="screen">
    <input type="text" value="0" readOnly />
  </div>
  <div className="buttons">
    <button className="clear">Clear</button>
    <button>7</button>
    <button>8</button>
    <button>9</button>
    <button>/</button>
    {/* more buttons... */}
  </div>
</div>
```

## Best Practices

### 1. Use CSS Classes Instead of Inline Styles
- Better maintainability
- Easier theming
- Better performance
- Separation of concerns

### 2. Utilize CSS Custom Properties
- Easy theme switching
- Consistent spacing/colors
- Single source of truth for design tokens

### 3. Follow BEM Methodology
```css
/* Block */
.todo-app { }

/* Element */
.todo-app__input { }
.todo-app__button { }
.todo-app__list { }

/* Modifier */
.todo-app__button--primary { }
.todo-app__item--completed { }
```

### 4. Use Semantic Class Names
- `.todo-input` not `.green-border`
- `.todo-completed` not `.strikethrough`
- `.todo-primary-btn` not `.big-button`

### 5. Mobile-First Responsive Design
```css
/* Mobile first */
.todo-app {
  padding: 10px;
}

/* Desktop */
@media (min-width: 768px) {
  .todo-app {
    padding: 50px;
  }
}
```

This CSS reference provides comprehensive documentation for all available styles and recommendations for improving the current implementation.