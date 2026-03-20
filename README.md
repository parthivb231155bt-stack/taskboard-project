# Care Plan Taskboard

## About
This project is a basic taskboard designed for dialysis center staff to manage patient-related tasks. 

This is my first attempt at building a task management system. I focused on understanding how tasks move between different stages (Todo → In Progress → Done) and how different roles like nurses and dieticians interact with tasks.

## Features
- Add new tasks
- Move tasks between stages
- Filter tasks based on role (Nurse / Dietician)
- Shows simple task details including role and due status

## Tech Used
- HTML
- CSS
- JavaScript

## Task Structure
Each task contains:
- id (unique)
- text (task description)
- role (Nurse / Dietician)
- status (Todo / In Progress / Done)

## How the Project is Structured
- The UI is built using HTML and styled with CSS
- JavaScript handles all the logic like adding tasks, moving them, and filtering
- Tasks are stored in a simple array (used like a temporary database)

## Assumptions
- I assumed staff need a simple and clear interface to track tasks
- I did not include login or multiple users to keep it simple
- Backend APIs are not implemented; data is handled locally

## Trade-offs
- Data is not saved permanently (refresh will clear tasks)
- No real backend integration
- UI is simple and not highly styled

## Handling Failures (Concept)
In a real system:
- If an API fails, the UI should show an error message
- If a task update fails, it should revert back (rollback)
- Retry options can be added for better reliability

## Future Improvements
- Connect to backend APIs (Express/FastAPI)
- Add login system for different roles
- Store data in database
- Add proper time filters (overdue, upcoming)
- Convert this into React + TypeScript

## AI Usage
I used AI tools to understand how to structure the taskboard and generate a basic version of the code. 
After that, I went through the code and modified it to match the assignment requirements and kept it simple so I could understand it properly.

## How to Run
1. Download or clone this project
2. Open `index.html` in any browser

## Final Note
This project focuses more on understanding the workflow and structure rather than building a complete production system.