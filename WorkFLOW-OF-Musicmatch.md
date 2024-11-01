

## **MusicMatch Application Workflow

1. User Authentication and Account Creation- Register:
  New users go to the Registration page to create an account, entering their name, email, password, and basic details.
Login: 
  Registered users log in using their email and password. If login is successful, they are redirected to the Dashboard.
Session Management: 
  Once logged in, a user session is created to track the user throughout the app. Only logged-in users can access the main app features.

2. Dashboard Overview
  Welcome Display:  
  The dashboard displays a personalized welcome message with the user’s name.
    Viewing Other Users and Matches: 
  Matches Section: Shows a list of users the current user has matched with, including a      link to view their profile and a message box to initiate or continue conversations.
  Other Users Section: Displays other users who have not yet matched with the current user, with the option to view profiles or initiate a match.

3. Profile Viewing
View Profile:
  Users can click on any profile link in the Matches or Other Users sections to see another user's profile. This profile view includes the user’s playlist and basic profile information, helping users make better matching decisions.

4. Matching and Chatting
  Matching with Other Users: 
  In the Other Users section, clicking the Match button sends a match request. Once matched, the other user moves to the Matches section on the dashboard, making them available for direct messaging.
  Real-Time Messaging:  
  Users can chat with their matches using an integrated message box within the dashboard. Messages are sent asynchronously using JavaScript, providing a real-time chat experience. All conversations are saved in the database, allowing users to pick up chats at any time.

5. Editing and Managing Profiles
    Edit Profile Option: 
  The dashboard has an Edit Profile option, enabling users to update their information, change profile pictures, and modify their playlists. This keeps their profile relevant and their playlist up-to-date for future matches.

6. Logout
    Session Termination:
  When users are done, they click the Logout button, which ends their session and redirects them to the login page. This ensures account security.

---

 Technical Components
- Backend (Flask):
  Routes handle user authentication, profile management, matching, and message sending. Flask manages user sessions and ensures smooth page rendering.
- Frontend (HTML, CSS, JavaScript): 
  - HTML/CSS:The interface is designed to look like Bumble, using a light green color scheme and a playful font style.
  - JavaScript: Interactive elements, such as real-time chat and asynchronous form submission, are handled via JavaScript and fetch API.
- Database (MongoDB): 
  MongoDB collections store user details, messages, and match data, allowing seamless data retrieval and updates for each user interaction.



## [Flowchart (1).pdf](https://github.com/user-attachments/files/17596212/Flowchart.1.pdf)
