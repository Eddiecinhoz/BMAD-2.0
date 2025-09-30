# Acceptance Criteria

## Feature: Task Creation

**Scenario 1: Creating a valid task**
- GIVEN the user has the application open
- WHEN they type "Buy milk" in the input field and click "Add"
- THEN a new task with text "Buy milk" and status "pending" appears in the task list
- AND the input field clears and maintains focus

**Scenario 2: Attempting to create an empty task**
- GIVEN the user has the application open
- WHEN they click "Add" with an empty input field
- THEN an error message appears saying "Task cannot be empty"
- AND no task is added to the list
- AND the message disappears when the user begins typing

**Scenario 3: Creating multiple tasks**
- GIVEN the user has already added one task
- WHEN they add four more tasks in sequence
- THEN all five tasks appear in the list in the order they were added
- AND each task has the default "pending" status

## Feature: Task Status Management

**Scenario 1: Changing task status to completed**
- GIVEN the user has a task in "pending" status
- WHEN they select "completed" from the status dropdown
- THEN the task's appearance changes to indicate completion (strikethrough text)
- AND the task's status is stored as "completed" in the array

**Scenario 2: Changing task status to rejected**
- GIVEN the user has a task in "pending" status
- WHEN they select "rejected" from the status dropdown
- THEN the task's appearance changes to indicate rejection (grayed out text)
- AND the task's status is stored as "rejected" in the array

**Scenario 3: Changing between multiple statuses**
- GIVEN the user has a task in "completed" status
- WHEN they change it to "rejected" and then back to "pending"
- THEN the task correctly reflects each status change visually
- AND the task's status in the array matches the currently displayed status

## Feature: Task Deletion

**Scenario 1: Deleting a single task**
- GIVEN the user has at least one task in the list
- WHEN they click the "Delete" button on that task
- THEN the task is immediately removed from the list
- AND the task is removed from the array

**Scenario 2: Deleting one of many tasks**
- GIVEN the user has five tasks in the list
- WHEN they delete the third task
- THEN only that specific task is removed
- AND the remaining four tasks maintain their order and status

## Feature: Interface Responsiveness

**Scenario 1: Mobile viewport**
- GIVEN the user accesses the application on a mobile device (320px width)
- THEN the interface displays in a single column layout
- AND all controls are comfortably sized for touch interaction
- AND no horizontal scrolling is required

**Scenario 2: Desktop viewport**
- GIVEN the user accesses the application on a desktop (1024px+ width)
- THEN the interface optimizes use of the additional space
- AND maintains reasonable line lengths for readability
- AND all functionality remains identical to mobile view

## Feature: Performance

**Scenario 1: Initial load time**
- GIVEN a user with a standard internet connection
- WHEN they open the HTML file in a browser
- THEN the complete application loads and becomes interactive in less than 500ms

**Scenario 2: Handling multiple tasks**
- GIVEN the user has added 50 tasks to the list
- WHEN they perform operations (add, change status, delete)
- THEN the application responds in less than 100ms
- AND scrolling the list remains smooth