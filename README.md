Real-Time Chat Application using Flask and JavaScript

This is a real-time chat application built using Flask, HTML, CSS, JavaScript, and SQLite. The goal of this project is to allow users to register, log in, and communicate in a shared chatroom in real time. It is designed to be simple yet functional, making it a great learning resource for understanding how real-time communication works in web applications using WebSockets.

Users start by registering an account using the registration page. Once registered, they can log in using valid credentials. User information is stored securely in a local SQLite database. After successful authentication, users are redirected to the main chatroom. The application uses Flask sessions to maintain user login state, ensuring that only authenticated users can access the chat interface.

The chat interface allows users to send and receive messages instantly. JavaScript is used on the client side to listen for user input and send messages to the server. The server then broadcasts the messages to all connected users using WebSockets, ensuring real-time message delivery without needing to reload the page.

The project has a modular structure. All frontend templates are stored in the templates folder, including the login page, registration page, layout file, and chatroom. The layout file is used as a base template to maintain consistency across pages. The chat functionality is written in a separate JavaScript file located in the static/js directory. The styling for the entire application is handled through a CSS file stored in static/css.

Backend logic is written in app.py which manages routes, sessions, and WebSocket events. models.py handles interactions with the SQLite database, such as creating and verifying users. The users.db file stores all registered users.

This project can be extended with additional features such as private messaging, message history storage, chatroom lists, user status indicators, and file sharing. It is ideal for students and beginner developers who want to understand how frontend and backend components interact in real-time systems.

This application demonstrates how Python with Flask can be combined with JavaScript to build interactive, real-time web apps.
