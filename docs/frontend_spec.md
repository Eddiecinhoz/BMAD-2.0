# Task List System: Front-End Specification

## Document Information
Version: 1.0  
Date: September 29, 2025  
Author: Sally (UX Designer)  
Status: Draft

## Overview

This front-end specification translates the requirements from the Task List System PRD into detailed design and implementation guidelines. The specification adheres strictly to the minimalist approach, ensuring the application remains a single HTML file with vanilla JavaScript and CSS, with no external dependencies.

## Design System

### Color Palette

| Role | Color | Hex Code | Usage |
|------|-------|----------|-------|
| Background | Off-white | #FAFAFA | Main application background |
| Primary Text | Dark Gray | #333333 | Task text, headers |
| Secondary Text | Medium Gray | #666666 | Status indicators, secondary text |
| Accent | Blue | #3498DB | Action buttons, focus states |
| Success | Green | #2ECC71 | Completed task indicator |
| Warning | Orange | #E67E22 | For important notices |
| Error | Red | #E74C3C | Error messages, rejected tasks |
| Border | Light Gray | #E0E0E0 | Separators, input borders |

### Typography

| Element | Font | Size | Weight | Line Height | Usage |
|---------|------|------|--------|------------|-------|
| Application Title | System UI | 24px | 600 | 1.2 | Main header |
| Task Text | System UI | 16px | 400 | 1.5 | Task items |
| Input Fields | System UI | 16px | 400 | 1.5 | Text inputs |
| Buttons | System UI | 14px | 500 | 1 | All buttons |
| Status Text | System UI | 14px | 400 | 1 | Status indicators |
| Error Messages | System UI | 14px | 400 | 1.4 | Validation feedback |

Notes:
- Use system fonts for maximum performance and native feel (`-apple-system, BlinkMacSystemFont, "Segoe UI", Roboto, Oxygen, Ubuntu, sans-serif`)
- No custom fonts to maintain minimal loading time and zero dependencies
- Ensure proper contrast ratios for accessibility (minimum 4.5:1 for normal text)

### Spacing System

| Size | Value | Usage |
|------|-------|-------|
| xs | 4px | Tight spacing, inner padding |
| sm | 8px | Standard padding, close elements |
| md | 16px | Standard margins, item separation |
| lg | 24px | Section separation |
| xl | 32px | Major component separation |

### UI Components

#### Buttons

| State | Background | Text | Border | Other |
|-------|------------|------|--------|-------|
| Default | #3498DB | White | None | border-radius: 4px |
| Hover | #2980B9 | White | None | Slight brightness increase |
| Focus | #3498DB | White | 2px solid #2C3E50 | Focus ring with 2px offset |
| Active | #1F618D | White | None | Slight scale down effect |
| Disabled | #BDC3C7 | #7F8C8D | None | Cursor: not-allowed |

##### Button Variations

1. **Primary Button** (Add Task)
   - Full color background
   - Slightly larger (height: 38px)
   - Padding: 0 16px

2. **Secondary Button** (Delete)
   - Smaller (height: 30px)
   - Background: Transparent
   - Border: 1px solid #E74C3C
   - Text: #E74C3C
   - Padding: 0 8px

#### Form Elements

1. **Text Input**
   - Border: 1px solid #E0E0E0
   - Border-radius: 4px
   - Padding: 8px 12px
   - Height: 38px
   - Focus: Border 2px solid #3498DB, slight box-shadow
   - Placeholder text color: #95A5A6

2. **Dropdown** 
   - Similar styling to text input
   - Custom styling for native select element
   - Arrow indicator for dropdown functionality
   - Options styled consistently with application

3. **Error State**
   - Input border: 1px solid #E74C3C
   - Error message: #E74C3C text below input
   - Icon indicator where appropriate

## Layout Specifications

### Mobile Layout (320px - 767px)

