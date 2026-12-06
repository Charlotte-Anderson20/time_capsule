Digital Time Capsule

A responsive digital time capsule web application that allows users to write messages to their future selves, set specific unlock dates, and track live countdowns. Built with HTML, CSS, JavaScript, and LocalStorage.

Features

Create Time Capsules: Write personal messages and give each capsule a title.

Set Unlock Dates: Choose a specific date when your message becomes available.

Live Countdown: Track the remaining days, hours, minutes, and seconds.

Automatic Unlocking: Messages become visible when their scheduled unlock date arrives.

Local Storage: Save multiple time capsules directly in the browser.

Delete Capsules: Remove saved capsules whenever needed.

Responsive Design: Access the application on desktop and mobile devices.

Input Validation: Prevent empty submissions and past unlock dates.

Tech Stack

HTML5

CSS3

JavaScript (ES6+)

LocalStorage API

Vitest

jsdom

Getting Started

Follow these steps to run the project locally.

Prerequisites

Node.js and npm

A modern web browser

Git (optional)

1. Clone the Repository

git clone https://github.com/Charlotte-Anderson20/time_capsule.git

2. Navigate to the Project Folder

cd time_capsule

3. Install Dependencies

npm install

4. Launch the Application

Since this project uses JavaScript ES modules, run it through a local development server rather than opening the HTML file directly.

For example, if you use the VS Code Live Server extension:

Open the project folder in VS Code.

Install the Live Server extension if necessary.

Right-click index.html.

Select Open with Live Server.

The application will open in your browser.

How It Works

Enter a title for your time capsule.

Write a personal message to your future self.

Select an unlock date.

Submit the form to save your time capsule.

View the countdown while your message remains sealed.

Return after the unlock date to read your message.

Data Storage

The application uses the browser's LocalStorage API to store time capsule information.

Each capsule contains:

A unique ID

Title

Message

Selected unlock date

Unlock timestamp

Creation timestamp

Data is stored locally in the browser under the key dearTomorrowCapsules.

Note: LocalStorage data belongs to the browser and device being used. It is not synchronized across devices and may be lost if browser storage is cleared. LocalStorage is not encrypted, so it should not be used to store sensitive or confidential information.

Project Structure

time_capsule/
│
├── index.html
├── package.json
├── package-lock.json
│
├── src/
│   ├── app.js
│   └── timeCapsuleUtils.js
│
└── tests/
    └── timeCapsuleUtils.test.js

Testing

This project uses Vitest for unit testing utility functions.

The test suite covers:

localToday() – Local date formatting

getCapsules() – Retrieving saved capsules

saveCapsules() – Saving capsules to LocalStorage

escapeHTML() – Escaping HTML special characters

unlockTime() – Converting dates into timestamps

formatDate() – Formatting dates for display

remainingParts() – Calculating countdown values

Run Tests

Install dependencies:

npm install

Run the test suite:

npm test

Run tests in watch mode:

npm run test:watch

Screenshots

Screenshots of the application interface will be added here.

<!-- Add screenshots after uploading them to your repository. -->

Example:

![Digital Time Capsule - Home Page](screenshots/homepage.png)

![Digital Time Capsule - Time Capsule List](screenshots/capsules.png)

Future Improvements

Add user authentication.

Implement cloud-based data storage.

Add email notifications for upcoming unlock dates.

Allow users to edit existing time capsules.

Add export and backup functionality.

License

This project is licensed under the MIT License.

Author

YANANT LIN LATT

GitHub: Charlotte-Anderson20