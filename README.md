# Study Tracker

#### Video Demo: https://www.youtube.com/watch?v=-Ma3QRjVvwM

#### Author: Tasnim Al Sahat

## Description

Study Tracker is a web-based study planning and progress tracking application built to help students organize their academic preparation. Preparing for examinations often involves managing multiple subjects, chapters, study targets, coaching courses, routines, and daily study hours. Keeping track of all these things manually can become difficult. Study Tracker brings these activities together in one place.

The application is particularly useful for students preparing for admission examinations or other academic goals. It provides a structured way to organize study materials, record progress, and review completed work. Instead of using separate notebooks or spreadsheets for different activities, students can use one application to manage their study routine.

## Features

### 1. Subject and Chapter Management
Students can organize their academic preparation by subjects and chapters. This makes it easier to keep track of what they need to study and monitor their progress.

### 2. Daily Study Tracking
The application allows students to record their study hours. These records help them review their study activity and understand how they are spending their time.

### 3. Custom Study Targets
Students can create and manage targets for different types of academic activities, including question bank practice, lectures, and notes. This helps divide larger study goals into smaller tasks.

### 4. Course Management
Students can manage multiple coaching courses in one place. They can also save useful course links and discussion group links for easier access.

### 5. Routine Management
The routine section brings course schedules together so students can view their routines without checking multiple sources separately.

### 6. Progress and History
The application includes progress charts and a history section to help students review their study activity and academic progress.

### 7. Settings and Customization
Students can access application settings and choose from multiple color themes. The interface also includes navigation and notification components to make the application easier to use.

## Technologies Used

The project uses the following technologies:

- **React 18:** Used to build the user interface with reusable components.
- **Vite:** Used as the development server and build tool.
- **Tailwind CSS v4:** Used for styling and layout.
- **React Router DOM:** Used for navigation between application sections.
- **Chart.js:** Used to display study and progress information through charts.
- **Browser Local Storage:** Used to save application data locally without requiring users to create accounts.

## Project Structure

The main files and folders are organized as follows:

- `index.html`: The main HTML document used to load the application.
- `src/main.jsx`: The JavaScript entry point that initializes the React application.
- `src/App.jsx`: The main application component that organizes the application structure.
- `src/index.css`: Contains the application's global CSS styles.
- `src/context/StudyContext.jsx`: Provides shared study-related application state through React Context.
- `src/components/Settings/Settings.jsx`: Contains the settings interface.
- `src/components/Subjects/`: Contains the subject-related components.
- `src/components/Today/Today.jsx`: Contains the daily study dashboard.
- `src/components/History/History.jsx`: Handles the study history section.
- `src/components/Completion/Completion.jsx`: Contains the completion-related interface.
- `src/components/Layout/Toast.jsx`: Provides notification messages.
- `src/components/Layout/TopBar.jsx`: Contains the application's top navigation bar.
- `src/components/Layout/ThemeDrawer.jsx`: Provides the theme selection interface.
- `src/components/Routine/Routine.jsx`: Contains the routine management section.
- `src/components/Courses/Courses.jsx`: Contains the course management section.
- `src/components/Progress/Progress.jsx`: Displays study progress information.
- `src/assets/`: Contains visual assets used by the application.
- `public/`: Contains publicly accessible static assets.
- `package.json`: Defines project dependencies and available scripts.
- `package-lock.json`: Records the dependency versions used by npm.
- `vite.config.js`: Contains Vite configuration.
- `vercel.json`: Contains deployment configuration.

## Data Storage

Study Tracker uses browser Local Storage instead of a remote database or server. This means users do not need to register or log in to use the application. Their saved information is stored in the browser on their own device.

One advantage of this approach is simplicity: the application does not require backend infrastructure or user accounts. However, locally stored information is not automatically synchronized between different devices or browsers. Clearing browser storage may also result in losing saved application data.

## Installation and Execution

To run the project locally, you need Node.js and npm installed.

First, download or clone the repository:

```bash
git clone https://github.com/t4sn33m-s4h4t/Study-Tracker.git
cd Study-Tracker
```

Install the dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Vite will provide a local development URL that can be opened in a web browser.

To create a production build, run:

```bash
npm run build
```

## Design Choices

I chose React because the application contains several related sections that benefit from reusable components and shared state. Separating the interface into components makes the project easier to organize and maintain.

I used React Context to share study-related state across different parts of the application. This helps different sections access relevant information without passing the same data through many levels of components.

I chose Local Storage because the main purpose of the application is personal study tracking. Requiring an account and a backend database would add complexity to a tool that can work directly in the browser. This approach also allows students to use the application without registration.

The application uses Chart.js to present progress information visually. Charts make it easier to understand study activity than relying only on numerical records.

## Author

**Tasneem Sahat**

GitHub: https://github.com/t4sn33m-s4h4t

Repository: https://github.com/t4sn33m-s4h4t/Study-Tracker