```
┌──────────────────────────┐
│ Task List System         │ <- Header (centered)
├──────────────────────────┤
│ ┌────────────────────┐   │
│ │ Enter a new task...│   │ <- Input area
│ └────────────────────┘   │
│ ┌────────┐              │
│ │   Add   │              │ <- Add button
│ └────────┘              │
│                          │
│ • Buy groceries  [⚫] [✕] │ <- Task item with status dropdown and delete
│ • Pay bills      [⚫] [✕] │ <- Pending task
│ • Call mom       [✓] [✕] │ <- Completed task (strikethrough)
│ • Gym workout    [✗] [✕] │ <- Rejected task (gray text)
│                          │
└──────────────────────────┘
```

- Single column layout
- Input and button stacked vertically
- Full width for input field (minus margins)
- Task list below input area

### Desktop Layout (768px+)

```
┌────────────────────────────────────────────────────────────────┐
│ Task List System                                               │ <- Header (centered)
├────────────────────────────────────────────────────────────────┤
│ ┌────────────────────────────┐ ┌────────┐                      │
│ │ Enter a new task...         │ │   Add   │                      │ <- Input area + button side by side
│ └────────────────────────────┘ └────────┘                      │
│                                                                │
│ • Buy groceries                               [⚫ Pending]   [✕] │
│ • Pay bills                                   [⚫ Pending]   [✕] │ <- Tasks with more spacing
│ • Call mom                                    [✓ Completed] [✕] │
│ • Gym workout                                 [✗ Rejected]  [✕] │
│                                                                │
└────────────────────────────────────────────────────────────────┘
```

- Two-column layout for input area (input + button side-by-side)
- Maximum width container (800px) centered in viewport
- More generous spacing between elements
- Status labels visible in addition to indicators

### Responsive Behavior

| Breakpoint | Width | Layout Changes |
|------------|-------|----------------|
| Mobile | 320px - 767px | Single column, stacked controls |
| Tablet | 768px - 1023px | Two-column input, expanded status dropdowns |
| Desktop | 1024px+ | Same as tablet with increased spacing and max-width |

- Fluid layout that scales between breakpoints
- No horizontal scrolling at any viewport width
- Touch targets minimum size 44px×44px on mobile
- Fixed header when list grows long

## Component Specifications

### 1. Application Header

```html
<header class="app-header">
  <h1>Task List System</h1>
</header>
```

**CSS Properties:**
- Padding: 16px
- Border-bottom: 1px solid #E0E0E0
- Text-align: center
- Background: white (slightly elevated with subtle shadow)

### 2. Task Input Area

```html
<div class="task-input-container">
  <form id="task-form">
    <input 
      type="text" 
      id="task-input" 
      placeholder="Enter a new task..." 
      aria-label="New task"
      required
    >
    <button type="submit" id="add-task">Add</button>
  </form>
  <p id="error-message" class="error-message hidden">Task cannot be empty</p>
</div>
```

**CSS Properties:**
- Container: display: flex (row on desktop, column on mobile)
- Input: flex-grow: 1, margin-right: 16px (on desktop)
- Button: margin-top: 8px (mobile only)
- Error: color: #E74C3C, font-size: 14px, margin-top: 4px
- Form wraps input and button, uses flex layout

### 3. Task List

```html
<main class="task-list-container">
  <ol id="task-list" class="task-list">
    <!-- Tasks will be inserted here by JavaScript -->
  </ol>
</main>
```

**CSS Properties:**
- List container: margin-top: 24px, max-height: calc(100vh - 200px), overflow-y: auto
- List: padding-left: 24px (for default numbers)
- Empty state: Display message when no tasks

### 4. Task Item

```html
<!-- Template for each task (will be cloned by JS) -->
<template id="task-item-template">
  <li class="task-item">
    <span class="task-text"></span>
    <div class="task-controls">
      <select class="task-status" aria-label="Task status">
        <option value="pending">Pending</option>
        <option value="completed">Completed</option>
        <option value="rejected">Rejected</option>
      </select>
      <button type="button" class="delete-task" aria-label="Delete task">✕</button>
    </div>
  </li>
</template>
```

