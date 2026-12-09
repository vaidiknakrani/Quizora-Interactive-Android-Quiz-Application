# Quizora – Interactive Android Quiz Application

**An Android quiz application for creating quizzes, tracking performance, reviewing answers, and challenging friends offline through Ghost Match.**

Quizora is a native Android app built with **Java and XML**. It combines quiz creation, answer review, performance analytics, streaks, class leaderboards, and an offline **Ghost Match** challenge mode into one learning and practice experience, with local data storage through Room.

* * *

## 📌 Table of Contents

- [Overview](#overview)
- [Problem Statement](#problem-statement)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [End-to-End Workflow](#end-to-end-workflow)
- [How Scoring, Rankings, and Streaks Work](#scoring-rankings-streaks)
- [Technology Stack](#technology-stack)
- [Database Design](#database-design)
- [Project Structure](#project-structure)
- [Installation and Setup](#installation-and-setup)
- [Testing](#testing)
- [Download and Try the App](#download-and-try-the-app)
- [Responsible Use](#responsible-use)
- [Future Enhancements](#future-enhancements)
- [Resume-Ready Project Summary](#resume-ready-project-summary)
- [Author](#author)

<a id="overview"></a>

## 🎯 Overview

Quizora is an Android quiz application that lets users create and attempt quizzes, review their answers, follow their progress over time, and compete with friends through offline Ghost Match challenges.

Instead of treating a quiz as a one-time activity, Quizora records attempts and turns them into useful feedback: accuracy trends, score distributions, subject-wise and quiz-wise breakdowns, daily streaks, and class-based leaderboards.

### Project Highlights

- **Quiz creation:** Users can create their own quizzes.
- **Answer review:** Users can go back over their answers after an attempt.
- **Performance tracking:** Analytics show participation, accuracy over time, score distribution, and per-subject and per-quiz breakdowns.
- **Ghost Match:** Offline challenges with friends.
- **Class leaderboards and streaks:** Students are grouped by a class code and ranked by their best attempts, with streak badges for consistent practice.
- **Local persistence:** Data is stored on the device using Room.
- **Built with Java and XML:** Native Android development using the standard Android toolchain.

<a id="problem-statement"></a>

## 🚨 Problem Statement

Self-study quizzes are often disconnected from any record of progress. Learners may complete a quiz without being able to review mistakes, see improvement over time, or compare their results with peers in a fair way.

Common challenges include:

- No easy way to build custom practice quizzes on a phone.
- Limited review of which answers were right or wrong.
- Little visibility into progress across subjects and quizzes.
- Low motivation without streaks, rankings, or friendly competition.
- Challenges that depend on a constant internet connection.

### Our Solution

Quizora brings quiz creation, review, analytics, streaks, leaderboards, and offline friend challenges into a single Android app. Results are stored locally, so core features work without a backend server.

<a id="key-features"></a>

## ✨ Key Features

### 1. Quiz Creation

- Create custom quizzes within the app.
- Organize quizzes so results can be analyzed per quiz and per subject.

### 2. Answer Review

- Review submitted answers after completing a quiz.
- Identify mistakes and learn from them.

### 3. Performance Tracking and Analytics

- Participation tracking.
- Accuracy over time.
- Score distribution.
- Per-subject and per-quiz breakdowns.
- Filters for period, subject, and quiz.
- Custom chart components built into the app.

### 4. Ghost Match

- Offline challenges with friends.
- Compete without requiring an online match server.

### 5. Class Codes and Leaderboards

- Each student has a class code (default `GENERAL`).
- Leaderboards count each student's best attempt per quiz.
- Ranking periods: Today, 7 days, 30 days, and all time.
- Ties are broken by accuracy, number of quizzes, and time.

### 6. Daily Streaks and Badges

- A day is active when at least one valid quiz is completed on the local date.
- Streak badges are awarded at 3, 7, 14, 30, 100, and 365 days.

### 7. Clock Tamper Resistance

- A `TrustedClock` utility ignores large device-clock jumps so streaks and rankings are not trivially manipulated by changing the date.

* * *

<a id="system-architecture"></a>

## 🏗️ System Architecture

Quizora separates the user interface, view models, repositories, and local database so each part has a clear responsibility.

```mermaid
flowchart TD
    A[Student] --> B[Activities and Fragments - XML Layouts]
    B --> C[ViewModels]
    C --> D[Repositories]
    D --> E[Room DAOs]
    E --> F[(Room Database)]
    D --> G[Analytics and Utilities]
    G --> H[Leaderboard, Streaks, Charts]
    H --> B
```

### Architecture Components

| Component | Responsibility |
|-----------|----------------|
| Activities and Fragments | Display screens, handle navigation, and collect user input. |
| XML layouts and drawables | Define the visual interface. |
| ViewModels | Prepare data for the UI and handle screen logic. |
| Repositories | Provide a clean data access layer over the DAOs. |
| Room database and DAOs | Persist users, quizzes, and attempts locally. |
| Analytics package | Computes participation, accuracy trends, and score distributions. |
| Utilities (`TrustedClock` and others) | Support streaks, validation, and time handling. |
| Custom chart views | Render analytics visually. |

**Design principle:** Leaderboards, streaks, and analytics are computed from existing stored attempts rather than duplicated in extra tables, which keeps the stored data simple and consistent.

* * *

<a id="end-to-end-workflow"></a>

## 🔄 End-to-End Workflow

### Step 1: Sign In

The student signs in to a local account. Each account has a class code that groups students for leaderboards.

### Step 2: Create or Choose a Quiz

The student creates a quiz or selects an existing one to attempt.

### Step 3: Attempt the Quiz

The student answers the questions and submits the attempt.

### Step 4: Review Answers

After submission, the student can review their answers and see what was correct.

### Step 5: Track Performance

Valid attempts feed the analytics screens, showing accuracy over time, score distribution, and subject and quiz breakdowns.

### Step 6: Climb the Leaderboard and Build Streaks

Best attempts per quiz contribute to the class leaderboard, and daily practice builds streaks and badges.

### Step 7: Challenge Friends with Ghost Match

Students can take on friends through offline Ghost Match challenges.

**Workflow summary:** Sign in → Create/Choose → Attempt → Review → Analyze → Rank → Challenge.

* * *

<a id="scoring-rankings-streaks"></a>

## 🧠 How Scoring, Rankings, and Streaks Work

### Valid Attempts

An attempt counts only if its total is above zero and at least half of the questions were answered. Duplicate, future-dated, and zero-question attempts are ignored.

### Leaderboard

Each student's best attempt per quiz is counted. Ties are broken by accuracy, quiz count, and time. Available periods are Today, 7 days, 30 days, and all time.

### Streaks

A student has an active day when at least one valid quiz is completed on the local date. Badges are awarded at 3, 7, 14, 30, 100, and 365 days.

### Anti-Tamper Handling

`TrustedClock` ignores large clock jumps. Fully tamper-proof history would require server-provided time.

### Analytics

Analytics include participation, accuracy over time, score distribution, and per-subject and per-quiz breakdowns, filterable by period, subject, and quiz.

### Scope of Class Rankings

A "class" is a class code stored per student (`users.classCode`, default `GENERAL`). Rankings cover only students whose accounts exist on the same device or database.

* * *

<a id="technology-stack"></a>

## 🛠️ Technology Stack

| Technology | Purpose |
|------------|---------|
| Java | Core application logic |
| XML | Layouts, drawables, and UI resources |
| Android SDK | Native Android platform APIs |
| Room | Local database persistence and migrations |
| ViewModel | UI-related state and screen logic |
| Gradle (Kotlin DSL) | Build system and dependency management |
| JUnit | Unit testing |
| Android Studio (JDK 17) | Recommended development environment |

<a id="database-design"></a>

## 🗄️ Database Design

Quizora uses **Room** for local persistence.

- The database is currently at **version 2**.
- `MIGRATION_1_2` adds the `users.classCode` column and sets existing users to `GENERAL`.
- No additional tables were introduced for leaderboards, streaks, or analytics; they are computed from existing tables.

### Why Room?

- Compile-time verified SQL queries.
- Integrates cleanly with Android architecture components.
- Supports versioned migrations so existing user data is preserved.
- No external database server is required.

<a id="project-structure"></a>

## 📁 Project Structure

```
Quizora-Interactive-Android-Quiz-Application/
│
├── app/                     # Android application module
│   └── src/
│       ├── main/            # Java sources, XML layouts, drawables, and resources
│       └── test/            # Unit tests
│
├── gradle/wrapper/          # Gradle wrapper files
├── build.gradle.kts         # Project-level Gradle configuration
├── settings.gradle.kts      # Gradle module settings
├── gradle.properties        # Gradle properties
├── CLASS_FEATURES.md        # Class, leaderboard, streak, and analytics notes
├── README.md                # Project documentation
└── .gitignore               # Excluded files and local artifacts
```

Within the application sources, code is organized into packages for analytics, repositories, utilities, view models, fragments, adapters, and custom chart views.

**Naming note:** Some Activity classes use a trailing `2` in their names; keep this convention when adding new screens.

For details on class codes, leaderboards, streaks, and analytics rules, see [CLASS_FEATURES.md](CLASS_FEATURES.md).

<a id="installation-and-setup"></a>

## ⚙️ Installation and Setup

### Prerequisites

- Android Studio (a recent stable version).
- JDK 17.
- Android SDK installed through Android Studio.
- An Android emulator or a physical Android device with USB debugging enabled.
- Git.

### 1. Clone the Repository

```bash
git clone https://github.com/vaidiknakrani/Quizora-Interactive-Android-Quiz-Application.git
cd Quizora-Interactive-Android-Quiz-Application
```

### 2. Open the Project in Android Studio

1. Launch Android Studio.
2. Select **Open** and choose the cloned project folder.
3. Make sure the Gradle JDK is set to **JDK 17**.
4. Wait for the Gradle sync to finish.

### 3. Run the Application

1. Select an emulator or connected device.
2. Click **Run ▶** or press `Shift + F10`.

### 4. Build from the Command Line (Optional)

**Windows:**

```bash
gradlew.bat assembleDebug
```

**Linux / macOS:**

```bash
./gradlew assembleDebug
```

### Optional: Gemini API Key

Quizora supports an optional Google Gemini API key. The core quiz features do not depend on it.

<a id="testing"></a>

## 🧪 Testing

Run the unit tests with:

```bash
./gradlew testDebugUnitTest
```

To run the tests and build a debug APK together:

```bash
./gradlew testDebugUnitTest assembleDebug
```

<a id="download-and-try-the-app"></a>

## 📲 Download and Try the App

You can download and try Quizora on itch.io:

**👉 [vaidiknakrani.itch.io/quizora](https://vaidiknakrani.itch.io/quizora)**

<a id="responsible-use"></a>

## 🛡️ Responsible Use

- **Learning purpose:** Quizora is a practice and self-assessment tool, not a formal examination or proctoring system.
- **Local rankings:** Leaderboards cover only accounts on the same device or database, so they should not be treated as authoritative rankings.
- **Anti-tamper limits:** `TrustedClock` reduces simple clock manipulation, but tamper-proof history requires server time.
- **Data protection:** Queries read only the signed-in student's class, and the only write is changing one's own class code. No UI or API edits scores or attempts.
- **Privacy:** Student data is stored locally on the device.

<a id="future-enhancements"></a>

## 🚀 Future Enhancements

- A backend with authenticated accounts for true multi-device classes.
- A server-side attempt endpoint and read-only aggregate endpoints.
- A Room outbox for syncing local attempts to a server.
- Server-provided time for tamper-proof streak and leaderboard history.

<a id="resume-ready-project-summary"></a>

## 💼 Resume-Ready Project Summary

**Quizora – Interactive Android Quiz Application**

Developed a native Android quiz application in Java and XML featuring quiz creation, answer review, performance analytics, streak badges, class leaderboards, and an offline Ghost Match challenge mode. Implemented local persistence with Room, including schema migration, and added unit tests for the scoring and analytics logic.

<a id="author"></a>

## 👨‍💻 Author

**Vaidik Nakrani**

- GitHub: [vaidiknakrani](https://github.com/vaidiknakrani)
- App: [Quizora on itch.io](https://vaidiknakrani.itch.io/quizora)
- Project: Quizora – Interactive Android Quiz Application

* * *

*Quizora — Learn, compete, and track your progress.*
