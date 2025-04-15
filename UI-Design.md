# UI Design for TaskTracker Console Application

## Main Menu

- Display welcome message and application name **"TaskTracker"**
- Show date and time
- Present options:
  - [1] Add New Task
  - [2] View Dashboard
  - [3] Edit Task
  - [4] Delete Task
  - [5] Daily Summary
  - [6] Configure Reminders
  - [7] Exit Application

---

## Add New Task (Loop)

1. Display **"Add New Task"** header
2. Prompt for task information:
   - Enter task title
   - Enter task description (optional)
   - Select priority: **High**, **Medium**, **Low**
   - Mark as important? **Yes**, **No**
   - Enter due date (optional, format: MM/DD/YYYY)
3. Display task summary and confirm:
   - [1] Save task  
   - [2] Edit information  
   - [3] Cancel
4. After saving, prompt:
   - [1] Add another task  
   - [2] Return to main menu

---

## View Dashboard (Loop)

1. Display **"Task Dashboard"** header
2. Show task counts by category:
   - Total tasks: X  
   - Completed: X  
   - Pending: X  
   - High Priority: X  
   - Important: X
3. Display filtering options:
   - [1] All Tasks  
   - [2] Pending Tasks  
   - [3] Completed Tasks  
   - [4] High Priority Tasks  
   - [5] Important Tasks  
   - [6] Return to Main Menu
4. After selecting filter, display tasks in format:



<pre>ID | Title                  | Priority | Important | Due Date   | Status
---+------------------------+----------+-----------+------------+----------
1  | Complete project report| High     | Yes       | 04/16/2025 | Pending
2  | Buy groceries          | Medium   | No        | -          | Completed</pre>

5. Task options:
   - Enter task ID to see details/actions  
   - Enter `B` to go back to filter selection  
   - Enter `M` to return to main menu

---

## Task Details/Actions

1. Display selected task details:
   - Title: _[task title]_  
   - Description: _[task description]_  
   - Priority: _[priority]_  
   - Important: _[Yes/No]_  
   - Due Date: _[due date or '-' ]_  
   - Status: _[Completed/Pending]_  
   - Created: _[creation date]_

2. Available actions:
   - [1] Mark as Complete/Incomplete  
   - [2] Edit Task  
   - [3] Delete Task  
   - [4] Return to Dashboard

---

## Edit Task (Loop)

1. Display **"Edit Task"** header and current details
2. Select field to edit:
   - [1] Title  
   - [2] Description  
   - [3] Priority  
   - [4] Importance  
   - [5] Due Date  
   - [6] Save Changes  
   - [7] Cancel

- For each field, show current value and prompt for new value  
- After saving, prompt:
  - [1] Edit another field  
  - [2] Return to Task Details  
  - [3] Return to Dashboard

---

## Delete Task

1. Display **"Delete Task"** header and task details
2. Show completion statistics:
   - Tasks completed today: X  
   - Tasks pending: X  
   - Upcoming due dates (next 3 days)
3. List completed tasks in format:
   - _[task title]_ (Priority: _[priority]_)
4. List pending tasks in format:
   - _[task title]_ (Priority: _[priority]_, Due: _[due date or 'No due date']_)
5. Options:
   - [1] Save summary to file  
   - [2] Return to Main Menu

---

## Configure Reminders (Loop)

1. Display **"Reminder Settings"** header
2. Show current settings:
   - Reminders enabled: _[Yes/No]_  
   - Reminder time: _[time]_
3. Options:
   - [1] Toggle reminders On/Off  
   - [2] Set reminder time  
   - [3] Return to Main Menu
4. After changing settings:
   - Confirm changes and display updated settings

---

## Reminder Notification

1. Display bordered notification:



<pre>╔════════════════════════════════════════╗
║           MORNING REMINDER             ║
╠════════════════════════════════════════╣
║ You have X pending tasks today:        ║
║ • [High priority task 1]               ║
║ • [High priority task 2]               ║
║                                        ║
║ See dashboard for complete task list   ║
╚════════════════════════════════════════╝</pre>

2. Options:
   - [1] View Dashboard  
   - [2] Dismiss

---

## Exit Application

1. Display farewell message:
   - "Thank you for using TaskTracker. Your tasks have been saved."  
   - "Have a productive day!"
