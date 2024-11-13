

# MusicMatch - Dating App Documentation

## Overview

**MusicMatch** is a Flask-based dating app that allows users to match with others based on shared music interests. The app features user registration, profile editing, a dashboard to view other users' profiles, the ability to send and receive match requests, real-time chat with matches, and prioritizing profiles based on music similarity.

---

## Table of Contents

1. [Features](#features)
2. [Tech Stack](#tech-stack)
3. [System Architecture](#system-architecture)
4. [Project Structure](#project-structure)
5. [Setup and Installation](#setup-and-installation)
6. [How to Use the App](#how-to-use-the-app)
7. [Key Components](#key-components)
    - [Backend (Flask)](#backend-flask)
    - [Frontend (HTML/CSS/JS)](#frontend-htmlcssjs)
8. [Real-Time Chat Functionality](#real-time-chat-functionality)
9. [Music Recommendation and Matching](#music-recommendation-and-matching)
10. [API Endpoints](#api-endpoints)
11. [Testing and Debugging](#testing-and-debugging)
12. [Future Improvements](#future-improvements)
13. [Conclusion](#conclusion)

---

## Features

- **User Registration**: Users can register by providing an email, username, password, profile photo, and favorite songs.
- **User Authentication**: Login functionality with secure password hashing.
- **Profile Editing**: Users can edit their profile, including changing photos and music preferences.
- **Dashboard**: Displays other users' profiles with an option to send match requests.
- **Match Requests**: Users can send and receive match requests, and accept or decline them.
- **Real-Time Chat**: Once matched, users can chat in real-time via a chat interface.
- **Music-Based Matching**: Users with similar music tastes are prioritized in the match dashboard.

---

## Tech Stack

- **Backend**: Python (Flask)
- **Frontend**: HTML, CSS (inline), JavaScript
- **Database**: SQLite or MongoDB (for production)
- **Real-Time Chat**: WebSockets using Flask-SocketIO
- **Music API**: Spotify API or custom similarity algorithm for music-based matching

---

## System Architecture

1. **Frontend**: The user-facing part of the app, built using HTML, inline CSS, and JavaScript. It handles the UI and sends requests to the Flask backend.
2. **Backend**: Handles user authentication, profile management, match requests, and chat functionality. It communicates with the database and manages WebSockets for real-time chat.
3. **Database**: Stores user data, including profile information, match requests, and chat messages.

---

## Project Structure

```
MusicMatch/
│
├── app.py                   # Main Flask application
├── static/
│   ├── js/
│      └── chat.js 
       └── app.js 
│   
├── templates/
│   ├── index.html           # Home page
│   ├── login.html           # Login page
│   ├── register.html        # Registration page
│   ├── profile.html         # Profile editing page
│   ├── dashboard.html       # Dashboard to view matches
│   ├── chat.html            # Chat interface
│   └── base.html            # Base layout template
├── models.py                # Database models
├── forms.py                 # Flask-WTForms for input validation
├── requirements.txt         # Python dependencies
├── config.py                # Configuration file (e.g., for environment variables)
└── README.md                # Project README file
```

---

## Setup and Installation

### Prerequisites

- Python 3.x
- Flask
- Flask-SocketIO (for real-time chat)
-  MongoDB


### Step-by-Step Installation

1. **Clone the repository**:
   ```bash
   git clone https://github.com/your-repo/musicmatch.git
   cd musicmatch
   ```

2. **Create a virtual environment**:
   ```bash
   python3 -m venv venv
   source venv/bin/activate
   ```

3. **Install the dependencies**:
   ```bash
   pip install -r requirements.txt
   ```

4. **Set up environment variables** (in `.env` file):
   ```bash
   FLASK_APP=app.py
   FLASK_ENV=development
   SECRET_KEY=your-secret-key
   ```

5. **Run the app**:
   ```bash
   flask run
   ```

6. **Access the app**:
   Open `http://127.0.0.1:5000` in your browser.

---

## How to Use the App

### 1. Registration

- Navigate to `/register` to create an account.
- Fill in your basic info, add photos, and select your favorite songs.
  
### 2. Login

- Use `/login` to access your account.

### 3. Edit Profile

- Go to `/profile` to update your information, upload new photos, or change your favorite songs.

### 4. Match Dashboard

- View other users on the `/dashboard`.
- Send match requests and manage incoming requests.

### 5. Chat

- Once matched, you can chat in real-time by navigating to the `/chat` page.

---

## Key Components

### Backend (Flask)

The backend manages all user authentication, profile data storage, and interaction logic. It includes several routes for user actions:

- `/register`: Handles user registration.
- `/login`: User login with session management.
- `/dashboard`: Display other users' profiles.
- `/send-match-request`: Send match requests.
- `/accept-match-request`: Accept incoming match requests.
- `/chat`: Real-time chat interface using WebSockets.

### Frontend (HTML/CSS/JS)

The frontend is a responsive and dynamic interface, primarily built with:

- **HTML** for structure
- **Inline CSS** for styling
- **JavaScript** for dynamic behavior, such as sending match requests and handling real-time chat updates.

---

## Real-Time Chat Functionality

- The chat feature uses **Flask-SocketIO** to establish real-time communication between matched users.
- Messages are emitted through a WebSocket channel, ensuring instant delivery and reception.
- Chat data is stored in the database for persistence, allowing users to resume conversations.

### Key JavaScript (Chat)

```javascript
var socket = io.connect('http://' + document.domain + ':' + location.port);

socket.on('connect', function() {
    console.log('WebSocket connection established.');
});

socket.on('message', function(msg) {
    document.getElementById('chat').innerHTML += `<p>${msg}</p>`;
});

function sendMessage() {
    var msg = document.getElementById('message').value;
    socket.emit('message', msg);
    document.getElementById('message').value = '';
}
```

---

## Music Recommendation and Matching

The app uses a similarity algorithm (or a Spotify API integration) to compare users' favorite songs and prioritize profiles with similar music preferences.

1. **User Song Preferences**: Users can add up to 5 favorite songs to their profile.
2. **Matching Algorithm**: The algorithm compares user playlists and ranks profiles with similar music at the top of the dashboard.

---

## API Endpoints

- `POST /register`: Create a new user.
- `POST /login`: Authenticate a user.
- `GET /dashboard`: Fetch and display other users' profiles.
- `POST /send-match-request`: Send a match request to another user.
- `POST /accept-match-request`: Accept a received match request.
- `GET /chat`: Open chat window with a matched user.

---

## Testing and Debugging

- **Unit Testing**: The app can be tested using Python's `unittest` framework.
- **Error Handling**: Flask's error handlers catch any exceptions and return user-friendly error messages.
- **Debug Mode**: During development, `FLASK_ENV=development` will allow auto-reload and better error visibility.

---

## Future Improvements

1. **Advanced Music Matching**: Deeper integration with music APIs to improve the playlist-matching algorithm.
2. **Profile Customization**: Allow users to personalize profiles with more information and preferences.
3. **Mobile Optimization**: Enhance mobile responsiveness for a better user experience on smaller devices.
4. **Push Notifications**: Implement notifications for new match requests and chat messages.

---

## Conclusion

MusicMatch is a unique dating app that emphasizes the power of music in bringing people together. It offers a simple, intuitive interface with strong backend functionality, ensuring a smooth user experience for matching and chatting.

---

This documentation provides an overview of the app's features, setup, and functionality. Future improvements will continue to enhance user interaction and matching efficiency.

--- 

### End of Document

Feel free to update or expand upon any section as the app evolves.
