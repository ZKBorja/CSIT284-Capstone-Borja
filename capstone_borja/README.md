# Intramurals Scoreboard and Standings Tracker

## Project Overview
During school intramural sports events, keeping track of game schedules, live scores, and team standings on paper or through chat messages is often messy and delayed. 

This application is a digital scoreboard and standings tracker built for sports organizers, players, and students. It gives users a central place to schedule matches, update scores in real-time, and automatically see updated team win-loss standings.

## Project Objectives
- To replace manual paper tracking with a simple digital app.
- To allow organizers to easily add, edit, and delete sports matches.
- To use good Object-Oriented Software Design (OOSD) principles in Flutter.
- To save and load data online using Firebase.

## Developer Information
- **Student Name:** Borja, Zidane Kristoff P.
- **Course:** BSIT 
- **Section:** 2nd Year G02

## Features
- **Match Management (Full CRUD):**
  - **Create:** Schedule new matches by picking two teams and setting the game time.
  - **Read:** Load all saved matches from the online database when opening the app.
  - **Update:** Change live game scores and update match status (Scheduled, Live, Finished).
  - **Delete:** Remove matches from the app and database.
- **Match Filtering:** Easy filter buttons to view *All*, *Live*, *Scheduled*, or *Finished* games.
- **Automatic Standings:** When a match is marked as "Finished", the winning team automatically gets a win and the losing team gets a loss.
- **Error Handling:** The app stops users from picking the same team against itself and handles internet errors safely.

## Technology Stack
- **Frontend Framework:** Flutter & Dart
- **Database:** Firebase Realtime Database (REST API)
- **Networking:** HTTP package (`http`)
- **Version Control:** Git & GitHub
- **Design System:** Material 3

## Application Architecture
- **System Architecture:** Layered MVC (Model-View-Controller) pattern separating business logic, data models, and UI screens.
- **Navigation Flow:** Tab-based bottom navigation switching between the Matches Screen and Standings Screen, with modal navigation for adding matches and updating scores.
- **Database Structure:** JSON-based tree structure stored in Firebase Realtime Database under the `matches` collection node.
- **State Management:** Stateful widgets (`StatefulWidget`) with local state lifting in `HomeScreen` combined with asynchronous HTTP calls.

## Known Limitations
- Team standings are calculated directly from match results rather than stored as a separate database table.
- There is no login system, meaning anyone using the app can view and manage matches.

## Future Improvements
- Add admin login and password authentication.
- Add push notifications for score updates.
- Support knockout tournament brackets.

## Installation and Setup Instructions
To run this project on your computer, follow these steps:

1. **Clone the repository:**
   ```bash
   git clone https://github.com/ZKBorja/CSIT284-Capstone-Borja.git