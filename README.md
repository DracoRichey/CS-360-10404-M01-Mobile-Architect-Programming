# CS-360-10404-M01-Mobile-Architect-Programming
Overview
The WeightTracker app was developed for CS-360 to demonstrate the full mobile app development process, from design to implementation. The app allows users to create an account, log in, and record their daily weight entries. All data is stored locally using an SQLite database, so the app works offline and keeps information private.

Requirements and Goals
The goal of the app was to give users an easy and secure way to track their weight over time. It was designed for people who want a simple, private, and reliable health tracking tool without internet access or ads. Users can add, update, delete, and view their weight entries, and all data is saved even after the app closes.

User Interface Design
The app includes two main screens:

Login Screen – allows users to create an account or log in.

Main Screen – displays a list of weights and lets users add, edit, or delete entries.

The design is clean and simple, using clear buttons, text fields, and spacing. The focus was on making the app easy to use and accessible to anyone.

Development Process
The app was built in Android Studio using Java and SQLite. I started with the interface from Project Two, then connected it to a database in Project Three. The DatabaseHelper class manages user accounts and weight data, and the MainActivity handles user input and display. I used organized code, comments, and consistent naming to keep everything clear and easy to manage.

Testing and Debugging
Testing was done through the Android Emulator. I checked that accounts could be created, users could log in, and that all CRUD (Create, Read, Update, Delete) features worked correctly. I also verified that the database kept data after closing the app. This process helped find and fix layout and logic issues before final submission.

Innovation and Challenges
One of the main challenges was keeping the database communication stable and preventing crashes. I solved this by testing each database function separately and using simple, clear logic in my queries. Designing a layout that looked clean on different screen sizes was another challenge that required trial and error.

Successes and Key Skills Demonstrated
I was most successful in setting up and managing the database while connecting it smoothly to the user interface. This project showed my ability to plan, build, and test a full Android application while using user-centered design and best coding practices.
