# Requirements

## Functional Requirements

1. **Task Creation**
   - Users must be able to enter task text in an input field
   - System must add tasks to the in-memory array when user clicks "Add" button
   - System must assign "pending" as the default state for new tasks
   - System must display newly created tasks immediately in the task list
   - System must validate that task text is not empty before adding

2. **Task Display**
   - System must render all tasks from the array in an ordered HTML list
   - Each task display must include the task text and current state
   - Task list must update in real-time whenever tasks are added, modified, or deleted
   - Task states must be visually differentiated (through color, iconography, or position)

3. **Task State Management**
   - Users must be able to change task state via a dropdown with three options: "pending", "completed", "rejected"
   - State changes must update immediately in the array without page refresh
   - Visual representation must update immediately to reflect new state
   - Each task must always display its current state

4. **Task Deletion**
   - Each task must have a "Delete" button
   - System must completely remove the task from the array when delete is clicked
   - Task list display must update immediately after deletion
   - System must not require confirmation for deletion (maintaining simplicity over safety)

5. **Input Validation**
   - System must prevent creation of tasks with empty text
   - System must display a simple error message if user attempts to create empty task
   - Error message must disappear when user begins typing or after 3 seconds

## Non-functional Requirements

1. **Performance**
   - Application must load completely in <500ms on standard connections
   - UI interactions must respond in <100ms
   - Application must handle at least 100 tasks without performance degradation
   - Memory usage must remain under 10MB during normal operation

2. **Compatibility**
   - Application must function identically on Chrome 60+, Firefox 55+, Safari 11+, and Edge 79+
   - Layout must be responsive and functional on both mobile and desktop viewports (320px to 2560px width)
   - Application must function when accessed via file:// protocol
   - All features must work without internet connectivity

3. **Simplicity**
   - Complete JavaScript implementation must be under 200 lines of code
   - No external dependencies, libraries, or frameworks can be used
   - All code, HTML, CSS, and JavaScript must be contained in a single HTML file
   - Application must not require any configuration before use

4. **Accessibility**
   - All interactive elements must be keyboard accessible
   - Semantic HTML must be used for screen reader compatibility
   - Color must not be the only means of conveying information
   - Text must maintain minimum contrast ratio of 4.5:1
   - Application must comply with WCAG 2.1 AA standards

5. **Security/Privacy**
   - Application must not transmit any data externally
   - No cookies or local storage used in MVP
   - No user data persisted between sessions
   - Content Security Policy friendly implementation