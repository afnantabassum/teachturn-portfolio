
# TeachTurn

### An Intelligent Peer-to-Peer Skill Exchange Platform for University Students

**Final Year Capstone Project | Under Active Development**

![Flutter](https://img.shields.io/badge/Flutter-24292F?style=flat-square&logo=flutter&logoColor=white)
![Dart](https://img.shields.io/badge/Dart-24292F?style=flat-square&logo=dart&logoColor=white)
![Firebase](https://img.shields.io/badge/Firebase-24292F?style=flat-square&logo=firebase&logoColor=white)
![Git](https://img.shields.io/badge/Git-24292F?style=flat-square&logo=git&logoColor=white)
![Status](https://img.shields.io/badge/Status-In%20Development-24292F?style=flat-square)

---

## Project Overview

A student who teaches SQL can use the credits they earn to learn debate from another student. TeachTurn helps university students find a peer, compare schedules, and agree on a session.

**Development snapshot · December 2026** — Approximately 80% complete by project estimate. The screenshots show the Android development build. End-to-end testing is still in progress.

## Inside the App

Select a screenshot to open it at full size. Each example shows a separate screen state.

| 1. Set availability | 2. Compare a teacher | 3. Track a request |
|:---:|:---:|:---:|
| [![Weekly schedule with hourly slots in Dhaka time](weekly-availability.jpg)](weekly-availability.jpg) | [![Teacher match of 79 percent with four shared hours](match-score.jpg)](match-score.jpg) | [![Accepted request to learn debate](accepted-request.jpg)](accepted-request.jpg) |
| Choose hours by day in the local time zone. | See how each factor contributes to the score. | Check incoming and outgoing requests. |

## Why This Teacher Scored 79%

The matching screen explains a recommendation with four weighted factors. In this example, the teacher offers the requested skill and shares four weekly hours with the learner.

| Factor | Maximum points | Example points | Basis |
|---|---:|---:|---|
| Skill relevance | 40 | 40.00 | The requested skill is offered. |
| Proficiency | 25 | 16.67 | The teacher reports intermediate proficiency. |
| Availability | 20 | 13.33 | The score reflects the proportion of the learner’s hours that overlap. |
| Teacher rating | 15 | 9.00 | There are no reviews yet, so the app uses its default contribution. |
| **Total** | **100** | **79.00** | **Compatibility score** |

The 79% measures compatibility for one example. It does not measure prediction accuracy or project completion.

## Application Architecture

This high-level view shows the Flutter client and the Firebase services used by the project.

~~~mermaid
flowchart TD
    A[Student] --> B[Flutter app in Dart]
    B -->|Sign in| C[Firebase Authentication]
    B -->|Read and write data| D[Cloud Firestore]
    C -->|User identity| B
    D --> E[Profiles and skills]
    D --> F[Availability and requests]
    D --> G[Sessions and credits]
~~~

## Problem Statement

University students often possess valuable technical and non-technical skills but lack a structured platform for exchanging knowledge.

TeachTurn aims to address this challenge by providing an accessible, organized, and collaborative learning environment.

## Project Objectives

- Promote collaborative learning among university students.
- Connect students based on teaching and learning preferences.
- Facilitate learning through a credit-based exchange system.
- Provide structured session booking and management.
- Encourage accessible and affordable skill development.
- Build a secure and user-friendly mobile application.

## Features in the Development Build

The current screens show profile editing, skill proficiency selection, weekly availability, match explanations, request status, session proposals, and available and reserved credit balances.

## Full Project Scope

The table covers the intended product, including features that still need verification.

| Feature | Description |
|---|---|
| Authentication | User registration, login and guest access |
| Student Profiles | Personal profiles and skill information |
| Skill Cards | Teaching skills, learning interests and availability |
| Intelligent Matching | Discovery of suitable skill exchange partners |
| Session Booking | Online and in-person learning appointments |
| Private Messaging | Communication between session participants |
| Skill Credits | Earn credits by teaching and spend credits to learn |
| Session Management | Exchange requests and session lifecycle management |
| Ratings and Reviews | Feedback following completed learning sessions |

## How TeachTurn Works

1. Create an account and complete a student profile.
2. Add skills to teach and skills to learn.
3. Discover suitable learning partners.
4. Send an exchange request or book a learning session.
5. Complete the learning session.
6. Earn or spend skill credits.
7. Provide ratings and feedback.

## Technology Stack

| Component | Technology |
|---|---|
| Mobile Application | Flutter |
| Programming Language | Dart |
| Backend | Firebase |
| Database | Cloud Firestore |
| Authentication | Firebase Authentication |
| Development Environment | Visual Studio Code |
| Version Control | Git and GitHub |

## My Role and Responsibilities

**Afnan Tabassum — Frontend and Backend Development**

My development responsibilities include:

### Frontend Development

- Flutter application development
- User interface design and implementation
- Navigation and screen integration
- Authentication and profile interfaces
- Integration of frontend features with backend services

### Backend Development

- Firebase integration
- Authentication and authorization
- Firestore database design
- Skill exchange and matching logic
- Exchange request lifecycle management
- Session booking and credit system development
- Security rules and access control

### Testing and Development

- Application functionality testing
- Backend logic testing
- Debugging and issue resolution
- Git-based version control
- Feature integration and code maintenance

## Project Team

| Team Member | Responsibility |
|---|---|
| Afnan Tabassum | Frontend and Backend Development |
| Ananya Chakraborty | Frontend-related Responsibilities |
| Samiya Islam | Research, Thesis and Documentation |

## Academic Information

- Project Type: Final Year Capstone Project
- Department: Information and Communication Engineering
- University: Daffodil International University
- Country: Bangladesh

## Development Status

Work continues on administration, dispute handling, final acceptance testing, and release preparation.

This repository serves as the public portfolio of the project. The main development repository is maintained separately.

## Upcoming Portfolio Updates

- Recorded walkthrough of a complete exchange
- Database schema
- Technical implementation details
- Verified testing results
- Final project documentation

---

**TeachTurn | Learn. Teach. Exchange.**
