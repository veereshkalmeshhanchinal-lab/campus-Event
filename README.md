
# Prompt for Google AI Studio — Build a Dynamic AI College Event Management Platform




<img width="1920" height="1080" alt="Screenshot (2)" src="https://github.com/user-attachments/assets/1fe3e866-dbdc-4d51-a411-2aa9edc18de0" />
<img width="1920" height="1080" alt="Screenshot (3)" src="https://github.com/user-attachments/assets/38f75892-4cbc-42aa-b689-c7331cd69833" />
<img width="1920" height="1080" alt="Screenshot (4)" src="https://github.com/user-attachments/assets/5f8ec9a4-fd8d-429d-9129-114809a9094c" />
<img width="1920" height="1080" alt="Screenshot (5)" src="https://github.com/user-attachments/assets/a16f685c-d815-4852-89cd-64efa8df0c74" />


Act as a senior AI product architect, education technology researcher, UX strategist, and full-stack software engineer.

Build a **production-ready AI-powered web application** called **CampusEvent AI** — an intelligent college event management platform that generates **adaptive, personalized event plans** for colleges and continuously updates them based on event progress, participation, schedules, available resources, and changing requirements.

This should not be a static event management system. It must behave like an **AI event planner, event coordinator, project manager, participant manager, schedule planner, and event analytics system** combined into one application.

## Core Vision

Imagine a platform where a college organizer says:

“I want to organize a technical hackathon for BCA students with 100 participants in 2 months.”

The application should instantly generate a **dynamic visual event roadmap** that resembles a **timeline / knowledge graph**, where every event task is connected with prerequisites, activities, milestones, participants, resources, and deadlines.

As the organizer completes tasks, the roadmap should automatically reorganize itself, unlock new branches, recommend next tasks, identify pending requirements, and adjust the event schedule.

## Onboarding Intelligence

Create a beautiful animated onboarding flow that collects:

### College Context

* College name
* Department
* Semester/year
* Branch
* Academic year
* Number of students
* Event coordinator details

### Current Event Planning Graph

Interactive event selection with priority sliders:

* Technical Events
* Cultural Events
* Sports Events
* Workshops
* Hackathons
* Seminars
* Conferences
* Competitions
* Club Events
* Placement Events
* Fresher Events
* Farewell Events
* Fest Events
* Other

### Event Goal

Examples:

* Technical Hackathon
* Coding Competition
* Cultural Fest
* Sports Meet
* Workshop
* Seminar
* Project Exhibition
* College Fest
* Placement Drive
* Quiz Competition
* Debate Competition
* Other

### Constraints

* Event date
* Event duration
* Number of participants
* Available budget
* Available volunteers
* Venue availability
* Required equipment
* Preferred language
* Registration deadline
* Sponsorship deadline
* Event preparation mode

## AI Event Roadmap Engine

Generate a roadmap using **dependency-based event planning** rather than a simple timeline.

Example:

Event Planning
|
Event Requirements
|
Venue Planning
|
Budget Planning
|
Team Formation
|
Registration
|
Promotion -------- Sponsorship
|                    |
Participant Management
|
Event Schedule
|
Resource Allocation
|
Technical Setup
|
Event Execution
|
Judging / Evaluation
|
Results
|
Certificates
|
Feedback Collection
|
Event Analytics
|
Final Event Report

Every node must contain:

* Importance score
* Estimated time
* Difficulty
* Prerequisites
* Unlocks
* Completion status
* AI confidence score
* Resource links
* Required tasks
* Mini milestone
* Responsible team/member

## Dynamic Event Network Visualization

Create an interactive graph using **React Flow or D3.js**.

Requirements:

* Animated event connections
* Pulsing active event task node
* Zoom and pan
* Drag nodes
* Expand/collapse branches
* Dependency highlighting
* Locked/unlocked task nodes
* Color-coded priority
* Hover tooltips
* Progress rings around nodes
* Live updates when tasks are completed

When an organizer completes a task, the graph should automatically:

* unlock dependent tasks
* update completion percentage
* recalculate estimated event completion date
* recommend the next best task
* rebalance the event schedule

## Adaptive Event Planner

Generate a smart calendar.

Example:

Monday