**CSS Properties:**
- Task item: display: flex, justify-content: space-between, padding: 12px 0, border-bottom: 1px solid #E0E0E0
- Task text: flex-grow: 1
- Controls container: display: flex, align-items: center
- Status select: margin-right: 12px
- Completed task: text-decoration: line-through, color: #2ECC71
- Rejected task: color: #95A5A6

## Interaction Specifications

### Task Creation

1. **Input Focus**
   - Input field receives initial focus when page loads
   - Clear visual indication of focus state
   - Enter key submits form (same as clicking Add button)

2. **Validation**
   - Prevent empty task submission (HTML5 validation)
   - Show error message when validation fails
   - Error disappears on input or after 3 seconds
   - Shake animation on error for additional feedback

3. **Task Addition**
   - Visual feedback when task is added (brief highlight)
   - New task appears at bottom of list
   - Smooth animation for new task appearance
   - Input field clears and receives focus after addition

### Task Status Management

1. **Status Change**
   - Dropdown shows current status (preselected)
   - Immediate update on selection without confirmation
   - Visual state change with subtle transition
   - Clear visual differentiation between states:
     - Pending: Normal text
     - Completed: Green, strikethrough
     - Rejected: Gray, possibly smaller

2. **Status Indicators**
   - Color coding for different states
   - Optional icons for status (checkmark for completed, x for rejected)
   - Status text visible on larger screens

### Task Deletion

1. **Delete Button**
   - Always visible (no hover-to-reveal)
   - Clear visual distinction from status controls
   - Immediate deletion without confirmation
   - Brief fade-out animation when deleted

2. **List Update**
   - Smooth reflow of list items after deletion
   - Maintain focus on logical next element

### Keyboard Navigation

1. **Tab Order**
   - Logical tab sequence: input → add button → first task status → first task delete → etc.
   - Visible focus indicators at all times
   - No keyboard traps

2. **Keyboard Shortcuts**
   - Enter in input field: Add task
   - Delete/Backspace when delete button focused: Delete task
   - Arrow keys to navigate dropdown options

## Animation Guidelines

All animations should be subtle and functional, not decorative:

1. **Task Addition**
   - Brief highlight fade-in (200ms)
   - No delay in rendering

2. **Status Change**
   - Text decoration transition (150ms)
   - Color transition (150ms)

3. **Task Deletion**
   - Opacity transition (200ms)
   - Height transition (200ms)

4. **Error Message**
   - Fade in (100ms)
   - Fade out (300ms)

5. **General Guidelines**
   - Disable animations if user has requested reduced motion
   - All transitions should be 300ms or less for perceived immediacy
   - Use transition-timing-function: ease-out for most transitions

## Accessibility Specifications

### Semantic Structure

1. **Proper Heading Hierarchy**
   - H1: Application name
   - H2: Optional section dividers if needed

2. **Semantic Elements**
   - `<header>` for app header
   - `<main>` for task list
   - `<form>` for task creation
   - `<ol>` for ordered list of tasks

### ARIA Attributes

1. **Form Controls**
   - Labels for all interactive elements
   - aria-required="true" for task input
   - aria-invalid="true" when validation fails
   - aria-live="polite" for error messages

2. **Dynamic Content**
   - aria-live region for task list updates
   - Appropriate roles for custom controls
   - Status updates announced to screen readers

### Keyboard Accessibility

1. **Focus Management**
   - Logical tab order
   - Return focus to appropriate element after actions
   - Visible focus indicators (min 3px border)
   - Skip-to-content link if navigation grows

2. **Keyboard Operation**
   - All functionality operable via keyboard
   - Enter/Space for buttons
   - No keyboard traps

### Color and Contrast

