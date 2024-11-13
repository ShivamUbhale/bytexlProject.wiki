MusicMatch - Dating App with Music-Based Matching
Welcome to MusicMatch! This dating app is designed to connect people through their music tastes. Users can register, log in, set up a profile with basic details, two photos, and five songs, and interact with other users based on music compatibility. The app prioritizes users with similar music preferences on top of their dashboard and features real-time chat for matched users.

Table of Contents
[Project Setup](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#project-setup)
[App Features](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#app-features)
[Tech Stack](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#tech-stack)
[App Structure](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#app-structure)
[Key Functionalities](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#key-functionalities)
[Deployment on Localhost](https://github.com/ShivamUbhale/bytexlProject/wiki/_new?wiki%5Bname%5D=_Sidebar#deployment-on-localhost)
Project Setup
Follow the steps below to clone and run MusicMatch locally.

Prerequisites
Python 3.x
Flask
MongoDB (or any NoSQL database)
Node.js (for socket-based real-time chat)
Flask-SocketIO (for real-time messaging)
HTML, CSS, JavaScript for frontend
Installation
Clone the repository:
bash
Copy code
git clone https://github.com/your-username/MusicMatch.git
cd MusicMatch
Set up a virtual environment:
bash
Copy code
python3 -m venv venv
source venv/bin/activate   # On Windows: venv\Scripts\activate
Install dependencies:
bash
Copy code
pip install -r requirements.txt
Set up the database:
Ensure MongoDB is running locally.
Update the MongoDB connection string in app.py:
python
Copy code
app.config['MONGO_URI'] = "mongodb://localhost:27017/musicmatch"
Run the app:
bash
Copy code
flask run
Access the app on your browser at http://localhost:5000.

App Features
User Authentication
Registration: Users can register with a unique username, password, and email.
Login: Users log in using their registered credentials.
Logout: Allows users to securely log out of the app.
Profile Setup
Users can create and edit their profile by adding:
Two photos (uploaded via the profile editor).
Basic info like bio, age, location, etc.
Music preferences: Users can list up to 5 songs that define their taste.
Matching Dashboard
Displays other profiles, prioritizing those with similar music preferences.
Users can send match requests to other users.
Incoming match requests can be viewed and either accepted or declined.
Real-time Chat
Once matched, users can chat in real-time via WebSockets.
A chat interface is available for matched users with real-time message sending and receiving functionality.
Logout
Users can securely log out of the app, clearing their session.
Tech Stack
Backend: Flask
Frontend: HTML, CSS (inline), JavaScript
Database: MongoDB
Real-time Communication: Flask-SocketIO and WebSockets
Deployment: Localhost


