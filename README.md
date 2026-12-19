# EventTracker
# EventTrack – Android Event Tracking Application

## Project Overview

EventTrack is an Android event-tracking application developed to help users organize their daily schedules, appointments, meetings, study sessions, and important deadlines. The primary goal of the application is to provide a simple and accessible platform where users can manage their events without relying on complicated scheduling tools.

The application allows users to register an account, securely sign in, and create, view, edit, and delete events. Each event contains a name, date, and time. The application uses a local SQLite database to store user accounts and event information while associating each event with the account that created it. Passwords are protected using salted PBKDF2 hashing rather than being stored as plain text.

An additional feature allows users to save a phone number and enable optional SMS reminders. WorkManager schedules reminders approximately 24 hours before an event, or as soon as possible when an event is scheduled less than 24 hours in advance.

The application was designed primarily for individuals who need a straightforward way to manage their commitments and receive reminders about upcoming activities.

## 1. Application Requirements and Goals

The main requirement of EventTrack was to develop a functional Android application that addresses the everyday scheduling and organization needs of users. I wanted to create an application that provides essential event-management functionality while maintaining a simple user experience.

The core requirements included:

- User registration and secure authentication.
- Creating events with a name, date, and time.
- Viewing previously created events.
- Editing existing event information.
- Deleting events that are no longer needed.
- Storing account and event information using SQLite.
- Associating events with individual user accounts.
- Providing optional SMS reminders through WorkManager.

The overall goal was to make event management convenient and accessible without introducing unnecessary features or complicated navigation.

## 2. User Interface Design and Features

The UI design was developed around the needs of users who want to manage their schedules quickly and efficiently. I focused on creating a straightforward navigation experience and ensuring that the essential application features were easy to access.

The main screens and functionality included account registration, sign-in, event management, and event creation or editing. These screens support the primary user journey, beginning with account access and continuing through the process of organizing events.

I considered several user-centered design principles while developing the interface:

- **Simplicity:** Keeping the main functionality straightforward so users can create and manage events without unnecessary steps.
- **Consistency:** Maintaining a consistent layout and interaction pattern throughout the application.
- **Accessibility:** Considering readability, scrolling, keyboard behavior, and different emulator screen sizes.
- **User control:** Making SMS reminders optional so users can continue using the application even if they decline SMS permissions.
- **Feedback:** Ensuring that users can understand and manage their event information through the application's interface.

I believe the design was successful because it prioritized the application's primary purpose rather than overwhelming users with unnecessary functionality.

## 3. Application Development Approach

I approached the development process by breaking the application into smaller functional components and implementing the essential features systematically.

I began with the application's core requirements and UI design, then worked on implementing account management, database operations, event management, and reminder functionality.

One important part of the development process was integrating SQLite for persistent local storage. I needed to ensure that account information and event records were stored correctly and that events remained associated with the appropriate user.

I also implemented salted PBKDF2 password hashing to improve account security. For background processing, I used WorkManager to schedule reminder tasks independently of the application's active screen.

Some techniques and strategies I used included:

- Breaking larger requirements into smaller development tasks.
- Implementing and testing individual features before integrating them.
- Using structured database operations for storing and retrieving information.
- Validating user inputs to prevent incomplete or invalid records.
- Separating user accounts and their associated events.
- Using background task scheduling for reminder functionality.

These strategies can be applied to future software projects because they make development more organized, simplify troubleshooting, and help identify problems before they affect the entire application.

## 4. Testing and Quality Assurance

Testing was an important part of ensuring that EventTrack behaved as expected. I tested the application using an Android emulator and planned additional testing on a physical Android device to identify potential differences in behavior.

The testing process covered several areas:

- Registering new accounts and testing valid and invalid sign-in attempts.
- Checking incomplete fields and invalid user inputs.
- Creating, editing, and deleting events.
- Closing and reopening the application to verify data persistence.
- Checking that different accounts could access only their own events.
- Testing date and time validation.
- Examining the interface on different emulator screen sizes.
- Testing reminder scheduling and permission handling.
- Checking how the application responded when reminders were disabled or events were modified or deleted.

During emulator testing, Logcat showed that the reminder worker submitted an SMS request. However, I recognized that successful background worker execution does not necessarily confirm actual SMS delivery. End-to-end delivery therefore requires separate testing on a SIM-enabled device or an appropriate supported test environment.

This process helped me understand that testing is not simply about checking whether an application launches successfully. It involves examining different user scenarios, identifying edge cases, and verifying that individual components work together reliably.

## 5. Challenges and Innovation

One of the more interesting challenges during development was implementing SMS reminders while considering Android's background execution and permission requirements.

Scheduling a reminder is not the same as immediately performing an operation while the application is open. WorkManager provided a way to schedule background work, but I also needed to consider what would happen if users changed an event, deleted it, or declined SMS permission.

I addressed this by making reminders optional and considering permission handling and reminder cancellation as part of the application workflow.

Another important consideration was ensuring that event records remained associated with the correct user account. Since the application supports multiple accounts on the same device, database operations needed to account for the currently authenticated user.

I also learned to distinguish between what can be verified in an emulator and what requires testing in a real-world environment. This changed how I approached quality assurance and helped me recognize the importance of testing beyond the basic development environment.

These challenges encouraged me to think beyond implementing individual features and consider how the application would behave from the user's perspective.

## 6. Demonstration of Knowledge and Skills

The component in which I believe I demonstrated my knowledge most successfully was the integration of SQLite database management with user authentication and event management.

This component required me to understand how user accounts and event records interact, how information is stored and retrieved, and how to maintain separation between different users.

I also gained practical experience with password hashing, input validation, and persistent local storage. These concepts are important in real-world application development because applications must not only provide functionality but also protect user information and maintain data integrity.

The implementation of WorkManager for optional reminders was another valuable learning experience because it introduced me to background processing and the challenges associated with mobile operating systems.

Overall, EventTrack allowed me to combine user-centered design principles with practical Android development skills and gain a better understanding of the complete mobile application development process.

## AI Assistance Acknowledgment

Generative AI tools were used to assist with code troubleshooting, implementation examples, and organizing the project documentation and reflection. I reviewed the generated suggestions, worked through the application implementation, and am responsible for understanding, testing, and verifying the submitted work. AI assistance was used as a supporting resource rather than a replacement for my own learning and development work.
