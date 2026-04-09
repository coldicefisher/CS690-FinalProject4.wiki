# Overview

The Task Manager is a personal application to help you track your "tasks", or activities, throughout the day. You can gain insights on how you are managing your time throughout the week.

The Task Manager application is a console-based with the following features:

* Start and complete timed tasks
* Assign tasks to categories
* View daily summaries
* View weekly summaries with a 4 week summary
* Delete task entries

This release focuses on core time tracking and reporting functionality.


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
==== Task Manager ====
1. Start Task
2. View Daily Summary
3. View Weekly Summary
4. Exit
```

Use the number keys to select an option.

# Starting a Task

## Step 1:

Select:

```bash

1. Start Task
```

## Step 2:

Enter a task name.

Example:

```bash
Enter task name: Coding for fun
```

## Step 3:

Select an existing category or type a new category name.

Example:

```bash
1. Work
2. Personal
3. Study
Category: 1
```

OR type alphanumeric characters to create a new category:

```bash
Category: Fitness
```

The task will begin immediately once you have chosen a category.


# Working Screen

While a task is active, the system displays:

```bash
Task: Coding
State: Running
Elapsed: 00:12:34

Options:
1. Complete
2. Pause/Resume
3. Discard
```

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

The system displays a table of all tasks completed today:

```bash
Task Name       | Category     | Time Spent
------------------------------------------------
Coding          | Work         | 01:32:11
Walking Dog     | Personal     | 00:18:42
```

If no tasks exist, you will see the following message:

**No tasks recorded today.**


# Weekly Summary

Select:

```bash
3. View Weekly Summary
```

## Step 1: Select a Week

You will see a list of available weeks. These weeks have recorded data:

```bash
Return
2026-02-22 to 2026-02-28
2026-02-15 to 2026-02-21
```

Select a week to continue or select "Return".


## Step 2: View 4-Week Aggregation

### Total Aggregation

After selecting a week, the system displays:

```bash
TOTAL AGGREGATES (2026-02-01 to 2026-02-28)
```

This shows combined totals across 4 weeks ending at the selected week.

### Weekly Aggregation

Each of the 4 weeks is displayed individually with:

* Category totals
* Task totals

Example:

```bash
Week 2026-02-22 to 2026-02-28
```

## Deleting an Entry

At the bottom of the Weekly Summary screen:

```bash
Delete Entry
Return
```

## Delete Process

### Step 1: Select a Day

Only days with data are shown:

```bash
Select a day:
Cancel
2026-02-23
2026-02-22
```

### Step 2: Select Entry

Entries for that day are displayed:

```bash
Cancel
15 | 14:32 | Coding | 00:45:22
14 | 13:10 | Walking Dog | 00:18:10
```

### Step 3: Confirm Deletion

Once selected, you will be prompted to confirm deletion. Enter "y" for yes and "n" for no.

A confirmation message appears:

```bash
Entry deleted successfully.
```

Deletion is permanent at this point.


# Data Storage

* Task logs are persisted locally via JSON files.
* Deletions and task completions are immediately saved.
* Categories are persisted when created.

# Known Limitations (Release 1.0)

* No edit functionality (delete only)
* No data export
* No user accounts (only personal use)


# Version Information

Release 1.0
Author: Jamey Harris
