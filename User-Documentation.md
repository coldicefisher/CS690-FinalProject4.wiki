# Overview

The Task Manager is a personal application to help you track your "tasks", or activities, throughout the day. You can gain insights on how you are managing your time throughout the week.

The Task Manager application is a console-based with the following features:

* Start and complete timed tasks
* Select from previously used tasks or create new ones
* Assign tasks to categories
* View daily summaries with bar charts
* View weekly summaries with averages and bar charts across a 4-week window
* Delete task entries


# System Requirements

* .NET 10.0 SDK or compatible version
* Console/Terminal environment
* Spectre.Console library installed


# How to Run the Application

From the project directory:

```bash
dotnet TaskManager.dll
```

The main menu will appear.

# Main Menu

```bash
************************************************************
Task Manager
************************************************************

1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
Select option:
```

Use the number keys to select an option.

# Starting a Task

## Step 1:

Select:

```bash
1. Start Task
```

## Step 2:

A selection prompt appears where you can create a new task or select a previously used task name.

```bash
Create/Select a task
> + Create New Task
  Coding for fun
  Walking Dog
```

If you select "Create New Task", you will be prompted to enter a name:

```bash
Enter task name: Coding for fun
```

## Step 3:

Select an existing category by number or type a new category name.

```bash
Select Category:
1. Work
2. Personal
3. Study

Please enter a number corresponding to the category, or type a new category name to create it.
Category: 1
```

The task will begin immediately once you have chosen a category.


# Working Screen

While a task is active, the system displays:

```bash
==============================
Task: Coding
State: Running
Elapsed: 00:12:34
==============================

1. Complete
2. Pause
3. Discard
Select option:
```

If the task is paused, option 2 changes to "Resume".

## Complete

Stops the timing and records the task into storage.

## Pause

Stops the timer from running and does not accumulate towards the elapsed time.

## Resume

Restarts the timer after a pause.

## Discard

Cancels the task without saving it.


# Daily Summary

Select:

```bash
2. View Daily Summary
```

The system displays a table of all tasks completed today, along with a bar chart showing time spent per task in minutes:

```bash
───────── Daily Summary - 2026-04-08 ─────────

| Task Name   | Time Spent | Category |
|-------------|------------|----------|
| Coding      | 01:32:11   | Work     |
| Walking Dog | 00:18:42   | Personal |

        Time Spent Per Task (Minutes)
Coding       ████████████████████  92.2
Walking Dog  ████                  18.7
```

If no tasks exist, you will see the following message:

**No tasks recorded today.**


# Weekly Summary

Select:

```bash
3. View Weekly Summary
```

## Step 1: Select a Week

A selection prompt appears with available weeks:

```bash
Select a week:
> Cancel
  2026-02-22 to 2026-02-28
  2026-02-15 to 2026-02-21
```

Select a week to continue or select "Cancel".


## Step 2: View 4-Week Window

After selecting a week, the system displays a detailed breakdown.

### Weekly Breakdown

Each of the 4 weeks (ending at the selected week) is displayed with:

* Category totals table
* Task totals table

### Average Per Day

Tables and bar charts showing average time per day for both tasks and categories across the window.

### Total Aggregation

```bash
TOTAL AGGREGATES (2026-02-01 to 2026-02-28)
```

This shows combined category and task totals across all weeks in the window.


## Deleting an Entry

After viewing the weekly summary, a prompt appears:

```bash
Select option:
> Delete Entry
  Return
```

## Delete Process

### Step 1: Select a Day

Only days with data are shown:

```bash
Select a day:
> Cancel
  2026-02-23
  2026-02-22
```

### Step 2: Select Entry

Entries for that day are displayed:

```bash
Select entry to delete:
> Cancel
  15 | 14:32 | Coding | 00:45:22
  14 | 13:10 | Walking Dog | 00:18:10
```

### Step 3: Confirm Deletion

A confirmation prompt appears:

```bash
Are you sure you want to delete this entry? [y/n] (n):
```

Enter "y" to confirm or "n" to cancel.

A confirmation message appears:

```bash
Entry deleted successfully.
```

Deletion is permanent at this point.


# Data Storage

* Task logs are persisted locally via JSON files.
* Deletions and task completions are immediately saved.
* Categories are persisted when created.

# Known Limitations

* No edit functionality (delete only)
* No data export
* No user accounts (only personal use)


# Version Information

Release 3.0
Author: Jamey Harris
