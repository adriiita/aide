---
description: View your task board
allowed-tools: Read, Write, Edit
argument-hint: [filter: today | high | blocked | due | all | project-name]
---

The user wants to view their task board. Filter requested: $ARGUMENTS

Invoke the tasks skill. Show the task board based on the requested filter. If no filter is given, show Today's Focus view (high priority + anything due today or overdue). Always end with a one-line summary count.