1. **Contrast Requirements**
   - All text meets 4.5:1 minimum contrast ratio
   - Focus indicators at least 3:1 against background
   - Status indicators don't rely solely on color

2. **Color Independence**
   - Text labels supplement color coding
   - Icons supplement color for status indicators
   - Patterns/borders as additional indicators

## Implementation Notes

### HTML Structure

```html
<!DOCTYPE html>
<html lang="en">
<head>
  <meta charset="UTF-8">
  <meta name="viewport" content="width=device-width, initial-scale=1.0">
  <title>Task List System</title>
  <style>
    /* CSS will be included here */
  </style>
</head>
<body>
  <header class="app-header">
    <h1>Task List System</h1>
  </header>
  
  <div class="container">
    <div class="task-input-container">
      <form id="task-form">
        <input type="text" id="task-input" placeholder="Enter a new task..." required>
        <button type="submit" id="add-task">Add</button>
      </form>
      <p id="error-message" class="error-message hidden">Task cannot be empty</p>
    </div>
    
    <main class="task-list-container">
      <ol id="task-list" class="task-list"></ol>
    </main>
  </div>
  
  <template id="task-item-template">
    <li class="task-item">
      <span class="task-text"></span>
      <div class="task-controls">
        <select class="task-status" aria-label="Task status">
          <option value="pending">Pending</option>
          <option value="completed">Completed</option>
          <option value="rejected">Rejected</option>
        </select>
        <button type="button" class="delete-task" aria-label="Delete task">✕</button>
      </div>
    </li>
  </template>
  
  <script>
    // JavaScript will be included here
  </script>
</body>
</html>
```

### CSS Implementation Approach

1. **Reset/Normalize (minimal)**
   - Box-sizing: border-box for all elements
   - Remove default margins on certain elements
   - Ensure consistent rendering across browsers

2. **CSS Variables**
   - Define color palette as CSS variables
   - Define spacing system as CSS variables
   - Allow for easy theming and consistency

3. **Mobile-First Approach**
   - Base styles for mobile viewport
   - Media queries to enhance for larger screens
   - No desktop-specific features that cannot degrade

4. **CSS Organization**
   - General/global styles
   - Layout components
   - UI components
   - States and modifiers
   - Media queries

### JavaScript Architecture

1. **Core Data Structure**
```javascript
// Task structure
const tasks = [
  { id: 1, text: "Example task", status: "pending" }
  // Additional tasks
];
```

2. **Main Functions**
   - `addTask(text)`: Creates new task with provided text
   - `deleteTask(id)`: Removes task with matching id
   - `updateTaskStatus(id, status)`: Changes task status
   - `renderTasks()`: Refreshes the task list display
   - `validateInput(text)`: Ensures input meets requirements

3. **Event Handlers**
   - Form submission (add task)
   - Status change (dropdown change)
   - Delete button click
   - Input events (for validation)

4. **Event Delegation**
   - Single event listener on task list
   - Determine target action based on event target
   - Efficient handling of dynamically added elements

## UI State Management

### Application States

1. **Empty State**
   - No tasks in the list
   - Optional message: "No tasks yet. Add one to get started!"
   - Focus on input field

2. **Normal State**
   - One or more tasks in the list
   - All features available

3. **Error State**
   - Input validation failure
   - Error message displayed
   - Input field maintains focus

### Task States

1. **Pending**
   - Default visual state
   - Normal text weight and color

2. **Completed**
   - Strikethrough text
   - Green status indicator
   - Visually de-emphasized but still readable

3. **Rejected**
   - Gray text color
   - Visually de-emphasized
   - Distinct from completed tasks

### Input States

1. **Default**
   - Standard border
   - Placeholder text visible

2. **Focus**
   - Highlighted border
   - Placeholder text visible until typing begins

3. **Invalid**
   - Error-colored border
   - Error message displayed below
   - Shake animation (subtle)

## Wireframes

