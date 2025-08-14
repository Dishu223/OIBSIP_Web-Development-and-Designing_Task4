Front-End Login Authentication System
A complete front-end user authentication system built to simulate a real-world user registration and login experience. 
This project includes multiple pages, real-time validation, and modern UX features to ensure a secure and user-friendly flow.

Live Demo: [https://www.linkedin.com/posts/divyanshu-sharma-9807202b4_oasisinfobyte-oasisinfobytefamily-internship-activity-7361720779689857024-0_gS?utm_source=share&utm_medium=member_desktop&rcm=ACoAAEuRu3AB75E8t7m6nJeN7xTh5wVY6L_KmSI]

Objective
The goal of this project was to build a comprehensive front-end simulation of a user authentication system. 
The focus was on creating a clean user interface, handling form validation, managing user sessions, and implementing common security-related UX features, all using only client-side technologies.

Steps Performed
Multi-Page Structure: The application was split into three distinct pages for a logical user flow:

Register Page: For new user sign-ups.

Login Page: For existing users to sign in.

Welcome Page: A secured page only accessible to logged-in users.

User Data Simulation: The browser's localStorage was used as a simple database to store registered user accounts (username, email, and a simulated hashed password).

Session Management:

sessionStorage is used for standard logins, meaning the user is logged out when the browser tab is closed.

The "Remember Me" feature was implemented using localStorage, which persists the login even after the browser is closed and reopened.

Advanced UX & Security Features:

Password Strength Meter: On the registration page, a visual bar and text label provide real-time feedback on the password's strength as the user types.

Show/Hide Password Toggle: An "eye" icon was added to all password fields, allowing users to toggle the visibility of their input to prevent typos.

"Forgot Password" Flow: A simulated password recovery page was created. 
Users can enter their email, and the application retrieves and displays their saved password (with a clear warning that this is for demonstration purposes only).

UI Design: A sleek, dark "glassmorphism" theme was created for the UI. The design also includes UI-only buttons for social logins (Google, GitHub) to demonstrate awareness of modern design patterns.

Tools Used
HTML5: For creating the structure of the forms and pages.

CSS3: For the "glassmorphism" UI, starry background, and responsive design.

JavaScript (ES6+):

Web Storage API (localStorage & sessionStorage): To simulate the user database and manage login sessions.

DOM Manipulation: To provide real-time feedback and handle form submissions.

Client-Side Routing: Simple window.location.href was used to navigate between the different pages.

Outcome
This project successfully replicates the complete front-end experience of a modern authentication system. It demonstrates a strong understanding of form handling, client-side data storage, session management, and the implementation of crucial UX features that improve both usability and security.
