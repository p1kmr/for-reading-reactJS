# React Machine Coding Interview Preparation Guide 🚀

> **For Future You:** This guide covers 8 essential React machine coding questions divided into 3 phases. Start with Phase 1, master it, then move to Phase 2. Each question has detailed explanations, common mistakes, and quick recall tips. Take your time and practice each one multiple times!

---

## 📋 Table of Contents

- [How to Use This Guide](#how-to-use-this-guide)
- [Quick Revision Checklist](#quick-revision-checklist)
- **Phase 1: Basic (Start Here!)**
  - [Q1: Counter App](#q1-counter-app)
  - [Q2: Todo List](#q2-todo-list)
  - [Q3: Accordion Component](#q3-accordion-component)
- **Phase 2: Intermediate**
  - [Q4: Search Filter with Debounce](#q4-search-filter-with-debounce)
  - [Q5: Pagination Component](#q5-pagination-component)
  - [Q6: Modal/Popup Component](#q6-modalpopup-component)
- **Phase 3: Advanced**
  - [Q7: Nested Comments (Reddit-style)](#q7-nested-comments-reddit-style)
  - [Q8: File Explorer (Nested Folders)](#q8-file-explorer-nested-folders)
- [Mental Models & Thinking Approach](#mental-models--thinking-approach)
- [Common Mistakes Across All Questions](#common-mistakes-across-all-questions)

---

## How to Use This Guide

1. **Don't rush!** Spend 2-3 days on each phase
2. **Type the code yourself** - Don't copy-paste
3. **Break it first** - After writing code, try to break it with edge cases
4. **Read comments carefully** - They explain the "why" behind every decision
5. **Use mermaid diagrams** - Visualize before coding
6. **Review "Common Mistakes"** - Learn what NOT to do
7. **Before interview** - Read "Quick Recall" sections only

---

## Quick Revision Checklist

Before your interview, quickly review these concepts:

- [ ] **State Management**: `useState` for local state
- [ ] **Side Effects**: `useEffect` for API calls, subscriptions
- [ ] **Performance**: `useMemo`, `useCallback`, React.memo
- [ ] **Controlled Components**: Input values controlled by React state
- [ ] **Recursion**: Components calling themselves for nested data
- [ ] **Event Handling**: `onClick`, `onChange`, `onSubmit`
- [ ] **Conditional Rendering**: `&&`, ternary operators, early returns
- [ ] **Array Methods**: `map`, `filter`, `reduce`, `find`, `slice`

---

# PHASE 1: BASIC (Master These First!)

---

## Q1: Counter App

### 🎯 What They're Testing
- Basic useState hook understanding
- Event handling
- State updates

### 🧠 Thinking Approach
```
1. What data changes? → Count number
2. What actions can user take? → Increment, Decrement, Reset
3. Where should state live? → In the component itself
4. How to update state? → Event handlers with setState
```

### 📊 Component Flow Diagram

```mermaid
graph TB
    A[Counter Component] --> B[State: count = 0]
    B --> C[Display count]
    B --> D[Increment Button]
    B --> E[Decrement Button]
    B --> F[Reset Button]
    D --> G[count + 1]
    E --> H[count - 1]
    F --> I[count = 0]
    G --> B
    H --> B
    I --> B
```

### ✅ Complete Code Solution

```jsx
import React, { useState } from 'react';

/**
 * COUNTER APP - Simple state management example
 *
 * KEY CONCEPTS:
 * 1. useState: Creates state variable 'count' and setter 'setCount'
 * 2. Event Handlers: Functions that respond to user clicks
 * 3. State Updates: React re-renders when state changes
 *
 * WHEN TO USE: Any time you need to track a changing number/value
 * WHEN NOT TO USE: For complex state with multiple related values (use useReducer)
 */

function Counter() {
  // ✅ GOOD: Initialize state with meaningful default value
  // useState returns [currentValue, functionToUpdateValue]
  const [count, setCount] = useState(0);

  // ❌ COMMON MISTAKE: Don't mutate state directly
  // count = count + 1; // This WON'T work!

  // ✅ GOOD: Use setter function
  const increment = () => {
    setCount(count + 1); // Creates new state value

    // 💡 WHY: React compares old and new state. If different, it re-renders
  };

  const decrement = () => {
    setCount(count - 1);

    // ⚠️ EDGE CASE: What if count goes negative? Should it?
    // If not, you can add: setCount(count > 0 ? count - 1 : 0);
  };

  const reset = () => {
    setCount(0);
  };

  // ⚠️ BEGINNER MISTAKE: Calling function immediately in onClick
  // ❌ onClick={increment()} // This runs immediately, not on click!
  // ✅ onClick={increment}    // This passes the function reference

  return (
    <div style={{ textAlign: 'center', marginTop: '50px' }}>
      <h1>Counter App</h1>

      {/* Display current count */}
      <h2 style={{ fontSize: '48px', color: '#333' }}>
        {count}
      </h2>

      <div style={{ display: 'flex', gap: '10px', justifyContent: 'center' }}>
        {/*
          WHY use arrow function here?
          - If you need to pass arguments: onClick={() => handleClick(id)}
          - For simple cases: onClick={handleClick} is enough
        */}
        <button onClick={decrement} style={buttonStyle}>
          - Decrement
        </button>

        <button onClick={reset} style={buttonStyle}>
          Reset
        </button>

        <button onClick={increment} style={buttonStyle}>
          + Increment
        </button>
      </div>

      {/* BONUS: Conditional rendering based on state */}
      {count > 10 && (
        <p style={{ color: 'green', marginTop: '20px' }}>
          🎉 Great job! You've reached {count}!
        </p>
      )}

      {count < 0 && (
        <p style={{ color: 'red', marginTop: '20px' }}>
          ⚠️ Count is negative: {count}
        </p>
      )}
    </div>
  );
}

// Simple styling (in real interview, ask if they want CSS-in-JS or separate file)
const buttonStyle = {
  padding: '10px 20px',
  fontSize: '16px',
  cursor: 'pointer',
  border: '2px solid #333',
  borderRadius: '5px',
  backgroundColor: '#fff',
  transition: 'all 0.3s'
};

export default Counter;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. State Initialization:
 *    - useState(initialValue) only runs once on first render
 *    - Can use function: useState(() => expensiveComputation())
 *
 * 2. State Updates are Async:
 *    - setCount(count + 1) doesn't update immediately
 *    - For dependent updates: setCount(prevCount => prevCount + 1)
 *
 * 3. Re-rendering:
 *    - Every setState call triggers re-render
 *    - React uses Virtual DOM to optimize actual DOM updates
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Double increment not working
 * ❌ setCount(count + 1); setCount(count + 1); // Only increments by 1!
 * ✅ setCount(prev => prev + 1); setCount(prev => prev + 1); // Increments by 2
 * WHY: React batches state updates. Second update uses stale 'count' value
 *
 * BUG 2: Event handler called immediately
 * ❌ onClick={increment()} // Runs on render, not on click
 * ✅ onClick={increment}   // Runs on click
 *
 * BUG 3: Not preventing default on forms
 * ❌ <form onSubmit={handleSubmit}> // Page refreshes!
 * ✅ handleSubmit = (e) => { e.preventDefault(); ... }
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - useState gives you [value, setter]
 * - Always use setter to update state
 * - Pass function reference to onClick, not function call
 * - Use functional updates when new state depends on old: setState(prev => ...)
 */
```

### 🎯 Interview Tips for Counter
- **Time**: Should take 5-10 minutes
- **What to say**: "I'll use useState to track the count, and create three handlers for the buttons"
- **Show off**: Add prop validation, TypeScript types, or accessibility (aria-labels)
- **Edge cases to mention**:
  - Should count go negative?
  - Is there a maximum value?
  - Should we persist count in localStorage?

---

## Q2: Todo List

### 🎯 What They're Testing
- State management with arrays
- Adding/removing items from state
- Controlled form inputs
- Array methods (map, filter)
- Key props in lists

### 🧠 Thinking Approach
```
1. What data changes? → List of todos
2. What is a todo? → Object with {id, text, completed}
3. What actions? → Add, Delete, Toggle complete
4. How to identify each todo? → Unique ID
5. Form handling? → Controlled input with state
```

### 📊 Data Flow Diagram

```mermaid
graph LR
    A[User Types in Input] --> B[inputValue state updates]
    B --> C[User Clicks Add]
    C --> D[Create new todo object]
    D --> E[Add to todos array]
    E --> F[Clear input]
    F --> G[Re-render list]

    H[User Clicks Delete] --> I[Filter out todo by id]
    I --> J[Update todos array]
    J --> G

    K[User Clicks Toggle] --> L[Map through todos]
    L --> M[Toggle completed flag]
    M --> J
```

### ✅ Complete Code Solution

```jsx
import React, { useState } from 'react';

/**
 * TODO LIST APP - Array state management & form handling
 *
 * KEY CONCEPTS:
 * 1. Array State: Managing list of objects
 * 2. Controlled Inputs: Input value controlled by React state
 * 3. Immutability: Never mutate state directly, create new arrays
 * 4. Unique Keys: Each list item needs unique key for React optimization
 * 5. Form Handling: preventDefault, clear input after submit
 *
 * WHEN TO USE: Any CRUD (Create, Read, Update, Delete) operations
 * WHEN NOT TO USE: For simple toggle states (use boolean instead)
 */

function TodoList() {
  // State for list of todos
  const [todos, setTodos] = useState([]);

  // State for input field (controlled component)
  const [inputValue, setInputValue] = useState('');

  /**
   * Add new todo to list
   *
   * IMPORTANT CONCEPTS:
   * - Date.now() creates unique ID (for interview; in production use UUID)
   * - Spread operator [...todos] creates new array (immutability)
   * - Clear input after adding
   */
  const addTodo = (e) => {
    e.preventDefault(); // ⚠️ CRITICAL: Prevent page refresh on form submit

    // ✅ GOOD: Validate before adding
    if (inputValue.trim() === '') {
      alert('Please enter a todo!');
      return; // Early return if invalid
    }

    // Create new todo object
    const newTodo = {
      id: Date.now(), // ⚠️ Simple unique ID for demo (use uuid in production)
      text: inputValue,
      completed: false
    };

    // ❌ WRONG: todos.push(newTodo); setTodos(todos);
    // WHY: React checks if state object changed. Same array = no re-render!

    // ✅ RIGHT: Create new array with spread operator
    setTodos([...todos, newTodo]);
    // OR: setTodos(prevTodos => [...prevTodos, newTodo]); // Safer with async updates

    // Clear input field
    setInputValue('');
  };

  /**
   * Delete todo by ID
   *
   * CONCEPT: filter() creates new array without the deleted item
   */
  const deleteTodo = (id) => {
    // ✅ filter returns new array with items where condition is true
    const updatedTodos = todos.filter(todo => todo.id !== id);
    // Translation: Keep all todos EXCEPT the one with this id

    setTodos(updatedTodos);

    // 💡 ONE-LINER: setTodos(todos.filter(todo => todo.id !== id));
  };

  /**
   * Toggle completed status
   *
   * CONCEPT: map() creates new array, transforming specific item
   */
  const toggleComplete = (id) => {
    // ✅ map through all todos, toggle the matching one
    const updatedTodos = todos.map(todo => {
      if (todo.id === id) {
        // Create new object with toggled completed value
        return { ...todo, completed: !todo.completed };

        // ❌ WRONG: todo.completed = !todo.completed; return todo;
        // WHY: Mutates original object! Always create new object
      }
      return todo; // Keep other todos unchanged
    });

    setTodos(updatedTodos);

    // 💡 ONE-LINER VERSION:
    // setTodos(todos.map(todo =>
    //   todo.id === id ? { ...todo, completed: !todo.completed } : todo
    // ));
  };

  return (
    <div style={{ maxWidth: '600px', margin: '50px auto', padding: '20px' }}>
      <h1>📝 My Todo List</h1>

      {/* Form for adding todos */}
      <form onSubmit={addTodo} style={{ marginBottom: '20px' }}>
        {/*
          CONTROLLED INPUT:
          - value={inputValue}: Input value comes from state
          - onChange: Update state when user types
          WHY: React controls the input, not the DOM
        */}
        <input
          type="text"
          value={inputValue} // ⚠️ Makes this a controlled component
          onChange={(e) => setInputValue(e.target.value)}
          placeholder="What needs to be done?"
          style={{
            padding: '10px',
            width: '70%',
            fontSize: '16px',
            borderRadius: '4px',
            border: '1px solid #ddd'
          }}
        />
        <button
          type="submit" // ⚠️ type="submit" triggers form onSubmit
          style={{
            padding: '10px 20px',
            marginLeft: '10px',
            fontSize: '16px',
            cursor: 'pointer',
            borderRadius: '4px',
            border: 'none',
            backgroundColor: '#4CAF50',
            color: 'white'
          }}
        >
          Add
        </button>
      </form>

      {/* Display count */}
      <p style={{ color: '#666' }}>
        Total: {todos.length} |
        Completed: {todos.filter(t => t.completed).length} |
        Active: {todos.filter(t => !t.completed).length}
      </p>

      {/* List of todos */}
      {todos.length === 0 ? (
        // Show message when no todos
        <p style={{ textAlign: 'center', color: '#999', marginTop: '40px' }}>
          No todos yet! Add one above 👆
        </p>
      ) : (
        <ul style={{ listStyle: 'none', padding: 0 }}>
          {/*
            ⚠️ CRITICAL: key prop is required for lists
            WHY: Helps React identify which items changed/added/removed
            MUST BE: Unique and stable (don't use array index if order changes)
          */}
          {todos.map((todo) => (
            <li
              key={todo.id} // ⚠️ MUST have unique key
              style={{
                padding: '15px',
                marginBottom: '10px',
                border: '1px solid #ddd',
                borderRadius: '4px',
                display: 'flex',
                justifyContent: 'space-between',
                alignItems: 'center',
                backgroundColor: todo.completed ? '#f0f0f0' : 'white'
              }}
            >
              <div style={{ display: 'flex', alignItems: 'center', flex: 1 }}>
                {/* Checkbox to toggle completion */}
                <input
                  type="checkbox"
                  checked={todo.completed}
                  onChange={() => toggleComplete(todo.id)}
                  style={{ marginRight: '10px', cursor: 'pointer' }}
                />

                {/* Todo text with strikethrough if completed */}
                <span
                  style={{
                    textDecoration: todo.completed ? 'line-through' : 'none',
                    color: todo.completed ? '#999' : '#333',
                    cursor: 'pointer'
                  }}
                  onClick={() => toggleComplete(todo.id)}
                >
                  {todo.text}
                </span>
              </div>

              {/* Delete button */}
              <button
                onClick={() => deleteTodo(todo.id)}
                style={{
                  padding: '5px 10px',
                  backgroundColor: '#f44336',
                  color: 'white',
                  border: 'none',
                  borderRadius: '4px',
                  cursor: 'pointer'
                }}
              >
                Delete
              </button>
            </li>
          ))}
        </ul>
      )}
    </div>
  );
}

export default TodoList;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. Controlled vs Uncontrolled Components:
 *    CONTROLLED (what we used):
 *    - Value stored in state
 *    - onChange updates state
 *    - React is "source of truth"
 *    ✅ Use when: Need to validate, transform, or use value elsewhere
 *
 *    UNCONTROLLED:
 *    - Use ref to get value: const inputRef = useRef(); <input ref={inputRef} />
 *    - Get value: inputRef.current.value
 *    ✅ Use when: Simple forms, file inputs, integrating with non-React code
 *
 * 2. Why Immutability Matters:
 *    React uses shallow comparison to detect changes
 *    ❌ todos.push(item); setTodos(todos); // Same array reference = no re-render
 *    ✅ setTodos([...todos, item]);        // New array reference = re-render
 *
 * 3. Array Methods Cheat Sheet:
 *    - map(): Transform each item, returns new array (for updating items)
 *    - filter(): Keep items that pass test, returns new array (for deleting items)
 *    - find(): Return first item that passes test (for finding specific item)
 *    - reduce(): Combine all items into single value (for calculations)
 *    - slice(): Return portion of array (for pagination)
 *
 * 4. Keys in Lists:
 *    ✅ GOOD: <li key={todo.id}>          // Unique, stable ID
 *    ⚠️  OK:   <li key={index}>           // Only if list never reorders
 *    ❌ BAD:  <li key={Math.random()}>    // Changes every render!
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Form refreshes page
 * SYMPTOM: Page reloads when clicking "Add"
 * ❌ const addTodo = () => { ... }
 * ✅ const addTodo = (e) => { e.preventDefault(); ... }
 * WHY: Forms submit to server by default
 *
 * BUG 2: Can add empty todos
 * SYMPTOM: Blank items in list
 * ✅ if (inputValue.trim() === '') return;
 * WHY: Must validate before adding
 *
 * BUG 3: Input doesn't clear after adding
 * SYMPTOM: Old text stays in input
 * ✅ setInputValue(''); after adding
 *
 * BUG 4: State not updating
 * SYMPTOM: Todos don't show up
 * ❌ todos.push(newTodo); setTodos(todos);
 * ✅ setTodos([...todos, newTodo]);
 * WHY: Must create new array reference
 *
 * BUG 5: Console warning about keys
 * SYMPTOM: "Each child in a list should have a unique key prop"
 * ✅ Add key={todo.id} to each <li>
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Controlled input: value={state} onChange={updateState}
 * - Always e.preventDefault() on form submit
 * - Never mutate state: use spread [...array], filter(), map()
 * - Every list item needs unique key prop
 * - Validate input before adding (check for empty strings)
 * - Use Date.now() for simple IDs (mention UUID for production)
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Edit todo: Add edit mode with separate input
 * - Filter todos: Show All/Active/Completed
 * - Persist to localStorage: Save todos, load on mount
 * - Sort todos: By date, alphabetically, completed status
 */
```

### 🎯 Interview Tips for Todo List
- **Time**: 15-20 minutes
- **What to say**: "I'll manage todos as array of objects with id, text, and completed status. I'll use controlled input for the form."
- **Show off**:
  - Add edit functionality
  - Add filter (All/Active/Completed)
  - Persist to localStorage
- **Edge cases to mention**:
  - Empty input validation
  - Maximum todo length
  - Duplicate todos handling

---

## Q3: Accordion Component

### 🎯 What They're Testing
- Conditional rendering
- Multiple items state management
- Toggle logic
- Component composition

### 🧠 Thinking Approach
```
1. What data changes? → Which panel is open/closed
2. How many can be open? → Single (exclusive) OR Multiple
3. How to track open state? → Array of IDs OR single ID
4. What triggers toggle? → Click on header
```

### 📊 State Management Patterns

```mermaid
graph TD
    A[Accordion Types] --> B[Single Open]
    A --> C[Multiple Open]

    B --> D[State: activeId number/null]
    B --> E[Click: Set to clicked ID or null]

    C --> F[State: activeIds array]
    C --> G[Click: Add/Remove from array]

    style B fill:#90EE90
    style C fill:#87CEEB
```

### ✅ Complete Code Solution

```jsx
import React, { useState } from 'react';

/**
 * ACCORDION COMPONENT - Conditional rendering & toggle logic
 *
 * KEY CONCEPTS:
 * 1. Conditional Rendering: Show/hide content based on state
 * 2. Toggle Logic: Click to open/close panels
 * 3. Single vs Multiple: Two different patterns
 * 4. Component Composition: Reusable accordion items
 *
 * TWO VERSIONS:
 * Version 1: Only one panel open at a time (exclusive)
 * Version 2: Multiple panels can be open (independent)
 *
 * WHEN TO USE: FAQs, navigation menus, collapsible sections
 */

// Sample data for accordion
const accordionData = [
  {
    id: 1,
    title: 'What is React?',
    content: 'React is a JavaScript library for building user interfaces. It lets you create reusable components and manage state efficiently.'
  },
  {
    id: 2,
    title: 'What is a Hook?',
    content: 'Hooks are functions that let you use state and other React features in functional components. Examples: useState, useEffect, useContext.'
  },
  {
    id: 3,
    title: 'What is Virtual DOM?',
    content: 'Virtual DOM is a lightweight copy of the actual DOM. React uses it to optimize updates by comparing changes and updating only what changed.'
  },
  {
    id: 4,
    title: 'What is JSX?',
    content: 'JSX is a syntax extension for JavaScript that looks like HTML. It lets you write UI elements in JavaScript code.'
  }
];

/**
 * VERSION 1: SINGLE ACCORDION (Only one panel open at a time)
 *
 * STATE STRATEGY:
 * - Store ID of currently open panel
 * - null means all panels closed
 * - Click same panel = close it (toggle)
 * - Click different panel = open new, close old (exclusive)
 */
function SingleAccordion() {
  // State: null or ID of open panel
  const [activeId, setActiveId] = useState(null);

  /**
   * Toggle panel open/closed
   *
   * LOGIC:
   * - If clicking already open panel → close it (set to null)
   * - If clicking closed panel → open it (set to its ID)
   */
  const togglePanel = (id) => {
    // ✅ TOGGLE PATTERN: If already active, deactivate; else activate
    setActiveId(activeId === id ? null : id);

    // 💡 Breakdown:
    // activeId === id  → This panel is already open
    // ? null           → Close it
    // : id             → Open this panel (close others automatically)
  };

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>Single Accordion (Exclusive)</h1>
      <p style={{ color: '#666', marginBottom: '20px' }}>
        Click to expand. Only one panel can be open at a time.
      </p>

      <div>
        {accordionData.map((item) => (
          <div
            key={item.id} // ⚠️ Always need unique key in lists
            style={{
              marginBottom: '10px',
              border: '1px solid #ddd',
              borderRadius: '4px',
              overflow: 'hidden' // For smooth animation effect
            }}
          >
            {/* Panel Header (always visible) */}
            <div
              onClick={() => togglePanel(item.id)}
              style={{
                padding: '15px',
                backgroundColor: activeId === item.id ? '#4CAF50' : '#f5f5f5',
                color: activeId === item.id ? 'white' : '#333',
                cursor: 'pointer',
                fontWeight: 'bold',
                display: 'flex',
                justifyContent: 'space-between',
                alignItems: 'center',
                transition: 'all 0.3s ease'
              }}
            >
              <span>{item.title}</span>
              {/* Icon changes based on open/closed state */}
              <span style={{ fontSize: '20px' }}>
                {activeId === item.id ? '−' : '+'}
              </span>
            </div>

            {/* Panel Content (conditionally rendered) */}
            {/*
              ⚠️ CONDITIONAL RENDERING PATTERN:
              {condition && <Element />}
              WHY: If condition is false, nothing renders
            */}
            {activeId === item.id && (
              <div
                style={{
                  padding: '15px',
                  backgroundColor: 'white',
                  borderTop: '1px solid #ddd'
                }}
              >
                {item.content}
              </div>
            )}
          </div>
        ))}
      </div>
    </div>
  );
}

/**
 * VERSION 2: MULTIPLE ACCORDION (Multiple panels can be open)
 *
 * STATE STRATEGY:
 * - Store ARRAY of open panel IDs
 * - Empty array = all closed
 * - Click panel → add/remove from array
 */
function MultipleAccordion() {
  // State: array of IDs that are currently open
  const [activeIds, setActiveIds] = useState([]);

  /**
   * Toggle panel in array
   *
   * LOGIC:
   * - If ID is in array → remove it (close panel)
   * - If ID not in array → add it (open panel)
   */
  const togglePanel = (id) => {
    // Check if this panel is already open
    if (activeIds.includes(id)) {
      // ✅ REMOVE: Filter out this ID
      setActiveIds(activeIds.filter(activeId => activeId !== id));

      // 💡 Translation: Keep all IDs except this one
    } else {
      // ✅ ADD: Add this ID to array
      setActiveIds([...activeIds, id]);

      // 💡 Translation: Create new array with all old IDs plus new one
      // ❌ WRONG: activeIds.push(id); // Mutates array!
    }
  };

  /**
   * Helper function to check if panel is open
   * WHY: Makes code more readable
   */
  const isOpen = (id) => activeIds.includes(id);

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>Multiple Accordion (Independent)</h1>
      <p style={{ color: '#666', marginBottom: '20px' }}>
        Click to expand. Multiple panels can be open at the same time.
      </p>

      {/* "Expand All" / "Collapse All" buttons */}
      <div style={{ marginBottom: '20px' }}>
        <button
          onClick={() => setActiveIds(accordionData.map(item => item.id))}
          style={buttonStyle}
        >
          Expand All
        </button>
        <button
          onClick={() => setActiveIds([])}
          style={{ ...buttonStyle, marginLeft: '10px' }}
        >
          Collapse All
        </button>
      </div>

      <div>
        {accordionData.map((item) => (
          <div
            key={item.id}
            style={{
              marginBottom: '10px',
              border: '1px solid #ddd',
              borderRadius: '4px',
              overflow: 'hidden'
            }}
          >
            {/* Panel Header */}
            <div
              onClick={() => togglePanel(item.id)}
              style={{
                padding: '15px',
                backgroundColor: isOpen(item.id) ? '#2196F3' : '#f5f5f5',
                color: isOpen(item.id) ? 'white' : '#333',
                cursor: 'pointer',
                fontWeight: 'bold',
                display: 'flex',
                justifyContent: 'space-between',
                alignItems: 'center',
                transition: 'all 0.3s ease'
              }}
            >
              <span>{item.title}</span>
              <span style={{ fontSize: '20px' }}>
                {isOpen(item.id) ? '−' : '+'}
              </span>
            </div>

            {/* Panel Content */}
            {isOpen(item.id) && (
              <div
                style={{
                  padding: '15px',
                  backgroundColor: 'white',
                  borderTop: '1px solid #ddd'
                }}
              >
                {item.content}
              </div>
            )}
          </div>
        ))}
      </div>

      {/* Status indicator */}
      <p style={{ marginTop: '20px', color: '#666' }}>
        Currently open: {activeIds.length} panel(s)
      </p>
    </div>
  );
}

const buttonStyle = {
  padding: '8px 16px',
  fontSize: '14px',
  cursor: 'pointer',
  border: '1px solid #ddd',
  borderRadius: '4px',
  backgroundColor: '#fff'
};

// Export the version you want to use
// export default SingleAccordion;
export default MultipleAccordion;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. Toggle Patterns:
 *
 *    SINGLE TOGGLE (boolean):
 *    const [isOpen, setIsOpen] = useState(false);
 *    setIsOpen(!isOpen); // or setIsOpen(prev => !prev)
 *
 *    SINGLE SELECTION (from multiple):
 *    const [activeId, setActiveId] = useState(null);
 *    setActiveId(activeId === id ? null : id);
 *
 *    MULTIPLE SELECTION (array):
 *    const [activeIds, setActiveIds] = useState([]);
 *    if (activeIds.includes(id)) {
 *      setActiveIds(activeIds.filter(i => i !== id)); // Remove
 *    } else {
 *      setActiveIds([...activeIds, id]); // Add
 *    }
 *
 * 2. Conditional Rendering Patterns:
 *
 *    && OPERATOR (show if true):
 *    {isOpen && <div>Content</div>}
 *
 *    TERNARY (show one of two):
 *    {isOpen ? <div>Open</div> : <div>Closed</div>}
 *
 *    EARLY RETURN (component level):
 *    if (!data) return <div>Loading...</div>;
 *    return <div>{data}</div>;
 *
 * 3. Styling Active State:
 *    - Change background color
 *    - Change text color
 *    - Change icon (+ to -)
 *    - Add border/shadow
 *    - Use CSS transitions for smooth changes
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: All panels toggle together
 * SYMPTOM: Clicking one panel opens/closes all
 * ❌ const [isOpen, setIsOpen] = useState(false); // Only one boolean for all!
 * ✅ Use ID-based state (activeId or activeIds array)
 * WHY: Need to track each panel separately
 *
 * BUG 2: State not updating in multiple accordion
 * SYMPTOM: Panels don't open/close
 * ❌ activeIds.push(id); setActiveIds(activeIds);
 * ✅ setActiveIds([...activeIds, id]);
 * WHY: Must create new array reference
 *
 * BUG 3: Can't close panel in single accordion
 * SYMPTOM: Once open, can't close
 * ❌ setActiveId(id); // Always sets to id
 * ✅ setActiveId(activeId === id ? null : id); // Toggle logic
 *
 * BUG 4: Content briefly shows for all panels on mount
 * SYMPTOM: Flash of all content visible
 * ✅ Initialize state correctly: useState(null) or useState([])
 * WHY: Default state should be "all closed"
 *
 * BUG 5: Expand All doesn't work
 * SYMPTOM: Button doesn't open all panels
 * ❌ setActiveIds(true); // Wrong type!
 * ✅ setActiveIds(data.map(item => item.id)); // Array of all IDs
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Single accordion: activeId (number/null), toggle with ternary
 * - Multiple accordion: activeIds (array), add/remove with spread/filter
 * - Conditional render: {isOpen && <Content />}
 * - Toggle pattern: setState(current === value ? null : value)
 * - Array toggle: includes() to check, filter() to remove, spread to add
 * - Always use unique keys in map()
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Smooth animation (height transition with CSS or Framer Motion)
 * - Keyboard navigation (arrow keys to move, Enter to toggle)
 * - Allow default open panels (defaultActiveId prop)
 * - Icon rotation animation (transform: rotate(180deg))
 * - Nested accordions (accordion inside accordion)
 */
```

### 🎯 Interview Tips for Accordion
- **Time**: 10-15 minutes
- **What to say**: "Should only one panel be open at a time, or can multiple panels be open?"
- **Show off**:
  - Add smooth animations
  - Keyboard accessibility
  - Allow passing defaultActiveId prop
- **Edge cases to mention**:
  - Should one panel always be open?
  - Default open panels on mount
  - Maximum number of open panels

---

## 🎓 Phase 1 Summary & Common Mistakes

### What You Learned
✅ useState for local state
✅ Event handling (onClick, onChange, onSubmit)
✅ Array state management (spread, filter, map)
✅ Controlled components
✅ Conditional rendering
✅ Toggle patterns

### Common Mistakes Across Phase 1

#### 1. **Mutating State Directly**
```jsx
// ❌ WRONG
const addTodo = () => {
  todos.push(newTodo);
  setTodos(todos); // Same reference!
};

// ✅ RIGHT
const addTodo = () => {
  setTodos([...todos, newTodo]); // New reference!
};
```

#### 2. **Forgetting preventDefault**
```jsx
// ❌ WRONG - Page refreshes
<form onSubmit={handleSubmit}>

// ✅ RIGHT
const handleSubmit = (e) => {
  e.preventDefault();
  // ...
};
```

#### 3. **Calling Function in onClick**
```jsx
// ❌ WRONG - Runs immediately
<button onClick={increment()}>

// ✅ RIGHT - Passes function reference
<button onClick={increment}>

// ✅ ALSO RIGHT - When passing arguments
<button onClick={() => deleteItem(id)}>
```

#### 4. **Missing Keys in Lists**
```jsx
// ❌ WRONG
{todos.map(todo => <li>{todo.text}</li>)}

// ✅ RIGHT
{todos.map(todo => <li key={todo.id}>{todo.text}</li>)}
```

#### 5. **Not Handling Edge Cases**
```jsx
// ❌ WRONG - Can add empty todos
const addTodo = () => {
  setTodos([...todos, inputValue]);
};

// ✅ RIGHT - Validate first
const addTodo = () => {
  if (inputValue.trim() === '') return;
  setTodos([...todos, inputValue]);
};
```

### Before Moving to Phase 2
- [ ] Can you build counter from memory?
- [ ] Can you explain why we use spread operator?
- [ ] Can you build todo list in under 20 minutes?
- [ ] Do you understand controlled vs uncontrolled components?
- [ ] Can you implement both accordion versions?

---

# PHASE 2: INTERMEDIATE (Build on Phase 1!)

Phase 2 introduces **API calls**, **performance optimization**, and **advanced patterns**. You should be comfortable with Phase 1 before starting here.

---

## Q4: Search Filter with Debounce

### 🎯 What They're Testing
- API calls with useEffect
- Debouncing for performance
- Loading and error states
- Controlled inputs
- Custom hooks

### 🧠 Thinking Approach
```
1. What changes? → Search query input
2. When to search? → After user stops typing (debounce)
3. Where's the data? → API call
4. What states needed? → query, results, loading, error
5. How to optimize? → Don't search on every keystroke
```

### 📊 Debounce Concept

```mermaid
sequenceDiagram
    participant User
    participant Input
    participant Debounce
    participant API

    User->>Input: Types 'r'
    Input->>Debounce: Start timer (500ms)
    User->>Input: Types 'e'
    Input->>Debounce: Cancel old timer, start new
    User->>Input: Types 'a'
    Input->>Debounce: Cancel old timer, start new
    User->>Input: Types 'c'
    Input->>Debounce: Cancel old timer, start new
    User->>Input: Types 't'
    Input->>Debounce: Cancel old timer, start new
    Note over User,Input: User stops typing
    Debounce->>API: After 500ms, make API call with 'react'
    API->>Debounce: Return results
    Debounce->>User: Display results
```

### ✅ Complete Code Solution

```jsx
import React, { useState, useEffect, useCallback } from 'react';

/**
 * SEARCH FILTER WITH DEBOUNCE - Performance optimization & API handling
 *
 * KEY CONCEPTS:
 * 1. Debouncing: Delay action until user stops typing
 * 2. useEffect: Side effects (API calls) in functional components
 * 3. Cleanup: Clear timers to prevent memory leaks
 * 4. Loading/Error States: Better UX
 * 5. Custom Hook: Reusable debounce logic
 *
 * WHY DEBOUNCE?
 * - User types "react" → 5 characters → 5 API calls? NO!
 * - Debounce: Wait 500ms after last keystroke, then search
 * - Result: 1 API call instead of 5 → Better performance & UX
 *
 * WHEN TO USE: Search bars, autocomplete, any real-time input
 */

/**
 * CUSTOM HOOK: useDebounce
 *
 * PURPOSE: Delay updating value until user stops typing
 *
 * HOW IT WORKS:
 * 1. User types → value changes
 * 2. Start timer (500ms)
 * 3. User types again → clear old timer, start new
 * 4. User stops → timer completes → return debounced value
 *
 * PARAMETERS:
 * @param value - The value to debounce
 * @param delay - How long to wait (milliseconds)
 * @returns debouncedValue - The delayed value
 */
function useDebounce(value, delay) {
  const [debouncedValue, setDebouncedValue] = useState(value);

  useEffect(() => {
    // ✅ Set timeout to update debounced value after delay
    const handler = setTimeout(() => {
      setDebouncedValue(value);
    }, delay);

    // ⚠️ CLEANUP FUNCTION (runs before next effect OR on unmount)
    // WHY: Clear old timer when value changes or component unmounts
    return () => {
      clearTimeout(handler);
    };

    // 💡 Dependency array: Re-run effect when value or delay changes
  }, [value, delay]);

  return debouncedValue;
}

/**
 * MAIN COMPONENT: Search with Filter
 */
function SearchFilter() {
  // Input state (updates immediately as user types)
  const [searchQuery, setSearchQuery] = useState('');

  // Debounced value (updates 500ms after user stops typing)
  const debouncedQuery = useDebounce(searchQuery, 500);

  // Results from API
  const [results, setResults] = useState([]);

  // Loading state (for spinner/skeleton)
  const [loading, setLoading] = useState(false);

  // Error state (for error messages)
  const [error, setError] = useState(null);

  /**
   * Fetch data from API
   *
   * NOTE: Using JSONPlaceholder as example
   * In real interview, ask: "What API should I use?"
   */
  useEffect(() => {
    // ✅ Don't search if query is empty
    if (debouncedQuery.trim() === '') {
      setResults([]);
      return; // Early return
    }

    // ✅ Async function inside useEffect
    const fetchData = async () => {
      setLoading(true);
      setError(null); // Clear previous errors

      try {
        // 💡 Example API: JSONPlaceholder users
        const response = await fetch(
          `https://jsonplaceholder.typicode.com/users?name_like=${debouncedQuery}`
        );

        if (!response.ok) {
          throw new Error('Failed to fetch data');
        }

        const data = await response.json();

        // ✅ Filter results on client side (if API doesn't filter)
        const filtered = data.filter(user =>
          user.name.toLowerCase().includes(debouncedQuery.toLowerCase()) ||
          user.email.toLowerCase().includes(debouncedQuery.toLowerCase())
        );

        setResults(filtered);
      } catch (err) {
        setError(err.message);
        setResults([]);
      } finally {
        // ⚠️ ALWAYS set loading to false (success or error)
        setLoading(false);
      }
    };

    fetchData();

    // 💡 Only fetch when debouncedQuery changes (not on every keystroke!)
  }, [debouncedQuery]);

  return (
    <div style={{ maxWidth: '600px', margin: '50px auto', padding: '20px' }}>
      <h1>🔍 Search Users</h1>

      {/* Search Input */}
      <div style={{ marginBottom: '20px' }}>
        <input
          type="text"
          value={searchQuery}
          onChange={(e) => setSearchQuery(e.target.value)}
          placeholder="Search by name or email..."
          style={{
            width: '100%',
            padding: '12px',
            fontSize: '16px',
            border: '2px solid #ddd',
            borderRadius: '4px',
            boxSizing: 'border-box'
          }}
        />

        {/* Show real-time vs debounced (for debugging/demo) */}
        <p style={{ fontSize: '12px', color: '#999', marginTop: '5px' }}>
          Searching for: <strong>{debouncedQuery || '(empty)'}</strong>
          {searchQuery !== debouncedQuery && ' (waiting for you to finish typing...)'}
        </p>
      </div>

      {/* Loading State */}
      {loading && (
        <div style={{ textAlign: 'center', padding: '20px', color: '#666' }}>
          <div>Loading...</div>
          {/* In real app: Show spinner or skeleton loader */}
        </div>
      )}

      {/* Error State */}
      {error && (
        <div
          style={{
            padding: '15px',
            backgroundColor: '#ffebee',
            color: '#c62828',
            borderRadius: '4px',
            marginBottom: '20px'
          }}
        >
          ⚠️ Error: {error}
        </div>
      )}

      {/* Results */}
      {!loading && !error && debouncedQuery && (
        <div>
          <p style={{ color: '#666', marginBottom: '10px' }}>
            Found {results.length} result(s)
          </p>

          {results.length === 0 ? (
            <p style={{ textAlign: 'center', color: '#999', padding: '40px' }}>
              No users found matching "{debouncedQuery}"
            </p>
          ) : (
            <ul style={{ listStyle: 'none', padding: 0 }}>
              {results.map((user) => (
                <li
                  key={user.id}
                  style={{
                    padding: '15px',
                    marginBottom: '10px',
                    border: '1px solid #ddd',
                    borderRadius: '4px',
                    backgroundColor: 'white'
                  }}
                >
                  <div style={{ fontWeight: 'bold', marginBottom: '5px' }}>
                    {user.name}
                  </div>
                  <div style={{ fontSize: '14px', color: '#666' }}>
                    {user.email}
                  </div>
                  <div style={{ fontSize: '12px', color: '#999', marginTop: '5px' }}>
                    {user.company.name}
                  </div>
                </li>
              ))}
            </ul>
          )}
        </div>
      )}

      {/* Empty State (no search query) */}
      {!debouncedQuery && !loading && (
        <div style={{ textAlign: 'center', color: '#999', padding: '40px' }}>
          👆 Start typing to search
        </div>
      )}
    </div>
  );
}

export default SearchFilter;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. useEffect Hook:
 *    PURPOSE: Handle side effects (API calls, subscriptions, timers)
 *
 *    SYNTAX:
 *    useEffect(() => {
 *      // Effect logic
 *      return () => {
 *        // Cleanup logic
 *      };
 *    }, [dependencies]);
 *
 *    DEPENDENCY PATTERNS:
 *    - []           → Run once on mount
 *    - [value]      → Run when value changes
 *    - undefined    → Run on every render (rare, usually bad)
 *
 *    CLEANUP:
 *    - Runs before next effect
 *    - Runs on component unmount
 *    - Use for: clearing timers, canceling requests, unsubscribing
 *
 * 2. Debouncing vs Throttling:
 *
 *    DEBOUNCE (what we used):
 *    - Wait until user STOPS doing something
 *    - Example: Search after user stops typing
 *    - Use when: You want the FINAL value
 *
 *    THROTTLE:
 *    - Limit how OFTEN something happens
 *    - Example: Scroll event max once per 100ms
 *    - Use when: You want REGULAR updates, not flood
 *
 * 3. Async in useEffect:
 *
 *    ❌ WRONG:
 *    useEffect(async () => {
 *      const data = await fetch(...);
 *    }, []);
 *    // useEffect can't be async directly!
 *
 *    ✅ RIGHT:
 *    useEffect(() => {
 *      const fetchData = async () => {
 *        const data = await fetch(...);
 *      };
 *      fetchData();
 *    }, []);
 *
 * 4. Loading/Error States:
 *    Always track 3 states for async operations:
 *    - Loading: Show spinner
 *    - Error: Show error message
 *    - Success: Show data
 *
 *    PATTERN:
 *    try {
 *      setLoading(true);
 *      const data = await fetch(...);
 *      setData(data);
 *    } catch (err) {
 *      setError(err.message);
 *    } finally {
 *      setLoading(false); // ALWAYS runs
 *    }
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Too many API calls
 * SYMPTOM: API called on every keystroke
 * ❌ useEffect(() => fetch(...), [searchQuery]); // No debounce!
 * ✅ Use debounced value in dependency array
 * WHY: Prevents overwhelming API with requests
 *
 * BUG 2: Memory leak warning
 * SYMPTOM: "Can't perform a React state update on an unmounted component"
 * ❌ Forgot cleanup or didn't cancel request
 * ✅ Use cleanup function or AbortController
 * CODE:
 * useEffect(() => {
 *   const controller = new AbortController();
 *   fetch(url, { signal: controller.signal });
 *   return () => controller.abort();
 * }, []);
 *
 * BUG 3: Stale closure in debounce
 * SYMPTOM: Debounce uses old value
 * ✅ Make sure dependencies are correct in useEffect
 *
 * BUG 4: Loading never stops
 * SYMPTOM: Spinner shows forever after error
 * ❌ Only setLoading(false) in try block
 * ✅ Use finally block: finally { setLoading(false); }
 *
 * BUG 5: Empty search triggers API
 * SYMPTOM: API called with empty string
 * ✅ Add early return: if (!query.trim()) return;
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Debounce: Delay action until user stops (use setTimeout + cleanup)
 * - useEffect(fn, [deps]): Run fn when deps change
 * - Cleanup: return () => clearTimeout(timer) in useEffect
 * - Custom hook: Reusable logic, starts with "use"
 * - Async in useEffect: Create async function inside, then call it
 * - Always handle loading, error, and success states
 * - Use finally block to always stop loading
 * - Early return if search query is empty
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Show search history (store in state or localStorage)
 * - Highlight matching text in results
 * - Add sorting/filtering options
 * - Keyboard navigation (arrow keys to select result)
 * - Cancel previous request if new one starts (AbortController)
 */

/**
 * ALTERNATIVE: Without Custom Hook (simpler for beginners)
 */
function SearchFilterSimple() {
  const [searchQuery, setSearchQuery] = useState('');
  const [results, setResults] = useState([]);
  const [loading, setLoading] = useState(false);

  useEffect(() => {
    // Empty query = no search
    if (!searchQuery.trim()) {
      setResults([]);
      return;
    }

    // ✅ Debounce logic inline
    const timer = setTimeout(() => {
      setLoading(true);

      fetch(`https://jsonplaceholder.typicode.com/users`)
        .then(res => res.json())
        .then(data => {
          const filtered = data.filter(user =>
            user.name.toLowerCase().includes(searchQuery.toLowerCase())
          );
          setResults(filtered);
          setLoading(false);
        });
    }, 500); // Wait 500ms after last keystroke

    // ✅ Cleanup: Clear timer if searchQuery changes before 500ms
    return () => clearTimeout(timer);
  }, [searchQuery]);

  return (
    <div>
      <input
        value={searchQuery}
        onChange={(e) => setSearchQuery(e.target.value)}
        placeholder="Search..."
      />
      {loading && <div>Loading...</div>}
      {results.map(user => <div key={user.id}>{user.name}</div>)}
    </div>
  );
}
```

### 🎯 Interview Tips for Search Filter
- **Time**: 20-25 minutes
- **What to say**: "I'll implement debouncing to avoid calling the API on every keystroke. I'll wait 500ms after the user stops typing."
- **Show off**:
  - Add search history
  - Highlight matching text
  - Handle API cancellation with AbortController
- **Edge cases to mention**:
  - Empty search handling
  - Very fast typing
  - Slow network
  - API rate limiting

---

## Q5: Pagination Component

### 🎯 What They're Testing
- Array slicing for data pagination
- Page calculation logic
- Edge cases (first/last page)
- Dynamic button generation
- Math operations (ceil, min, max)

### 🧠 Thinking Approach
```
1. What data changes? → Current page number
2. How to slice data? → start = (page-1)*itemsPerPage, end = start+itemsPerPage
3. How many pages? → Math.ceil(totalItems / itemsPerPage)
4. What buttons to show? → Previous, 1,2,3..., Next
5. When to disable buttons? → First page = no prev, Last page = no next
```

### 📊 Pagination Logic Diagram

```mermaid
graph TD
    A[Total Items: 47] --> B[Items Per Page: 10]
    B --> C[Total Pages = ceil47/10 = 5]

    D[Current Page: 3] --> E[Start Index = 3-1 * 10 = 20]
    E --> F[End Index = 20 + 10 = 30]
    F --> G[Show items 20-29]

    H[Page Buttons] --> I[Prev enabled?]
    H --> J[Next enabled?]
    I --> K[currentPage > 1]
    J --> L[currentPage < totalPages]

    style C fill:#90EE90
    style G fill:#87CEEB
```

### ✅ Complete Code Solution

```jsx
import React, { useState, useMemo } from 'react';

/**
 * PAGINATION COMPONENT - Data slicing & page navigation
 *
 * KEY CONCEPTS:
 * 1. Array Slicing: slice(start, end) to get page items
 * 2. Math.ceil: Round up to get total pages
 * 3. Conditional Rendering: Disable buttons on first/last page
 * 4. useMemo: Optimize expensive calculations
 * 5. Dynamic Rendering: Generate page number buttons
 *
 * WHEN TO USE: Large lists, API pagination, table data
 * WHEN NOT TO USE: Small datasets (< 50 items), infinite scroll preferred
 */

// Sample data - array of 47 items
const generateMockData = (count) => {
  return Array.from({ length: count }, (_, i) => ({
    id: i + 1,
    name: `Item ${i + 1}`,
    description: `This is description for item ${i + 1}`,
    category: ['Tech', 'Fashion', 'Food', 'Sports'][i % 4]
  }));
};

function Pagination() {
  // Sample data
  const allItems = generateMockData(47); // 47 items total

  // Current page state (starts at 1, not 0)
  const [currentPage, setCurrentPage] = useState(1);

  // Items to show per page
  const itemsPerPage = 10;

  /**
   * Calculate total number of pages
   *
   * FORMULA: Math.ceil(totalItems / itemsPerPage)
   * EXAMPLE: 47 items ÷ 10 per page = 4.7 → ceil = 5 pages
   *
   * WHY Math.ceil?
   * - 47 items with 10 per page needs 5 pages (last page has 7 items)
   * - Math.floor would give 4 pages (losing 7 items!)
   * - Math.ceil ensures we have enough pages for all items
   */
  const totalPages = Math.ceil(allItems.length / itemsPerPage);

  /**
   * Get items for current page
   *
   * LOGIC:
   * - Page 1: items 0-9   (start=0, end=10)
   * - Page 2: items 10-19 (start=10, end=20)
   * - Page 3: items 20-29 (start=20, end=30)
   *
   * FORMULA:
   * - startIndex = (currentPage - 1) * itemsPerPage
   * - endIndex = startIndex + itemsPerPage
   *
   * WHY useMemo?
   * - This calculation happens every render
   * - useMemo caches result until dependencies change
   * - Improves performance for large datasets
   */
  const currentItems = useMemo(() => {
    const startIndex = (currentPage - 1) * itemsPerPage;
    const endIndex = startIndex + itemsPerPage;

    // ✅ slice() doesn't mutate original array
    return allItems.slice(startIndex, endIndex);

    // 💡 slice(0, 10) returns items 0-9 (10 not included!)
  }, [currentPage, allItems, itemsPerPage]);

  /**
   * Change page handlers
   */
  const goToPage = (pageNumber) => {
    // ✅ Validate page number is within bounds
    if (pageNumber >= 1 && pageNumber <= totalPages) {
      setCurrentPage(pageNumber);

      // 💡 BONUS: Scroll to top when page changes
      window.scrollTo({ top: 0, behavior: 'smooth' });
    }
  };

  const goToPrevious = () => {
    if (currentPage > 1) {
      setCurrentPage(currentPage - 1);
    }
  };

  const goToNext = () => {
    if (currentPage < totalPages) {
      setCurrentPage(currentPage + 1);
    }
  };

  /**
   * Generate array of page numbers to show
   *
   * STRATEGY: Show first, last, current, and nearby pages
   * Example: [1] ... [4] [5] [6] ... [10]
   *
   * WHY: Don't show all 100 buttons if you have 100 pages!
   */
  const getPageNumbers = () => {
    const pages = [];
    const maxPagesToShow = 5; // Show max 5 page buttons

    if (totalPages <= maxPagesToShow) {
      // If total pages is small, show all pages
      for (let i = 1; i <= totalPages; i++) {
        pages.push(i);
      }
    } else {
      // Always show first page
      pages.push(1);

      // Calculate range around current page
      let startPage = Math.max(2, currentPage - 1);
      let endPage = Math.min(totalPages - 1, currentPage + 1);

      // Show ellipsis if gap between first and start
      if (startPage > 2) {
        pages.push('...');
      }

      // Show pages around current
      for (let i = startPage; i <= endPage; i++) {
        pages.push(i);
      }

      // Show ellipsis if gap between end and last
      if (endPage < totalPages - 1) {
        pages.push('...');
      }

      // Always show last page
      pages.push(totalPages);
    }

    return pages;
  };

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>📄 Pagination Example</h1>

      {/* Info bar */}
      <div
        style={{
          padding: '15px',
          backgroundColor: '#f5f5f5',
          borderRadius: '4px',
          marginBottom: '20px'
        }}
      >
        <p style={{ margin: '5px 0' }}>
          📊 Total Items: <strong>{allItems.length}</strong>
        </p>
        <p style={{ margin: '5px 0' }}>
          📄 Page: <strong>{currentPage}</strong> of <strong>{totalPages}</strong>
        </p>
        <p style={{ margin: '5px 0' }}>
          👁️ Showing: <strong>{(currentPage - 1) * itemsPerPage + 1}</strong> -{' '}
          <strong>
            {Math.min(currentPage * itemsPerPage, allItems.length)}
          </strong>
        </p>
      </div>

      {/* Items List */}
      <div style={{ marginBottom: '30px' }}>
        {currentItems.map((item) => (
          <div
            key={item.id}
            style={{
              padding: '15px',
              marginBottom: '10px',
              border: '1px solid #ddd',
              borderRadius: '4px',
              backgroundColor: 'white'
            }}
          >
            <div style={{ display: 'flex', justifyContent: 'space-between' }}>
              <div>
                <strong>{item.name}</strong>
                <p style={{ margin: '5px 0', color: '#666', fontSize: '14px' }}>
                  {item.description}
                </p>
              </div>
              <span
                style={{
                  padding: '4px 8px',
                  backgroundColor: '#e3f2fd',
                  borderRadius: '4px',
                  fontSize: '12px',
                  height: 'fit-content'
                }}
              >
                {item.category}
              </span>
            </div>
          </div>
        ))}
      </div>

      {/* Pagination Controls */}
      <div
        style={{
          display: 'flex',
          justifyContent: 'center',
          alignItems: 'center',
          gap: '5px',
          flexWrap: 'wrap'
        }}
      >
        {/* Previous Button */}
        <button
          onClick={goToPrevious}
          disabled={currentPage === 1} // ⚠️ Disable on first page
          style={{
            ...pageButtonStyle,
            opacity: currentPage === 1 ? 0.5 : 1,
            cursor: currentPage === 1 ? 'not-allowed' : 'pointer'
          }}
        >
          « Previous
        </button>

        {/* Page Number Buttons */}
        {getPageNumbers().map((page, index) => {
          // Handle ellipsis
          if (page === '...') {
            return (
              <span key={`ellipsis-${index}`} style={{ padding: '0 8px' }}>
                ...
              </span>
            );
          }

          // Regular page button
          return (
            <button
              key={page}
              onClick={() => goToPage(page)}
              style={{
                ...pageButtonStyle,
                backgroundColor: currentPage === page ? '#2196F3' : 'white',
                color: currentPage === page ? 'white' : '#333',
                fontWeight: currentPage === page ? 'bold' : 'normal'
              }}
            >
              {page}
            </button>
          );
        })}

        {/* Next Button */}
        <button
          onClick={goToNext}
          disabled={currentPage === totalPages} // ⚠️ Disable on last page
          style={{
            ...pageButtonStyle,
            opacity: currentPage === totalPages ? 0.5 : 1,
            cursor: currentPage === totalPages ? 'not-allowed' : 'pointer'
          }}
        >
          Next »
        </button>
      </div>

      {/* Quick Jump */}
      <div style={{ marginTop: '20px', textAlign: 'center' }}>
        <label style={{ marginRight: '10px' }}>Jump to page:</label>
        <input
          type="number"
          min="1"
          max={totalPages}
          value={currentPage}
          onChange={(e) => {
            const page = parseInt(e.target.value);
            if (page >= 1 && page <= totalPages) {
              goToPage(page);
            }
          }}
          style={{
            padding: '5px 10px',
            border: '1px solid #ddd',
            borderRadius: '4px',
            width: '60px'
          }}
        />
      </div>
    </div>
  );
}

const pageButtonStyle = {
  padding: '8px 12px',
  border: '1px solid #ddd',
  borderRadius: '4px',
  backgroundColor: 'white',
  cursor: 'pointer',
  fontSize: '14px',
  transition: 'all 0.2s'
};

export default Pagination;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. Array Slicing:
 *    slice(start, end) - extracts elements from start to end (end not included)
 *    - Does NOT mutate original array
 *    - Returns new array
 *    - Negative indices count from end: slice(-3) = last 3 items
 *
 * 2. Pagination Math:
 *    Total Pages = Math.ceil(totalItems / itemsPerPage)
 *    Start Index = (currentPage - 1) × itemsPerPage
 *    End Index = startIndex + itemsPerPage
 *
 *    EXAMPLE (10 items per page):
 *    Page 1: slice(0, 10)   → items 0-9
 *    Page 2: slice(10, 20)  → items 10-19
 *    Page 3: slice(20, 30)  → items 20-29
 *
 * 3. useMemo Hook:
 *    PURPOSE: Cache expensive calculations
 *    SYNTAX: const value = useMemo(() => calculation, [deps])
 *
 *    WHEN TO USE:
 *    ✅ Expensive calculations (filtering, sorting large arrays)
 *    ✅ Creating objects/arrays that are passed as props
 *    ✅ Complex transformations
 *
 *    WHEN NOT TO USE:
 *    ❌ Simple calculations (addition, string concat)
 *    ❌ Already fast operations
 *    ❌ Premature optimization
 *
 * 4. Disabled Buttons:
 *    <button disabled={condition}>
 *    - Prevents clicking
 *    - Usually styled with reduced opacity
 *    - cursor: not-allowed for UX
 *
 * 5. Array.from():
 *    Creates array from array-like or iterable object
 *    Array.from({ length: 5 }, (_, i) => i) → [0, 1, 2, 3, 4]
 *    Useful for generating sequences
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Off-by-one errors
 * SYMPTOM: Missing last item or showing too many
 * ❌ const pages = Math.floor(total / perPage); // Loses remainder!
 * ✅ const pages = Math.ceil(total / perPage);
 *
 * BUG 2: Zero-indexed vs one-indexed
 * SYMPTOM: Wrong items shown on each page
 * ❌ const start = currentPage * itemsPerPage; // Page 1 starts at 10!
 * ✅ const start = (currentPage - 1) * itemsPerPage; // Page 1 starts at 0
 * WHY: Arrays are 0-indexed but pages are 1-indexed
 *
 * BUG 3: Can click disabled buttons
 * SYMPTOM: Page goes out of bounds
 * ✅ Add validation: if (page >= 1 && page <= totalPages)
 * ✅ Use disabled attribute on button
 *
 * BUG 4: Last page shows empty
 * SYMPTOM: Page 5 exists but shows no items
 * CHECK: Is totalPages calculated correctly?
 * ✅ Math.ceil ensures last page exists even if partially full
 *
 * BUG 5: Re-rendering entire list
 * SYMPTOM: Performance issues with large lists
 * ✅ Use useMemo for currentItems calculation
 * ✅ Use React.memo for list items
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Total pages: Math.ceil(total / perPage)
 * - Start index: (page - 1) * perPage
 * - slice(start, end): Get page items
 * - Disable prev on page 1, next on last page
 * - Always validate page number is in bounds (1 to totalPages)
 * - useMemo for expensive calculations
 * - Pages are 1-indexed, arrays are 0-indexed
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Items per page selector (10, 25, 50, 100)
 * - First/Last page buttons
 * - Show page input for direct jump
 * - URL parameters (?page=3)
 * - Keyboard shortcuts (arrow keys)
 * - Loading state while fetching page
 */
```

### 🎯 Interview Tips for Pagination
- **Time**: 15-20 minutes
- **What to say**: "I'll slice the array based on current page. Total pages will be ceiling of total items divided by items per page."
- **Show off**:
  - Add page size selector
  - Add first/last page buttons
  - Handle URL parameters
- **Edge cases to mention**:
  - Empty data array
  - Only one page of data
  - Large number of pages (truncate page numbers)
  - Validation for page jumps

---

## Q6: Modal/Popup Component

### 🎯 What They're Testing
- Conditional rendering (show/hide)
- Portal API (render outside parent)
- Event handling (close on backdrop click)
- Accessibility (focus trap, keyboard)
- CSS positioning (fixed, centered)

### 🧠 Thinking Approach
```
1. What changes? → Modal open/closed state
2. Where to render? → Outside root (use Portal)
3. How to close? → Close button, backdrop click, Escape key
4. How to center? → Fixed position + flexbox or transform
5. Accessibility? → Focus trap, aria attributes
```

### 📊 Modal Structure Diagram

```mermaid
graph TB
    A[App Component] --> B[Button: Open Modal]
    B --> C[Click event]
    C --> D[setIsOpen true]
    D --> E[Modal Component]

    E --> F[ReactDOM.createPortal]
    F --> G[Renders to document.body]

    E --> H[Backdrop overlay]
    E --> I[Modal content]

    H --> J[Click → Close]
    I --> K[Close button → Close]
    I --> L[Escape key → Close]

    style G fill:#FFD700
    style E fill:#90EE90
```

### ✅ Complete Code Solution

```jsx
import React, { useState, useEffect, useRef } from 'react';
import ReactDOM from 'react-dom';

/**
 * MODAL/POPUP COMPONENT - Portal rendering & event handling
 *
 * KEY CONCEPTS:
 * 1. React Portal: Render component outside parent DOM hierarchy
 * 2. Conditional Rendering: Show/hide modal based on state
 * 3. Event Handling: Multiple ways to close (button, backdrop, ESC)
 * 4. useEffect: Add/remove event listeners
 * 5. useRef: Focus management
 * 6. Accessibility: Focus trap, aria attributes, keyboard navigation
 *
 * WHY PORTAL?
 * - Modal should render at top level (not nested in parent)
 * - Avoids CSS stacking context issues (z-index)
 * - Backdrop can cover entire screen
 *
 * WHEN TO USE: Dialogs, alerts, confirmations, forms, image lightbox
 */

/**
 * MODAL COMPONENT
 *
 * PROPS:
 * - isOpen: Boolean to control visibility
 * - onClose: Function to call when modal should close
 * - children: Content to render inside modal
 * - title: Optional modal title
 */
function Modal({ isOpen, onClose, children, title }) {
  const modalRef = useRef(null);

  /**
   * Close modal when Escape key is pressed
   *
   * WHY useEffect?
   * - Need to add event listener when modal opens
   * - Need to remove event listener when modal closes (cleanup)
   * - Prevents memory leaks
   */
  useEffect(() => {
    const handleEscape = (e) => {
      if (e.key === 'Escape') {
        onClose();
      }
    };

    // ✅ Only add listener if modal is open
    if (isOpen) {
      document.addEventListener('keydown', handleEscape);

      // ⚠️ ACCESSIBILITY: Focus modal when it opens
      if (modalRef.current) {
        modalRef.current.focus();
      }

      // 💡 BONUS: Prevent body scroll when modal is open
      document.body.style.overflow = 'hidden';
    }

    // ⚠️ CLEANUP: Remove listener and restore scroll
    return () => {
      document.removeEventListener('keydown', handleEscape);
      document.body.style.overflow = 'unset';
    };
  }, [isOpen, onClose]);

  /**
   * Close modal when clicking backdrop (outside content)
   *
   * IMPORTANT: Don't close when clicking modal content itself!
   */
  const handleBackdropClick = (e) => {
    // ✅ Check if click was on backdrop, not modal content
    if (e.target === e.currentTarget) {
      onClose();
    }
    // 💡 e.target = element that was clicked
    // 💡 e.currentTarget = element that has the listener (backdrop)
  };

  // ❌ Don't render anything if modal is closed
  if (!isOpen) return null;

  /**
   * ReactDOM.createPortal(child, container)
   *
   * PARAMETERS:
   * - child: React element to render
   * - container: DOM node to render into
   *
   * WHY: Renders modal at document.body level, not inside parent
   * RESULT: <div id="root">...</div> <div class="modal">...</div>
   */
  return ReactDOM.createPortal(
    // ⚠️ Backdrop - covers entire screen
    <div
      style={backdropStyle}
      onClick={handleBackdropClick} // Close on backdrop click
    >
      {/* Modal Content */}
      <div
        ref={modalRef}
        tabIndex={-1} // Make div focusable for accessibility
        style={modalStyle}
        role="dialog" // ⚠️ ACCESSIBILITY: Screen readers know it's a dialog
        aria-modal="true" // ⚠️ ACCESSIBILITY: Indicates modal behavior
        aria-labelledby={title ? 'modal-title' : undefined}
        onClick={(e) => e.stopPropagation()} // ⚠️ Prevent backdrop close
      >
        {/* Header with close button */}
        <div style={headerStyle}>
          {title && <h2 id="modal-title" style={{ margin: 0 }}>{title}</h2>}
          <button
            onClick={onClose}
            style={closeButtonStyle}
            aria-label="Close modal" // ⚠️ ACCESSIBILITY
          >
            ✕
          </button>
        </div>

        {/* Body content */}
        <div style={bodyStyle}>
          {children}
        </div>

        {/* Footer (optional - can be passed as children) */}
      </div>
    </div>,
    document.body // ⚠️ Render to body, not parent component
  );
}

/**
 * EXAMPLE APP USING MODAL
 */
function ModalExample() {
  const [isModalOpen, setIsModalOpen] = useState(false);
  const [modalType, setModalType] = useState('info');

  const openModal = (type) => {
    setModalType(type);
    setIsModalOpen(true);
  };

  const closeModal = () => {
    setIsModalOpen(false);
  };

  // Different modal content based on type
  const getModalContent = () => {
    switch (modalType) {
      case 'info':
        return (
          <div>
            <p>This is an informational modal!</p>
            <p>You can close it by:</p>
            <ul>
              <li>Clicking the ✕ button</li>
              <li>Clicking outside the modal (backdrop)</li>
              <li>Pressing the Escape key</li>
            </ul>
          </div>
        );
      case 'form':
        return (
          <div>
            <p>This modal contains a form:</p>
            <form onSubmit={(e) => { e.preventDefault(); alert('Form submitted!'); closeModal(); }}>
              <div style={{ marginBottom: '15px' }}>
                <label style={{ display: 'block', marginBottom: '5px' }}>Name:</label>
                <input
                  type="text"
                  style={{
                    width: '100%',
                    padding: '8px',
                    border: '1px solid #ddd',
                    borderRadius: '4px'
                  }}
                />
              </div>
              <div style={{ marginBottom: '15px' }}>
                <label style={{ display: 'block', marginBottom: '5px' }}>Email:</label>
                <input
                  type="email"
                  style={{
                    width: '100%',
                    padding: '8px',
                    border: '1px solid #ddd',
                    borderRadius: '4px'
                  }}
                />
              </div>
              <button
                type="submit"
                style={{
                  padding: '10px 20px',
                  backgroundColor: '#4CAF50',
                  color: 'white',
                  border: 'none',
                  borderRadius: '4px',
                  cursor: 'pointer'
                }}
              >
                Submit
              </button>
            </form>
          </div>
        );
      case 'confirm':
        return (
          <div>
            <p>Are you sure you want to delete this item?</p>
            <p style={{ color: '#f44336', fontSize: '14px' }}>
              ⚠️ This action cannot be undone.
            </p>
            <div style={{ display: 'flex', gap: '10px', marginTop: '20px' }}>
              <button
                onClick={() => { alert('Deleted!'); closeModal(); }}
                style={{
                  padding: '10px 20px',
                  backgroundColor: '#f44336',
                  color: 'white',
                  border: 'none',
                  borderRadius: '4px',
                  cursor: 'pointer'
                }}
              >
                Delete
              </button>
              <button
                onClick={closeModal}
                style={{
                  padding: '10px 20px',
                  backgroundColor: '#9E9E9E',
                  color: 'white',
                  border: 'none',
                  borderRadius: '4px',
                  cursor: 'pointer'
                }}
              >
                Cancel
              </button>
            </div>
          </div>
        );
      default:
        return <p>Modal content</p>;
    }
  };

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>🪟 Modal/Popup Example</h1>
      <p>Click buttons below to open different types of modals:</p>

      <div style={{ display: 'flex', gap: '10px', marginTop: '20px', flexWrap: 'wrap' }}>
        <button onClick={() => openModal('info')} style={triggerButtonStyle}>
          Info Modal
        </button>
        <button onClick={() => openModal('form')} style={triggerButtonStyle}>
          Form Modal
        </button>
        <button onClick={() => openModal('confirm')} style={triggerButtonStyle}>
          Confirmation Modal
        </button>
      </div>

      {/* Modal Component */}
      <Modal
        isOpen={isModalOpen}
        onClose={closeModal}
        title={
          modalType === 'info' ? 'Information' :
          modalType === 'form' ? 'User Form' :
          'Confirm Action'
        }
      >
        {getModalContent()}
      </Modal>

      {/* Page content continues... */}
      <div style={{ marginTop: '40px' }}>
        <h2>Page Content</h2>
        <p>This is the main page content. When modal opens, you can't interact with this.</p>
        <p>Lorem ipsum dolor sit amet, consectetur adipiscing elit.</p>
      </div>
    </div>
  );
}

// Styles
const backdropStyle = {
  position: 'fixed',
  top: 0,
  left: 0,
  right: 0,
  bottom: 0,
  backgroundColor: 'rgba(0, 0, 0, 0.5)', // Semi-transparent black
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',
  zIndex: 1000, // Ensure modal is on top
  animation: 'fadeIn 0.2s ease-in' // Smooth appearance
};

const modalStyle = {
  backgroundColor: 'white',
  borderRadius: '8px',
  maxWidth: '500px',
  width: '90%',
  maxHeight: '80vh',
  overflow: 'auto', // Scroll if content is too long
  boxShadow: '0 4px 20px rgba(0, 0, 0, 0.3)',
  animation: 'slideIn 0.3s ease-out',
  outline: 'none' // Remove default focus outline (we'll add custom one)
};

const headerStyle = {
  display: 'flex',
  justifyContent: 'space-between',
  alignItems: 'center',
  padding: '20px',
  borderBottom: '1px solid #eee'
};

const closeButtonStyle = {
  background: 'none',
  border: 'none',
  fontSize: '24px',
  cursor: 'pointer',
  color: '#999',
  padding: '0',
  width: '30px',
  height: '30px',
  display: 'flex',
  alignItems: 'center',
  justifyContent: 'center',
  borderRadius: '4px',
  transition: 'all 0.2s'
};

const bodyStyle = {
  padding: '20px'
};

const triggerButtonStyle = {
  padding: '12px 24px',
  fontSize: '16px',
  backgroundColor: '#2196F3',
  color: 'white',
  border: 'none',
  borderRadius: '4px',
  cursor: 'pointer',
  transition: 'all 0.2s'
};

export default ModalExample;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. React Portal:
 *    ReactDOM.createPortal(child, domNode)
 *    - Renders child at different location in DOM
 *    - React tree hierarchy stays the same (props, context work)
 *    - DOM hierarchy is different
 *
 *    USE CASES:
 *    - Modals/Dialogs
 *    - Tooltips
 *    - Dropdowns
 *    - Notifications
 *
 * 2. Event Propagation:
 *    e.stopPropagation() - Stops event from bubbling to parent
 *    e.preventDefault() - Prevents default browser behavior
 *
 *    MODAL SCENARIO:
 *    Backdrop has onClick → close modal
 *    Modal content has onClick + stopPropagation → don't close
 *    Result: Click outside closes, click inside doesn't
 *
 * 3. Event Target vs CurrentTarget:
 *    e.target - Element that triggered the event (where click happened)
 *    e.currentTarget - Element that has the listener (where handler is attached)
 *
 *    EXAMPLE:
 *    <div onClick={handler}>      ← currentTarget
 *      <button>Click</button>     ← target (if button clicked)
 *    </div>
 *
 * 4. Accessibility Best Practices:
 *    - role="dialog" - Screen reader announces as dialog
 *    - aria-modal="true" - Indicates modal behavior
 *    - aria-labelledby - Links to title element
 *    - tabIndex={-1} - Makes div focusable programmatically
 *    - Focus management - Auto-focus modal on open
 *    - Keyboard support - ESC to close
 *    - Prevent body scroll - Can't scroll page behind modal
 *
 * 5. CSS for Centering:
 *    METHOD 1 - Flexbox (what we used):
 *    display: flex;
 *    align-items: center;
 *    justify-content: center;
 *
 *    METHOD 2 - Absolute + Transform:
 *    position: absolute;
 *    top: 50%;
 *    left: 50%;
 *    transform: translate(-50%, -50%);
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Modal closes when clicking inside
 * SYMPTOM: Clicking anywhere in modal closes it
 * ❌ <div onClick={onClose}>{content}</div>
 * ✅ Add stopPropagation to modal content, or check e.target === e.currentTarget
 * CODE:
 * const handleBackdropClick = (e) => {
 *   if (e.target === e.currentTarget) onClose();
 * };
 *
 * BUG 2: Can scroll page behind modal
 * SYMPTOM: Page scrolls while modal is open (bad UX)
 * ✅ document.body.style.overflow = 'hidden' when open
 * ✅ Restore in cleanup: document.body.style.overflow = 'unset'
 *
 * BUG 3: ESC listener not removed
 * SYMPTOM: Memory leak, console errors
 * ✅ Return cleanup function from useEffect
 * CODE:
 * return () => document.removeEventListener('keydown', handler);
 *
 * BUG 4: Modal behind other elements
 * SYMPTOM: Modal appears under page content
 * ✅ Add high z-index: zIndex: 1000
 * ✅ Use Portal to render at body level
 *
 * BUG 5: Focus not managed
 * SYMPTOM: Tab key focuses elements behind modal
 * ✅ Add tabIndex={-1} to modal div
 * ✅ Call modalRef.current.focus() on open
 * ✅ Implement focus trap (advanced)
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Use ReactDOM.createPortal(child, document.body)
 * - Three close methods: button, backdrop (check e.target), ESC key
 * - useEffect for ESC listener, cleanup to remove
 * - stopPropagation on modal content to prevent backdrop close
 * - Prevent body scroll: document.body.style.overflow = 'hidden'
 * - Accessibility: role="dialog", aria-modal, focus management
 * - Fixed positioning + flexbox for centering
 * - Conditional render: if (!isOpen) return null
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Animation on open/close (CSS transitions or Framer Motion)
 * - Focus trap (trap tab key inside modal)
 * - Modal sizes (small, medium, large)
 * - Stacked modals (modal opens another modal)
 * - Confirmation before close if form is dirty
 */
```

### 🎯 Interview Tips for Modal
- **Time**: 20-25 minutes
- **What to say**: "I'll use React Portal to render the modal at document.body level to avoid z-index issues. I'll support three ways to close: close button, backdrop click, and Escape key."
- **Show off**:
  - Add animations
  - Implement focus trap
  - Add modal sizes prop
- **Edge cases to mention**:
  - Stacked modals
  - Long content (scrolling)
  - Mobile responsiveness
  - Accessibility (keyboard navigation)

---

## 🎓 Phase 2 Summary & Common Mistakes

### What You Learned
✅ useEffect for side effects and cleanup
✅ Debouncing for performance
✅ API calls with loading/error states
✅ useMemo for optimization
✅ React Portal for modals
✅ Event propagation (stopPropagation)
✅ Accessibility attributes

### Common Mistakes in Phase 2

#### 1. **Not Cleaning Up useEffect**
```jsx
// ❌ WRONG - Memory leak!
useEffect(() => {
  document.addEventListener('keydown', handler);
}, []);

// ✅ RIGHT
useEffect(() => {
  document.addEventListener('keydown', handler);
  return () => document.removeEventListener('keydown', handler);
}, []);
```

#### 2. **Async Directly in useEffect**
```jsx
// ❌ WRONG
useEffect(async () => {
  const data = await fetch(url);
}, []);

// ✅ RIGHT
useEffect(() => {
  const fetchData = async () => {
    const data = await fetch(url);
  };
  fetchData();
}, []);
```

#### 3. **Not Handling Loading/Error States**
```jsx
// ❌ WRONG - Bad UX
const [data, setData] = useState([]);

// ✅ RIGHT - Track all states
const [data, setData] = useState([]);
const [loading, setLoading] = useState(false);
const [error, setError] = useState(null);
```

### Before Moving to Phase 3
- [ ] Can you implement debouncing from scratch?
- [ ] Do you understand useEffect cleanup?
- [ ] Can you explain React Portal use case?
- [ ] Can you handle loading/error states properly?
- [ ] Can you optimize with useMemo?

---

# PHASE 3: ADVANCED (Recursive & Nested Structures)

Phase 3 covers the **most challenging** interview questions involving **recursion** and **nested data structures**. These are typically asked by top companies. Take your time to understand the recursive pattern!

---

## Q7: Nested Comments (Reddit-Style)

### 🎯 What They're Testing
- **Recursive components** (component calling itself)
- Nested data structures
- State management in recursion
- Add/delete in nested structures
- Understanding of component composition

### 🧠 Thinking Approach
```
1. What's the structure? → Tree (each comment can have child comments)
2. How to represent? → Object with children array
3. How to render nested items? → Recursion (component calls itself)
4. Base case? → No children or empty children array
5. How to add reply? → Find comment by ID, add to its children
6. How to delete? → Find and remove from parent's children array
```

### 📊 Nested Comment Structure

```mermaid
graph TD
    A[Comment 1] --> B[Reply 1.1]
    A --> C[Reply 1.2]
    B --> D[Reply 1.1.1]
    B --> E[Reply 1.1.2]
    C --> F[Reply 1.2.1]

    G[Comment 2] --> H[Reply 2.1]

    style A fill:#90EE90
    style B fill:#87CEEB
    style D fill:#FFD700
```

### 📊 Recursion Flow

```mermaid
sequenceDiagram
    participant Main as CommentList
    participant C1 as Comment Component (depth 0)
    participant C2 as Comment Component (depth 1)
    participant C3 as Comment Component (depth 2)

    Main->>C1: Render top-level comment
    C1->>C1: Has children?
    C1->>C2: Yes → Recursively render child
    C2->>C2: Has children?
    C2->>C3: Yes → Recursively render child
    C3->>C3: Has children?
    C3->>C3: No → Stop (base case)
```

### ✅ Complete Code Solution

```jsx
import React, { useState } from 'react';

/**
 * NESTED COMMENTS - Recursive components & tree data structure
 *
 * KEY CONCEPTS:
 * 1. Recursion: Component renders itself for nested data
 * 2. Tree Structure: Parent-child relationship
 * 3. Base Case: Stop recursion when no children
 * 4. State in Recursion: Managing deeply nested state
 * 5. Tree Traversal: Finding nodes in nested structure
 *
 * RECURSION PATTERN:
 * function Component({ data }) {
 *   return (
 *     <div>
 *       {data.content}
 *       {data.children.map(child => (
 *         <Component data={child} /> // ← Calls itself!
 *       ))}
 *     </div>
 *   );
 * }
 *
 * WHEN TO USE: Comments, file trees, org charts, nested menus
 */

// Sample nested comment data
const initialComments = [
  {
    id: 1,
    author: 'Alice',
    text: 'This is a great article!',
    timestamp: '2 hours ago',
    replies: [
      {
        id: 2,
        author: 'Bob',
        text: 'I totally agree with you!',
        timestamp: '1 hour ago',
        replies: [
          {
            id: 3,
            author: 'Charlie',
            text: 'Me too! Very insightful.',
            timestamp: '30 min ago',
            replies: []
          }
        ]
      },
      {
        id: 4,
        author: 'Diana',
        text: 'Thanks for sharing your thoughts',
        timestamp: '45 min ago',
        replies: []
      }
    ]
  },
  {
    id: 5,
    author: 'Eve',
    text: 'Interesting perspective',
    timestamp: '3 hours ago',
    replies: [
      {
        id: 6,
        author: 'Frank',
        text: 'Could you elaborate?',
        timestamp: '2 hours ago',
        replies: []
      }
    ]
  }
];

/**
 * COMMENT COMPONENT (Recursive)
 *
 * This component calls itself to render nested replies!
 *
 * PROPS:
 * - comment: Comment object with { id, author, text, replies }
 * - onReply: Function to add reply
 * - onDelete: Function to delete comment
 * - depth: Current nesting level (for indentation)
 */
function Comment({ comment, onReply, onDelete, depth = 0 }) {
  const [showReplyBox, setShowReplyBox] = useState(false);
  const [replyText, setReplyText] = useState('');
  const [collapsed, setCollapsed] = useState(false);

  /**
   * Handle submitting a reply
   */
  const handleReply = (e) => {
    e.preventDefault();

    if (replyText.trim()) {
      onReply(comment.id, replyText);
      setReplyText('');
      setShowReplyBox(false);
    }
  };

  /**
   * Indentation based on nesting depth
   * WHY: Visual hierarchy shows parent-child relationship
   */
  const indentation = depth * 30; // 30px per level

  return (
    <div
      style={{
        marginLeft: `${indentation}px`,
        marginTop: '10px',
        borderLeft: depth > 0 ? '2px solid #e0e0e0' : 'none',
        paddingLeft: depth > 0 ? '15px' : '0'
      }}
    >
      {/* Comment Card */}
      <div
        style={{
          backgroundColor: '#f8f9fa',
          padding: '15px',
          borderRadius: '8px',
          marginBottom: '10px'
        }}
      >
        {/* Header */}
        <div style={{ display: 'flex', justifyContent: 'space-between', marginBottom: '8px' }}>
          <div>
            <strong>{comment.author}</strong>
            <span style={{ color: '#666', fontSize: '12px', marginLeft: '10px' }}>
              {comment.timestamp}
            </span>
          </div>
          <div style={{ display: 'flex', gap: '10px' }}>
            {/* Collapse button if has replies */}
            {comment.replies && comment.replies.length > 0 && (
              <button
                onClick={() => setCollapsed(!collapsed)}
                style={actionButtonStyle}
              >
                {collapsed ? `[+] Show ${comment.replies.length}` : '[-] Hide'}
              </button>
            )}
          </div>
        </div>

        {/* Comment Text */}
        <p style={{ margin: '10px 0', color: '#333' }}>
          {comment.text}
        </p>

        {/* Actions */}
        <div style={{ display: 'flex', gap: '15px', marginTop: '10px' }}>
          <button
            onClick={() => setShowReplyBox(!showReplyBox)}
            style={actionButtonStyle}
          >
            Reply
          </button>
          <button
            onClick={() => onDelete(comment.id)}
            style={{ ...actionButtonStyle, color: '#f44336' }}
          >
            Delete
          </button>
        </div>

        {/* Reply Input Box */}
        {showReplyBox && (
          <form onSubmit={handleReply} style={{ marginTop: '10px' }}>
            <textarea
              value={replyText}
              onChange={(e) => setReplyText(e.target.value)}
              placeholder="Write a reply..."
              style={{
                width: '100%',
                padding: '8px',
                borderRadius: '4px',
                border: '1px solid #ddd',
                resize: 'vertical',
                minHeight: '60px'
              }}
            />
            <div style={{ display: 'flex', gap: '10px', marginTop: '8px' }}>
              <button type="submit" style={submitButtonStyle}>
                Submit
              </button>
              <button
                type="button"
                onClick={() => {
                  setShowReplyBox(false);
                  setReplyText('');
                }}
                style={cancelButtonStyle}
              >
                Cancel
              </button>
            </div>
          </form>
        )}
      </div>

      {/* 🔄 RECURSION: Render child comments */}
      {/*
        ⚠️ THIS IS THE KEY PART!
        - Component calls itself for each reply
        - Passes depth + 1 for indentation
        - This creates the nested structure
      */}
      {!collapsed && comment.replies && comment.replies.length > 0 && (
        <div>
          {comment.replies.map((reply) => (
            <Comment
              key={reply.id}  // ⚠️ Always need unique key
              comment={reply}  // Pass child comment
              onReply={onReply}
              onDelete={onDelete}
              depth={depth + 1}  // ⚠️ Increment depth for indentation
            />
            // ☝️ This is recursion! Comment component renders Comment component
          ))}
        </div>
      )}
    </div>
  );
}

/**
 * MAIN COMPONENT: Manages comment state
 */
function NestedComments() {
  const [comments, setComments] = useState(initialComments);
  const [newCommentText, setNewCommentText] = useState('');

  /**
   * Add a top-level comment
   */
  const addTopLevelComment = (e) => {
    e.preventDefault();

    if (newCommentText.trim()) {
      const newComment = {
        id: Date.now(), // Simple ID generation
        author: 'You',
        text: newCommentText,
        timestamp: 'Just now',
        replies: []
      };

      setComments([...comments, newComment]);
      setNewCommentText('');
    }
  };

  /**
   * Add reply to a specific comment (by ID)
   *
   * CHALLENGE: Need to find comment deep in nested structure!
   *
   * SOLUTION: Recursive function to traverse tree
   */
  const addReply = (parentId, replyText) => {
    const newReply = {
      id: Date.now(),
      author: 'You',
      text: replyText,
      timestamp: 'Just now',
      replies: []
    };

    /**
     * Recursive function to add reply to correct parent
     *
     * HOW IT WORKS:
     * 1. Check if current comment is the parent we're looking for
     * 2. If yes, add reply to its children
     * 3. If no, recursively search in its children
     * 4. Return updated comment tree
     */
    const addReplyRecursive = (commentsList) => {
      return commentsList.map((comment) => {
        // Found the parent comment!
        if (comment.id === parentId) {
          return {
            ...comment,
            replies: [...comment.replies, newReply]
          };
        }

        // Not the parent, search in children
        if (comment.replies && comment.replies.length > 0) {
          return {
            ...comment,
            replies: addReplyRecursive(comment.replies) // ← Recursive call
          };
        }

        // No children, return unchanged
        return comment;
      });
    };

    setComments(addReplyRecursive(comments));
  };

  /**
   * Delete comment by ID
   *
   * CHALLENGE: Need to remove from deeply nested array
   *
   * SOLUTION: Recursive filter
   */
  const deleteComment = (commentId) => {
    /**
     * Recursive function to delete comment
     *
     * HOW IT WORKS:
     * 1. Filter out comment with matching ID
     * 2. For remaining comments, recursively filter their children
     * 3. Return updated tree
     */
    const deleteRecursive = (commentsList) => {
      return commentsList
        .filter((comment) => comment.id !== commentId) // Remove if ID matches
        .map((comment) => ({
          ...comment,
          replies: comment.replies ? deleteRecursive(comment.replies) : [] // Recurse
        }));
    };

    setComments(deleteRecursive(comments));
  };

  /**
   * Count total comments (including nested)
   * Another example of recursion!
   */
  const countComments = (commentsList) => {
    return commentsList.reduce((total, comment) => {
      // Count this comment + all its replies (recursively)
      return total + 1 + countComments(comment.replies || []);
    }, 0);
  };

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>💬 Nested Comments (Reddit-style)</h1>
      <p style={{ color: '#666' }}>
        Total comments: <strong>{countComments(comments)}</strong>
      </p>

      {/* Add top-level comment */}
      <form onSubmit={addTopLevelComment} style={{ marginBottom: '30px' }}>
        <textarea
          value={newCommentText}
          onChange={(e) => setNewCommentText(e.target.value)}
          placeholder="Add a comment..."
          style={{
            width: '100%',
            padding: '10px',
            borderRadius: '4px',
            border: '1px solid #ddd',
            resize: 'vertical',
            minHeight: '80px'
          }}
        />
        <button type="submit" style={{ ...submitButtonStyle, marginTop: '10px' }}>
          Post Comment
        </button>
      </form>

      {/* Render all comments (recursively) */}
      {comments.length === 0 ? (
        <p style={{ textAlign: 'center', color: '#999', padding: '40px' }}>
          No comments yet. Be the first to comment!
        </p>
      ) : (
        <div>
          {comments.map((comment) => (
            <Comment
              key={comment.id}
              comment={comment}
              onReply={addReply}
              onDelete={deleteComment}
              depth={0} // Top-level comments start at depth 0
            />
          ))}
        </div>
      )}
    </div>
  );
}

// Styles
const actionButtonStyle = {
  background: 'none',
  border: 'none',
  color: '#2196F3',
  cursor: 'pointer',
  fontSize: '14px',
  padding: '0'
};

const submitButtonStyle = {
  padding: '8px 16px',
  backgroundColor: '#4CAF50',
  color: 'white',
  border: 'none',
  borderRadius: '4px',
  cursor: 'pointer',
  fontSize: '14px'
};

const cancelButtonStyle = {
  padding: '8px 16px',
  backgroundColor: '#9E9E9E',
  color: 'white',
  border: 'none',
  borderRadius: '4px',
  cursor: 'pointer',
  fontSize: '14px'
};

export default NestedComments;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. Recursion Basics:
 *    DEFINITION: Function/component that calls itself
 *
 *    REQUIREMENTS:
 *    - Base case (when to stop)
 *    - Recursive case (call itself with simpler input)
 *    - Progress toward base case
 *
 *    IN REACT:
 *    function TreeNode({ node }) {
 *      return (
 *        <div>
 *          {node.value}
 *          {node.children.map(child => (
 *            <TreeNode node={child} /> // Recursive!
 *          ))}
 *        </div>
 *      );
 *    }
 *
 * 2. When to Use Recursion:
 *    ✅ Tree structures (comments, file systems, org charts)
 *    ✅ Nested menus/navigation
 *    ✅ Unknown depth of nesting
 *    ✅ Hierarchical data
 *
 *    ❌ Flat lists (use map)
 *    ❌ Known fixed depth (use manual nesting)
 *    ❌ Very deep trees (can hit stack limit, use iteration)
 *
 * 3. Recursive State Updates:
 *    Can't directly mutate nested state!
 *
 *    PATTERN: Create new tree with changes
 *    const updateRecursive = (items) => {
 *      return items.map(item => {
 *        if (item.id === targetId) {
 *          return { ...item, updated: true }; // Update
 *        }
 *        return {
 *          ...item,
 *          children: updateRecursive(item.children) // Recurse
 *        };
 *      });
 *    };
 *
 * 4. Tree Traversal Patterns:
 *
 *    FIND (return when found):
 *    const find = (items, id) => {
 *      for (let item of items) {
 *        if (item.id === id) return item;
 *        const found = find(item.children, id);
 *        if (found) return found;
 *      }
 *      return null;
 *    };
 *
 *    MAP (transform all):
 *    const mapTree = (items, fn) => {
 *      return items.map(item => ({
 *        ...fn(item),
 *        children: mapTree(item.children, fn)
 *      }));
 *    };
 *
 *    FILTER (remove matching):
 *    const filterTree = (items, predicate) => {
 *      return items
 *        .filter(predicate)
 *        .map(item => ({
 *          ...item,
 *          children: filterTree(item.children, predicate)
 *        }));
 *    };
 *
 * 5. Depth Tracking:
 *    Pass depth as prop to track nesting level
 *    Use for: indentation, max depth limits, styling
 *
 *    <Comment comment={c} depth={0} />
 *      <Comment comment={c.reply} depth={1} />
 *        <Comment comment={c.reply.reply} depth={2} />
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Infinite recursion
 * SYMPTOM: "Maximum call stack exceeded"
 * ❌ No base case, or base case never reached
 * ✅ Always check: if (!children || children.length === 0) return;
 *
 * BUG 2: State not updating in nested structure
 * SYMPTOM: Changes don't reflect
 * ❌ Mutating nested objects directly
 * ✅ Create new objects at every level:
 *    return { ...comment, replies: updatedReplies };
 *
 * BUG 3: Missing keys in recursive lists
 * SYMPTOM: React warning about keys
 * ✅ Add key to each recursively rendered component:
 *    {items.map(item => <Component key={item.id} ... />)}
 *
 * BUG 4: Reply added to wrong parent
 * SYMPTOM: Reply appears under different comment
 * ✅ Double-check ID matching logic in recursive function
 * ✅ Use debugger or console.log to trace recursion
 *
 * BUG 5: Performance issues with deep trees
 * SYMPTOM: Slow rendering, laggy interactions
 * ✅ Use React.memo on recursive component
 * ✅ Implement virtualization for very deep trees
 * ✅ Lazy load collapsed branches
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Recursion: Component renders itself for children
 * - Base case: if (!children || !children.length) return;
 * - Always pass depth for indentation: depth={depth + 1}
 * - Recursive state update: map through array, update match, recurse on children
 * - Recursive delete: filter out match, recurse on remaining
 * - Don't forget keys in recursive map()
 * - Create new objects at every level (immutability)
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Voting (upvote/downvote)
 * - Edit comment
 * - Load more replies (pagination for replies)
 * - Limit max nesting depth
 * - Highlight new comments
 * - Sort comments (by date, votes)
 */
```

### 🎯 Interview Tips for Nested Comments
- **Time**: 25-30 minutes
- **What to say**: "I'll use a recursive component that calls itself for each reply. The base case is when there are no replies."
- **Show off**:
  - Add edit functionality
  - Add voting system
  - Implement max depth limit
- **Edge cases to mention**:
  - Very deep nesting (performance)
  - Deleting comment with children
  - Infinite recursion prevention
  - Empty comments array

---

## Q8: File Explorer (Nested Folders)

### 🎯 What They're Testing
- Recursive folder structure
- CRUD operations in tree (Create, Read, Update, Delete)
- Expand/collapse state
- Icons for files vs folders
- Same recursion concepts as comments

### 🧠 Thinking Approach
```
1. Structure? → Tree (folders contain files/folders)
2. Difference from comments? → Files are leaves (no children)
3. How to add file/folder? → Find parent folder, add to items
4. How to delete? → Find and remove from parent's items
5. Expand/collapse? → Track open folders in state
```

### 📊 File System Structure

```mermaid
graph TD
    A[📁 root] --> B[📁 src]
    A --> C[📁 public]
    A --> D[📄 README.md]

    B --> E[📁 components]
    B --> F[📄 index.js]

    E --> G[📄 Header.jsx]
    E --> H[📄 Footer.jsx]

    C --> I[📄 index.html]

    style A fill:#FFD700
    style B fill:#87CEEB
    style E fill:#87CEEB
    style C fill:#87CEEB
    style D fill:#90EE90
    style F fill:#90EE90
```

### ✅ Complete Code Solution

```jsx
import React, { useState } from 'react';

/**
 * FILE EXPLORER - Recursive tree structure with CRUD operations
 *
 * KEY CONCEPTS:
 * Same as Nested Comments, but with:
 * - Files (leaf nodes) vs Folders (can have children)
 * - Different actions (create, rename, delete)
 * - Icons to differentiate types
 *
 * WHEN TO USE: File systems, folder structures, category trees
 */

// Initial file system structure
const initialFileSystem = {
  id: '1',
  name: 'root',
  isFolder: true,
  items: [
    {
      id: '2',
      name: 'src',
      isFolder: true,
      items: [
        {
          id: '3',
          name: 'components',
          isFolder: true,
          items: [
            { id: '4', name: 'Header.jsx', isFolder: false },
            { id: '5', name: 'Footer.jsx', isFolder: false }
          ]
        },
        { id: '6', name: 'index.js', isFolder: false },
        { id: '7', name: 'App.js', isFolder: false }
      ]
    },
    {
      id: '8',
      name: 'public',
      isFolder: true,
      items: [
        { id: '9', name: 'index.html', isFolder: false },
        { id: '10', name: 'favicon.ico', isFolder: false }
      ]
    },
    { id: '11', name: 'package.json', isFolder: false },
    { id: '12', name: 'README.md', isFolder: false }
  ]
};

/**
 * FILE/FOLDER COMPONENT (Recursive)
 */
function FileTreeItem({ item, onAdd, onDelete, onRename }) {
  const [isExpanded, setIsExpanded] = useState(true);
  const [showInput, setShowInput] = useState(false);
  const [newItemName, setNewItemName] = useState('');
  const [isAddingFolder, setIsAddingFolder] = useState(false);

  /**
   * Add new file or folder
   */
  const handleAdd = (e) => {
    e.preventDefault();

    if (newItemName.trim()) {
      onAdd(item.id, newItemName, isAddingFolder);
      setNewItemName('');
      setShowInput(false);
    }
  };

  /**
   * Show add input
   */
  const startAdding = (addFolder) => {
    setIsAddingFolder(addFolder);
    setShowInput(true);
    setIsExpanded(true); // Auto-expand when adding
  };

  return (
    <div style={{ marginLeft: '20px' }}>
      {/* Current file/folder */}
      <div
        style={{
          display: 'flex',
          alignItems: 'center',
          padding: '5px',
          cursor: item.isFolder ? 'pointer' : 'default',
          backgroundColor: '#f8f9fa',
          borderRadius: '4px',
          marginBottom: '5px',
          transition: 'all 0.2s'
        }}
        onMouseEnter={(e) => {
          e.currentTarget.style.backgroundColor = '#e9ecef';
        }}
        onMouseLeave={(e) => {
          e.currentTarget.style.backgroundColor = '#f8f9fa';
        }}
      >
        {/* Expand/collapse arrow (only for folders) */}
        {item.isFolder && (
          <span
            onClick={() => setIsExpanded(!isExpanded)}
            style={{
              marginRight: '8px',
              fontSize: '12px',
              userSelect: 'none',
              width: '15px'
            }}
          >
            {isExpanded ? '▼' : '▶'}
          </span>
        )}

        {/* Icon */}
        <span style={{ marginRight: '8px', fontSize: '18px' }}>
          {item.isFolder ? '📁' : '📄'}
        </span>

        {/* Name */}
        <span
          onClick={() => item.isFolder && setIsExpanded(!isExpanded)}
          style={{
            flex: 1,
            fontSize: '14px',
            fontWeight: item.isFolder ? 'bold' : 'normal'
          }}
        >
          {item.name}
        </span>

        {/* Actions (only for folders or top-level) */}
        {item.isFolder && (
          <div style={{ display: 'flex', gap: '5px', marginLeft: '10px' }}>
            <button
              onClick={() => startAdding(false)}
              style={iconButtonStyle}
              title="Add file"
            >
              📄+
            </button>
            <button
              onClick={() => startAdding(true)}
              style={iconButtonStyle}
              title="Add folder"
            >
              📁+
            </button>
          </div>
        )}

        {/* Delete button (not for root) */}
        {item.id !== '1' && (
          <button
            onClick={() => onDelete(item.id)}
            style={{ ...iconButtonStyle, color: '#f44336' }}
            title="Delete"
          >
            🗑️
          </button>
        )}
      </div>

      {/* Add new item input */}
      {showInput && (
        <div style={{ marginLeft: '43px', marginBottom: '5px' }}>
          <form onSubmit={handleAdd} style={{ display: 'flex', gap: '5px' }}>
            <span style={{ fontSize: '18px' }}>
              {isAddingFolder ? '📁' : '📄'}
            </span>
            <input
              type="text"
              value={newItemName}
              onChange={(e) => setNewItemName(e.target.value)}
              placeholder={isAddingFolder ? 'Folder name' : 'File name'}
              autoFocus
              style={{
                flex: 1,
                padding: '4px 8px',
                border: '1px solid #ddd',
                borderRadius: '4px',
                fontSize: '14px'
              }}
            />
            <button type="submit" style={smallButtonStyle}>
              ✓
            </button>
            <button
              type="button"
              onClick={() => {
                setShowInput(false);
                setNewItemName('');
              }}
              style={smallButtonStyle}
            >
              ✕
            </button>
          </form>
        </div>
      )}

      {/* 🔄 RECURSION: Render children (if folder is expanded) */}
      {item.isFolder && isExpanded && item.items && item.items.length > 0 && (
        <div style={{ marginLeft: '20px' }}>
          {item.items.map((childItem) => (
            <FileTreeItem
              key={childItem.id}
              item={childItem}
              onAdd={onAdd}
              onDelete={onDelete}
              onRename={onRename}
            />
          ))}
        </div>
      )}

      {/* Empty folder indicator */}
      {item.isFolder && isExpanded && (!item.items || item.items.length === 0) && (
        <div
          style={{
            marginLeft: '43px',
            color: '#999',
            fontSize: '12px',
            fontStyle: 'italic'
          }}
        >
          Empty folder
        </div>
      )}
    </div>
  );
}

/**
 * MAIN COMPONENT
 */
function FileExplorer() {
  const [fileSystem, setFileSystem] = useState(initialFileSystem);

  /**
   * Add file or folder to parent
   *
   * SAME RECURSIVE PATTERN as nested comments!
   */
  const handleAdd = (parentId, name, isFolder) => {
    const newItem = {
      id: Date.now().toString(),
      name,
      isFolder,
      items: isFolder ? [] : undefined // Folders have items array, files don't
    };

    const addRecursive = (item) => {
      if (item.id === parentId) {
        // Found parent folder, add new item
        return {
          ...item,
          items: [...(item.items || []), newItem]
        };
      }

      if (item.isFolder && item.items) {
        // Search in children
        return {
          ...item,
          items: item.items.map(addRecursive)
        };
      }

      return item;
    };

    setFileSystem(addRecursive(fileSystem));
  };

  /**
   * Delete file or folder
   *
   * SAME PATTERN: Recursive filter
   */
  const handleDelete = (itemId) => {
    const deleteRecursive = (item) => {
      if (!item.isFolder) return item;

      return {
        ...item,
        items: item.items
          .filter((child) => child.id !== itemId) // Remove matching item
          .map(deleteRecursive) // Recurse on remaining
      };
    };

    setFileSystem(deleteRecursive(fileSystem));
  };

  /**
   * Rename file or folder (bonus)
   */
  const handleRename = (itemId, newName) => {
    const renameRecursive = (item) => {
      if (item.id === itemId) {
        return { ...item, name: newName };
      }

      if (item.isFolder && item.items) {
        return {
          ...item,
          items: item.items.map(renameRecursive)
        };
      }

      return item;
    };

    setFileSystem(renameRecursive(fileSystem));
  };

  /**
   * Count total files and folders
   */
  const countItems = (item) => {
    if (!item.isFolder) return { files: 1, folders: 0 };

    const counts = (item.items || []).reduce(
      (acc, child) => {
        const childCounts = countItems(child);
        return {
          files: acc.files + childCounts.files,
          folders: acc.folders + childCounts.folders
        };
      },
      { files: 0, folders: 1 } // Count this folder
    );

    return counts;
  };

  const stats = countItems(fileSystem);

  return (
    <div style={{ maxWidth: '800px', margin: '50px auto', padding: '20px' }}>
      <h1>📁 File Explorer (Nested Structure)</h1>

      {/* Stats */}
      <div
        style={{
          padding: '15px',
          backgroundColor: '#f8f9fa',
          borderRadius: '4px',
          marginBottom: '20px'
        }}
      >
        <p style={{ margin: '5px 0' }}>
          📁 Folders: <strong>{stats.folders}</strong>
        </p>
        <p style={{ margin: '5px 0' }}>
          📄 Files: <strong>{stats.files}</strong>
        </p>
      </div>

      {/* Instructions */}
      <div
        style={{
          padding: '10px',
          backgroundColor: '#e3f2fd',
          borderRadius: '4px',
          marginBottom: '20px',
          fontSize: '14px'
        }}
      >
        <p style={{ margin: '5px 0' }}>💡 <strong>How to use:</strong></p>
        <ul style={{ margin: '5px 0', paddingLeft: '20px' }}>
          <li>Click folder name or arrow to expand/collapse</li>
          <li>Click 📄+ to add file, 📁+ to add folder</li>
          <li>Click 🗑️ to delete item</li>
        </ul>
      </div>

      {/* File tree */}
      <div
        style={{
          border: '1px solid #ddd',
          borderRadius: '4px',
          padding: '15px',
          backgroundColor: 'white'
        }}
      >
        <FileTreeItem
          item={fileSystem}
          onAdd={handleAdd}
          onDelete={handleDelete}
          onRename={handleRename}
        />
      </div>
    </div>
  );
}

// Styles
const iconButtonStyle = {
  background: 'none',
  border: 'none',
  cursor: 'pointer',
  fontSize: '14px',
  padding: '2px 5px',
  borderRadius: '3px',
  transition: 'background-color 0.2s'
};

const smallButtonStyle = {
  padding: '4px 8px',
  border: '1px solid #ddd',
  borderRadius: '4px',
  backgroundColor: 'white',
  cursor: 'pointer',
  fontSize: '12px'
};

export default FileExplorer;

/**
 * 🎓 LEARNING POINTS:
 *
 * 1. Differences from Nested Comments:
 *    - Files are LEAF nodes (no children)
 *    - Folders are BRANCH nodes (can have children)
 *    - Use `isFolder` flag to differentiate
 *    - Different icons/actions based on type
 *
 * 2. Expand/Collapse State:
 *    - Track per folder (component state)
 *    - OR track globally (object mapping id → isExpanded)
 *    - Default expanded vs collapsed
 *
 * 3. CRUD Operations in Tree:
 *    CREATE: Add to parent's items array (recursive find parent)
 *    READ: Recursive render
 *    UPDATE: Recursive map, update matching node
 *    DELETE: Recursive filter
 *
 * 4. File vs Folder Handling:
 *    if (item.isFolder) {
 *      // Folder logic: can expand, can add children
 *      return (
 *        <>
 *          <FolderView />
 *          {expanded && children.map(child => <TreeItem item={child} />)}
 *        </>
 *      );
 *    } else {
 *      // File logic: just display, no children
 *      return <FileView />;
 *    }
 *
 * 5. Performance Optimizations:
 *    - React.memo on FileTreeItem component
 *    - Only render expanded folders' children
 *    - Virtualize for very large trees
 *    - Debounce search/filter
 *
 * 🐛 COMMON BUGS & FIXES:
 *
 * BUG 1: Adding file to file (not folder)
 * SYMPTOM: Error or unexpected behavior
 * ✅ Only show "add" buttons for folders
 * ✅ Check if (item.isFolder) before adding
 *
 * BUG 2: Deleting folder doesn't delete children
 * SYMPTOM: Orphaned files
 * ✅ Filter removes entire subtree automatically
 * ✅ Optionally: confirm before deleting non-empty folder
 *
 * BUG 3: Undefined items array
 * SYMPTOM: Cannot read property 'map' of undefined
 * ✅ Initialize folders with items: []
 * ✅ Check: {items && items.map(...)}
 * ✅ Or: {(items || []).map(...)}
 *
 * BUG 4: New folder/file not showing
 * SYMPTOM: Added but not visible
 * ✅ Ensure parent folder is expanded
 * ✅ Auto-expand when adding
 *
 * BUG 5: Can't click to expand
 * SYMPTOM: Nothing happens on click
 * ✅ Ensure onClick on correct element
 * ✅ Don't forget to toggle state
 * ✅ Check event propagation (stopPropagation if needed)
 *
 * 💡 QUICK RECALL (Read this before interview):
 * - Same recursive pattern as nested comments
 * - isFolder flag to differentiate files from folders
 * - Files have no children (leaf nodes)
 * - Folders have items array (branch nodes)
 * - Track expanded state per folder
 * - Recursive add: find parent, append to items
 * - Recursive delete: filter out matching ID + all children
 * - Use icons to show file vs folder
 * - Auto-expand parent when adding child
 *
 * 🎯 BONUS FEATURES (If time permits):
 * - Rename file/folder (inline editing)
 * - Search/filter files
 * - Drag and drop to move files
 * - File size and modification date
 * - Different icons for file types (.js, .css, etc.)
 * - Context menu (right-click)
 * - Breadcrumb navigation
 */
```

### 🎯 Interview Tips for File Explorer
- **Time**: 25-30 minutes
- **What to say**: "This is similar to nested comments, but files are leaf nodes and folders are branch nodes. I'll use the same recursive pattern."
- **Show off**:
  - Add rename functionality
  - Add search/filter
  - Different icons for file types
- **Edge cases to mention**:
  - Deleting non-empty folders
  - Adding file to file (should prevent)
  - Root folder deletion (should prevent)
  - Very deep folder structures

---


## 🎓 Phase 3 Summary & Mastery

### What You Learned
✅ Recursive components (component calling itself)
✅ Tree data structures
✅ Recursive state updates (map, filter in nested structures)
✅ Tree traversal (find, add, delete in deep nesting)
✅ Base case and recursive case
✅ Depth tracking for visual hierarchy

### The Recursive Pattern (Memorize This!)

```jsx
// TEMPLATE FOR ANY RECURSIVE COMPONENT
function RecursiveComponent({ data, depth = 0 }) {
  // BASE CASE: No children or empty children
  if (!data.children || data.children.length === 0) {
    return <LeafNode data={data} />;
  }

  // RECURSIVE CASE: Render this node + recurse on children
  return (
    <div style={{ marginLeft: depth * 20 }}>
      <CurrentNode data={data} />

      {/* RECURSION: Call self for each child */}
      {data.children.map(child => (
        <RecursiveComponent 
          key={child.id}
          data={child}
          depth={depth + 1}
        />
      ))}
    </div>
  );
}
```

### Common Mistakes in Phase 3

#### 1. **Forgetting Base Case**
```jsx
// ❌ WRONG - Infinite recursion!
function Comment({ comment }) {
  return (
    <div>
      {comment.text}
      {comment.replies.map(r => <Comment comment={r} />)}
    </div>
  );
}

// ✅ RIGHT - Has base case
function Comment({ comment }) {
  return (
    <div>
      {comment.text}
      {comment.replies && comment.replies.length > 0 && (
        comment.replies.map(r => <Comment comment={r} />)
      )}
    </div>
  );
}
```

#### 2. **Mutating Nested State**
```jsx
// ❌ WRONG - Mutates nested object
const addReply = (parentId, reply) => {
  const parent = findComment(parentId);
  parent.replies.push(reply); // Mutation!
  setComments(comments);
};

// ✅ RIGHT - Creates new objects at every level
const addReply = (parentId, reply) => {
  const addRecursive = (comments) => {
    return comments.map(comment => {
      if (comment.id === parentId) {
        return { ...comment, replies: [...comment.replies, reply] };
      }
      return { ...comment, replies: addRecursive(comment.replies) };
    });
  };
  setComments(addRecursive(comments));
};
```

#### 3. **Not Passing Depth**
```jsx
// ❌ WRONG - All items at same indentation
<Comment comment={reply} />

// ✅ RIGHT - Track depth for visual hierarchy
<Comment comment={reply} depth={depth + 1} />
```

### Before Moving Forward
- [ ] Can you explain recursion in your own words?
- [ ] Can you write a recursive component from scratch?
- [ ] Can you add/delete items in nested structure?
- [ ] Do you understand the base case concept?
- [ ] Can you debug infinite recursion?

---

# Mental Models & Thinking Approach

## 🧠 How to Approach ANY Machine Coding Question

When you get a machine coding question, follow this framework:

### 1. UNDERSTAND (2-3 minutes)
```
Questions to ask yourself/interviewer:
□ What is the final output? (UI, behavior)
□ What data changes? (identify state)
□ What actions can user take? (identify events)
□ Any edge cases mentioned? (empty, errors, limits)
□ Any performance concerns? (large data, frequent updates)
```

### 2. DESIGN DATA STRUCTURE (2-3 minutes)
```
□ What shape should state have?
  - Simple value? → useState(0)
  - List of items? → useState([])
  - Nested tree? → useState({ children: [] })

□ Single state or multiple?
  - Related data → single object
  - Independent → separate states

□ Example for Todo App:
  const [todos, setTodos] = useState([]);
  const [inputValue, setInputValue] = useState('');
  const [filter, setFilter] = useState('all');
```

### 3. IDENTIFY PATTERN (1-2 minutes)
```
□ Is this a known pattern?
  - List manipulation → map, filter, find
  - Toggle → boolean state
  - Conditional render → && or ternary
  - Nested data → recursion
  - Performance → debounce, memo
  - API → useEffect, loading/error states
  - Modal → portal
```

### 4. PLAN COMPONENTS (2-3 minutes)
```
□ Single component or multiple?
  - Small feature → single component
  - Reusable parts → separate components
  - Nested structure → recursive component

□ Example for File Explorer:
  - FileExplorer (main, manages state)
  - FileTreeItem (recursive, renders file/folder)
```

### 5. CODE (Most of time)
```
□ Start with structure:
  1. State declarations
  2. Event handlers
  3. Helper functions
  4. JSX render

□ Don't optimize too early!
  - First make it work
  - Then make it right
  - Finally make it fast
```

### 6. TEST & ITERATE (Last 5 minutes)
```
□ Manual testing:
  - Happy path (normal usage)
  - Edge cases (empty, max, errors)
  - User flow (multiple actions in sequence)

□ Improvements to mention:
  - Error handling
  - Loading states
  - Accessibility
  - Performance optimization
```

## 🎨 Mental Models for Common Patterns

### Pattern 1: List Operations
```
THINK: Array → New Array (immutability)

ADD:    [...items, newItem]
DELETE: items.filter(item => item.id !== deleteId)
UPDATE: items.map(item => item.id === updateId ? updated : item)
FIND:   items.find(item => item.id === targetId)
```

### Pattern 2: Toggle State
```
THINK: Opposite of current value

Single:   setIsOpen(!isOpen)
Better:   setIsOpen(prev => !prev)
Specific: setActiveId(activeId === id ? null : id)
```

### Pattern 3: Form Handling
```
THINK: State = Source of Truth

CONTROLLED:
  value={inputValue}
  onChange={(e) => setInputValue(e.target.value)}

SUBMIT:
  onSubmit={(e) => {
    e.preventDefault();
    // handle data
  }}
```

### Pattern 4: Conditional Rendering
```
THINK: What to show when?

SHOW IF TRUE:
  {condition && <Component />}

SHOW A OR B:
  {condition ? <A /> : <B />}

SHOW A, B, OR C:
  {
    condition1 ? <A /> :
    condition2 ? <B /> :
    <C />
  }

EARLY RETURN:
  if (!data) return <Loading />;
  return <Content data={data} />;
```

### Pattern 5: Recursion
```
THINK: Tree → Process node → Recurse on children

TEMPLATE:
1. Handle current node
2. Check for children (base case)
3. Recurse on each child
4. Pass depth/context down

ALWAYS:
- Base case first
- Create new objects (immutability)
- Pass depth for indentation
- Add keys to mapped children
```

### Pattern 6: API Calls
```
THINK: Three states (loading, error, success)

SETUP:
  const [data, setData] = useState(null);
  const [loading, setLoading] = useState(false);
  const [error, setError] = useState(null);

FETCH:
  useEffect(() => {
    const fetchData = async () => {
      setLoading(true);
      try {
        const response = await fetch(url);
        const data = await response.json();
        setData(data);
      } catch (err) {
        setError(err.message);
      } finally {
        setLoading(false);
      }
    };
    fetchData();
  }, [dependency]);

RENDER:
  if (loading) return <Spinner />;
  if (error) return <Error message={error} />;
  return <Data data={data} />;
```

---

# Common Mistakes Across All Questions

## ❌ Mistake Category 1: State Management

### 1. Mutating State Directly
```jsx
// ❌ WRONG
const addTodo = () => {
  todos.push(newTodo);
  setTodos(todos);
};

// ✅ RIGHT
const addTodo = () => {
  setTodos([...todos, newTodo]);
};
```

**Why it's wrong:** React uses object reference to detect changes. Same reference = no re-render.

### 2. Not Using Functional Updates
```jsx
// ❌ WRONG - Can miss updates
setCount(count + 1);
setCount(count + 1); // Still only increments by 1!

// ✅ RIGHT - Always correct
setCount(prev => prev + 1);
setCount(prev => prev + 1); // Increments by 2!
```

**When to use:** When new state depends on previous state.

### 3. Too Many State Variables
```jsx
// ❌ WRONG - Related data split
const [firstName, setFirstName] = useState('');
const [lastName, setLastName] = useState('');
const [email, setEmail] = useState('');
const [phone, setPhone] = useState('');

// ✅ RIGHT - Related data together
const [formData, setFormData] = useState({
  firstName: '',
  lastName: '',
  email: '',
  phone: ''
});
```

**When to use:** When data is related and changes together.

---

## ❌ Mistake Category 2: useEffect

### 1. Missing Dependencies
```jsx
// ❌ WRONG - Stale closure
useEffect(() => {
  console.log(count); // Logs old value
}, []); // Missing count dependency

// ✅ RIGHT
useEffect(() => {
  console.log(count);
}, [count]);
```

### 2. No Cleanup
```jsx
// ❌ WRONG - Memory leak
useEffect(() => {
  const timer = setInterval(() => {
    console.log('tick');
  }, 1000);
}, []);

// ✅ RIGHT
useEffect(() => {
  const timer = setInterval(() => {
    console.log('tick');
  }, 1000);
  
  return () => clearInterval(timer); // Cleanup!
}, []);
```

### 3. Async Function Directly
```jsx
// ❌ WRONG - useEffect can't be async
useEffect(async () => {
  const data = await fetch(url);
}, []);

// ✅ RIGHT - Create async function inside
useEffect(() => {
  const fetchData = async () => {
    const data = await fetch(url);
  };
  fetchData();
}, []);
```

---

## ❌ Mistake Category 3: Event Handling

### 1. Calling Function Instead of Passing
```jsx
// ❌ WRONG - Calls immediately
<button onClick={handleClick()}>

// ✅ RIGHT - Passes reference
<button onClick={handleClick}>

// ✅ RIGHT - For arguments
<button onClick={() => handleClick(id)}>
```

### 2. Forgetting preventDefault
```jsx
// ❌ WRONG - Page refreshes
<form onSubmit={handleSubmit}>

// ✅ RIGHT
const handleSubmit = (e) => {
  e.preventDefault();
  // handle form
};
```

---

## ❌ Mistake Category 4: Keys in Lists

### 1. Using Index as Key
```jsx
// ⚠️ AVOID - Can cause bugs if list reorders
{items.map((item, index) => (
  <Item key={index} data={item} />
))}

// ✅ RIGHT - Use stable unique ID
{items.map(item => (
  <Item key={item.id} data={item} />
))}
```

**When index is OK:** List never reorders, filters, or changes.

### 2. Missing Keys
```jsx
// ❌ WRONG
{items.map(item => <Item data={item} />)}

// ✅ RIGHT
{items.map(item => <Item key={item.id} data={item} />)}
```

---

## ❌ Mistake Category 5: Performance

### 1. Creating Objects/Functions in Render
```jsx
// ❌ WRONG - New object every render
<Child style={{ padding: 10 }} />

// ✅ RIGHT - Define outside
const style = { padding: 10 };
<Child style={style} />

// OR use useMemo for dynamic values
const style = useMemo(() => ({ padding: size }), [size]);
```

### 2. Not Memoizing Expensive Calculations
```jsx
// ❌ WRONG - Recalculates every render
const filtered = items.filter(item => item.active);

// ✅ RIGHT - Memoize
const filtered = useMemo(
  () => items.filter(item => item.active),
  [items]
);
```

---

# 🎯 Quick Recall Guide (Read Before Interview!)

## Phase 1 Checklist
- [ ] useState: `const [state, setState] = useState(initial)`
- [ ] Event handlers: `onClick={handler}` not `onClick={handler()}`
- [ ] Immutability: `[...array]` not `array.push()`
- [ ] Controlled input: `value={state} onChange={e => setState(e.target.value)}`
- [ ] Form: `e.preventDefault()` in onSubmit
- [ ] Keys in lists: `key={item.id}` always
- [ ] Conditional: `{condition && <Component />}`
- [ ] Toggle: `setState(!state)` or `setState(prev => !prev)`

## Phase 2 Checklist
- [ ] useEffect: `useEffect(() => { ... }, [deps])`
- [ ] Cleanup: `return () => { cleanup }`
- [ ] Async: Create async function inside useEffect, then call it
- [ ] Debounce: setTimeout in useEffect with cleanup clearTimeout
- [ ] Loading states: Always track loading, error, data
- [ ] Portal: `ReactDOM.createPortal(child, document.body)`
- [ ] Event propagation: `e.stopPropagation()` to prevent bubbling
- [ ] useMemo: `useMemo(() => calculation, [deps])` for expensive operations

## Phase 3 Checklist
- [ ] Recursion: Component calls itself for children
- [ ] Base case: `if (!children || !children.length) return`
- [ ] Depth: Pass `depth={depth + 1}` for indentation
- [ ] Recursive state: `map()` to transform, `filter()` to delete
- [ ] Immutability: Create new object at every level
- [ ] Keys: Don't forget in recursive map
- [ ] Tree operations: Find → Update → Return new tree

---

# 🚀 Final Tips for Interview Day

## Before the Interview
1. **Get good sleep** - Tired brain can't code well
2. **Set up environment** - Good internet, quiet space, backup plan
3. **Warm up** - Code one simple problem (counter or todo)
4. **Review quick recall** - Read checklists above

## During the Interview

### First 2 Minutes
1. **Understand the problem**
   - Repeat question in your own words
   - Ask clarifying questions
   - Confirm expected behavior

2. **Think out loud**
   - "I'll use useState to track..."
   - "This needs recursion because..."
   - "Let me handle this edge case..."

### Coding Phase
1. **Start simple**
   - Basic structure first
   - Add features incrementally
   - Make it work before making it perfect

2. **Communicate**
   - Explain what you're doing
   - Mention trade-offs
   - Ask if approach is okay

3. **Handle mistakes gracefully**
   - "Oh, I see the issue - I need to add a cleanup here"
   - Don't panic, just fix it
   - Everyone makes mistakes!

### Last 5 Minutes
1. **Test your code**
   - Walk through a user scenario
   - Check edge cases
   - Fix obvious bugs

2. **Mention improvements**
   - "With more time, I'd add error handling"
   - "For production, I'd add TypeScript types"
   - "Could optimize with React.memo if needed"

## What Interviewers Look For
✅ **Problem solving** - Can you break down the problem?
✅ **Code quality** - Is it readable and maintainable?
✅ **Communication** - Can you explain your thinking?
✅ **React knowledge** - Do you use hooks correctly?
✅ **Edge cases** - Do you think about errors and limits?

## Red Flags to Avoid
❌ Silent coding (not explaining)
❌ Giving up when stuck
❌ Arguing with interviewer
❌ Ignoring hints
❌ Over-engineering simple solution

---

# 📚 Summary & Next Steps

## What You've Learned

You now have a comprehensive guide to React machine coding interviews covering:

**Phase 1 - Basics:**
- Counter (state management)
- Todo List (array operations, forms)
- Accordion (conditional rendering, toggle)

**Phase 2 - Intermediate:**
- Search Filter with Debounce (useEffect, performance)
- Pagination (array slicing, math)
- Modal (portals, event handling)

**Phase 3 - Advanced:**
- Nested Comments (recursion, tree structure)
- File Explorer (recursive CRUD operations)

**Core Concepts:**
- State management (useState)
- Side effects (useEffect, cleanup)
- Performance (useMemo, debouncing)
- Patterns (recursion, portals)
- Best practices (immutability, keys, accessibility)

## Practice Plan

### Week 1-2: Phase 1
- Day 1-2: Counter (master state)
- Day 3-5: Todo List (master arrays)
- Day 6-7: Accordion (master conditionals)
- **Goal:** Build each from memory

### Week 3-4: Phase 2
- Day 1-3: Search + Debounce (master useEffect)
- Day 4-5: Pagination (master slicing)
- Day 6-7: Modal (master portals)
- **Goal:** Understand when to use each pattern

### Week 5-6: Phase 3
- Day 1-4: Nested Comments (master recursion)
- Day 5-7: File Explorer (master recursive CRUD)
- **Goal:** Confidently handle nested structures

### Final Week: Mix & Review
- Day 1-3: Build variants (todo with categories, etc.)
- Day 4-5: Timed practice (30 min challenges)
- Day 6-7: Review quick recall sections

## Additional Resources

**Practice Platforms:**
- GreatFrontEnd.com - React questions with solutions
- Frontend Mentor - UI challenges
- CodeSandbox - Quick practice environment

**When You Get Stuck:**
- Re-read the "Thinking Approach" section
- Review mermaid diagrams for visual understanding
- Look at common mistakes for your specific issue
- Walk through code line by line with console.log

## Before Your Interview

**1 Day Before:**
- Read all "Quick Recall" sections
- Review mermaid diagrams
- Get good sleep!

**1 Hour Before:**
- Do one warm-up problem (counter or accordion)
- Review mental models section
- Take deep breaths, you got this!

---

# 🎉 You're Ready!

Remember:
- **Practice makes perfect** - Code these multiple times
- **Understand, don't memorize** - Know WHY, not just HOW
- **Think out loud** - Communication is key
- **Stay calm** - Everyone makes mistakes
- **You've got this!** - You're well prepared

Good luck with your React interview! 🚀

Come back to this guide whenever you need a refresher. The "Quick Recall" sections are designed for quick review before interviews.

**Last tip:** Bookmark this file and read it again 1 week before your interview for maximum retention!

---

*Made with ❤️ for React developers preparing for machine coding interviews. You've got this!*
