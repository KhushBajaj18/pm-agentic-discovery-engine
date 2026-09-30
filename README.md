Agentic Project management

A structured way to run long, complex projects with a team of AI agents.

Overview

AI assistants lose track of details as a conversation grows, which leads to errors and repeated work. This project solves that by organizing work the way a real team would: a manager agent plans and delegates, specialist agents carry out tasks, and key context is saved so any session can be picked up in a fresh chat without losing progress.

Setup

Install the CLI:

bash
npm install -g agentic-pm

Initialize it in your project folder and choose your AI assistant when prompted:

bash
apm init

Then start the workflow from your assistant's chat:

/apm-1-initiate-setup
How It Works
Setup phase: the project is scoped and broken into a clear plan.
Task loop: agents work through the plan task by task, logging progress so nothing is lost between sessions.
