# User Flow

## Core User Journey

1. **Access Application**
   - User opens the HTML file in browser
   - Application loads immediately (<500ms)
   - User sees empty task list and input field ready for interaction

2. **Create First Task**
   - User types task text in input field
   - User clicks "Add" button (or presses Enter)
   - Task appears in list with "pending" status
   - Input field clears and focuses for next entry

3. **Add Multiple Tasks**
   - User repeats task creation process
   - Tasks stack in list order with most recent at bottom
   - List grows to accommodate new items

4. **Change Task Status**
   - User clicks status dropdown for a specific task
   - User selects new status ("completed" or "rejected")
   - Task immediately updates visual representation to match new status
   - No additional confirmation or page refresh occurs

5. **Delete Task**
   - User clicks "Delete" button on a specific task
   - Task immediately disappears from list
   - List reflows to adjust for removed item
   - No confirmation dialog interrupts the flow

## Edge Cases

1. **Empty Task Attempt**
   - User clicks "Add" with empty input field
   - System displays brief error message
   - Input field maintains focus
   - Message disappears when user starts typing

2. **Many Tasks**
   - As list grows longer, it becomes scrollable
   - Input area remains accessible at top
   - Performance remains snappy even with dozens of items

3. **Session End**
   - When user closes browser or refreshes page
   - All tasks are lost (by design)
   - No warning is provided about data loss (maintaining simplicity)