### Mobile Layout (320px)

[Wireframe descriptions would include detailed illustrations of the mobile layout]

### Desktop Layout (1024px)

[Wireframe descriptions would include detailed illustrations of the desktop layout]

### Component States

[Wireframe descriptions would include detailed illustrations of different component states]

## Browser Support

The application must function identically across:
- Chrome 60+
- Firefox 55+
- Safari 11+
- Edge 79+

### Testing Checklist

1. **Visual Consistency**
   - Verify consistent rendering of all UI elements
   - Check typography rendering across browsers
   - Verify form controls appearance

2. **Functional Consistency**
   - Test task creation in all browsers
   - Test task status changes in all browsers
   - Test task deletion in all browsers

3. **Performance**
   - Verify sub-500ms load time across browsers
   - Test with 50+ tasks in each browser
   - Verify animation smoothness

## Performance Optimizations

1. **Efficient DOM Operations**
   - Use DocumentFragment for batch DOM updates
   - Minimize reflows by batching DOM operations
   - Use template element for task item creation

2. **Event Handling**
   - Use event delegation for all task-related events
   - Debounce rapid events like window resizing
   - Remove any unnecessary event listeners

3. **CSS Optimizations**
   - Avoid expensive CSS selectors
   - Minimize style recalculations
   - Use CSS containment where appropriate
   - Minimize number of CSS rules

## Final Implementation Checklist

Before completion, verify:

1. **Functionality**
   - All user stories implemented
   - All acceptance criteria met
   - No bugs in core functionality

2. **Performance**
   - Loads in <500ms
   - Responds to interactions in <100ms
   - Handles 100+ tasks without degradation

3. **Accessibility**
   - WCAG 2.1 AA compliance
   - Keyboard navigation works
   - Screen reader testing complete

4. **Compatibility**
   - Works across all target browsers
   - Works on all viewport sizes
   - Functions offline and via file:// protocol

5. **Code Quality**
   - JavaScript under 200 lines
   - Clean, well-commented code
   - No external dependencies

## Appendix: Implementation Examples

### CSS Variables Example

```css
:root {
  /* Colors */
  --color-background: #FAFAFA;
  --color-primary-text: #333333;
  --color-secondary-text: #666666;
  --color-accent: #3498DB;
  --color-success: #2ECC71;
  --color-warning: #E67E22;
  --color-error: #E74C3C;
  --color-border: #E0E0E0;
  
  /* Spacing */
  --space-xs: 4px;
  --space-sm: 8px;
  --space-md: 16px;
  --space-lg: 24px;
  --space-xl: 32px;
  
  /* Other */
  --border-radius: 4px;
  --transition-speed: 150ms;
}
```

### Task Item Rendering Example

```javascript
function renderTaskItem(task) {
  const template = document.getElementById('task-item-template');
  const taskItem = template.content.cloneNode(true);
  
  const taskText = taskItem.querySelector('.task-text');
  taskText.textContent = task.text;
  
  const taskStatus = taskItem.querySelector('.task-status');
  taskStatus.value = task.status;
  
  const listItem = taskItem.querySelector('li');
  listItem.dataset.id = task.id;
  listItem.classList.add(`status-${task.status}`);
  
  return taskItem;
}
```

### Event Delegation Example

```javascript
document.getElementById('task-list').addEventListener('click', function(e) {
  // Handle delete button clicks
  if (e.target.classList.contains('delete-task')) {
    const taskItem = e.target.closest('li');
    const taskId = parseInt(taskItem.dataset.id);
    deleteTask(taskId);
  }
});

document.getElementById('task-list').addEventListener('change', function(e) {
  // Handle status changes
  if (e.target.classList.contains('task-status')) {
    const taskItem = e.target.closest('li');
    const taskId = parseInt(taskItem.dataset.id);
    const newStatus = e.target.value;
    updateTaskStatus(taskId, newStatus);
  }
});
```