* Finalize event requirements
* Contact organizing team

Tuesday

* Confirm venue
* Prepare registration form

Wednesday

* Create promotional materials
* Publish registration

Thursday

* Contact sponsors

Friday

* Review participant registrations

Saturday

* Equipment planning

Sunday

* Team meeting + progress review

If the organizer misses important deadlines, automatically regenerate the schedule.

## Event Recommendation Engine

For every milestone, generate event activities.

### Beginner

* Quiz Competition
* Debate Competition
* Poster Competition
* Coding Contest

### Intermediate

* Workshop
* Seminar
* Project Exhibition
* Sports Tournament

### Technical Events

* Hackathon
* Coding Competition
* AI Workshop
* Web Development Contest
* Project Showcase

### College Events

* Cultural Fest
* Annual Day
* Tech Fest
* Placement Drive
* Inter-College Competition

For every event provide:

* Objective
* Difficulty
* Estimated preparation time
* Required resources
* Team structure
* Venue requirements
* Registration requirements
* Budget requirements
* Promotion strategy
* Event execution plan
* Evaluation criteria

## Free Resource Engine

For every event planning topic automatically attach:

### Planning Resources

* Event planning guides
* College event templates
* Registration templates
* Budget templates
* Schedule templates

### Documentation

Official documentation and useful event management resources.

### Management Platforms

* Google Forms
* Google Sheets
* Google Calendar
* Trello
* Notion
* Canva

### Free Tools

* Google Drive
* Google Meet
* Google Docs
* Google Slides
* Microsoft Forms

## Assignment Generator

Create AI-generated event management tasks.

Example:

Event Planning

* Create event proposal
* Prepare event checklist

Registration

* Build participant registration form
* Create participant database

Promotion

* Design event poster
* Prepare social media announcement

Budget

* Create event budget
* Track expenses

Event Execution

* Prepare volunteer responsibilities
* Create event-day checklist

Each assignment should include:

* Problem statement
* Required inputs
* Expected output
* Helpful resources
* Hints
* Evaluation criteria

## Event Preparation Mode

Generate tasks based on completed event requirements.

### Planning Questions

### Budget Questions

### Venue Questions

### Participant Questions

### Resource Questions

### Execution Questions

Also generate:

* Event planning sessions
* Timed preparation tasks
* Event-specific task sets
* Priority progression
* AI feedback on event plans

## Event Gap Analyzer

Compare the event plan with the required event requirements.

Example:

Event: Technical Hackathon

Completed Requirements

* Venue
* Registration

Missing Requirements

* Sponsors
* Judges
* Volunteers
* Equipment
* Promotion
* Event schedule
* Certificates

Display an **event readiness chart** and **readiness score**.

## Analytics Dashboard

Include:

* Event preparation streak
* Weekly completed tasks
* Completion percentage
* Event readiness score
* Participant registration count
* Budget utilization
* Volunteer participation
* Task completion score
* Predicted event readiness date
* Remaining tasks
* Active milestone
* Upcoming deadlines

Use animated charts and graphs.

## AI Event Coordinator Chatbot

Include an integrated chatbot that can:

* explain event planning concepts
* generate event schedules
* create task lists
* suggest event ideas
* prepare announcements
* create registration forms
* review event plans
* suggest volunteers and responsibilities
* prepare event checklists
* compare event options

## UI / UX

Design a premium futuristic college event management interface.

Theme:

* Dark mode
* Glassmorphism
* Blue/Purple neon gradients
* Animated particles
* Event network background
* Smooth transitions
* Floating action panels
* Responsive design
* Mobile-first
* Dashboard + Graph + Timeline + Calendar views

## Technology Stack

Frontend

* React
* Tailwind CSS
* Framer Motion
* React Flow
* D3.js

Backend

* Node.js
* Express.js

Database

* MongoDB

AI

* Gemini API

Authentication

* Email/password
* Google Sign-In

Generate the **complete application architecture**, database schema, API design, frontend components, backend routes, AI prompt system, adaptive event planning algorithm, and interactive event-network visualization so the platform feels like a modern AI college event management product similar to Notion, Trello, Google Calendar, and Eventbrite combined into one intelligent college event management ecosystem.
