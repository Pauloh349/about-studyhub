<<<<<<< HEAD
# Sh-readme
A description of the studyhub app
=======
[![Google-play](/assets/images/google_play_store.webp)](https://play.google.com/store/apps/details?id=com.eapp.elis)

# Studyhub ke by _Plumace Tech_

**Studyhub KE** is a comprehensive mobile study companion designed specifically for university students who want a more organized and focused way to manage coursework, learning materials, schedules, and daily academic tasks. The application brings together the core study workflows students rely on most: browsing course units, accessing lecture resources, reading PDFs, keeping track of assignments, and organizing a personal timetable—all in one place.

---

## Project Overview

Studyhub is built to make student life more manageable by turning scattered academic resources and planning habits into a unified mobile experience. Instead of jumping between multiple tools, folders, and platforms, students can keep their course information, notes, assignments, and important study materials consolidated within a single application.

The project addresses a common student problem: academic work is frequently fragmented across PDFs, note-taking apps, calendar reminders, personal task lists, and external links. Studyhub brings these activities together in a structured, student-focused interface so that learners can spend less time searching and more time actually studying.

It is designed for university students and lifelong learners who need an easy way to:

- Access course-related materials and resources
- Stay on top of study schedules and deadlines
- Organize daily tasks and responsibilities
- Keep downloaded learning materials in one place
- Manage a personal academic workflow from a mobile device
- Study effectively even when an internet connection is unavailable

The main value of the application is its ability to centralize study operations into a clean, practical experience that supports learning, planning, and revision throughout the academic term. By offering a seamless integration of content access, organization tools, and offline capabilities, Studyhub empowers students to take control of their academic journey.

---

## Key Features

### Academic Resource Access

- Browse study units and course materials organized by semester
- View lecture-note resources associated with each unit
- Open related resources directly from the app without switching applications
- Access curated quick links for frequently used academic tools and resources
- Search through available resources to quickly find what you need
- View resource metadata including file types, upload dates, and relevance indicators

### PDF and Document Viewing

- Open PDF files in a dedicated in-app viewer with smooth scrolling and zoom
- Download study materials for later offline access
- Keep track of downloaded files with local storage management
- View saved documents without losing access to recent materials
- Review document content with OCR-based text extraction support
- Navigate through multi-page documents with easy page controls
- View document outlines and search within PDF content

### Study Planning and Organization

- Maintain a personal timetable with scheduled academic activities
- Add, edit, and delete time-based events with customizable details
- Manage a to-do list for tasks, revision, and assignment deadlines
- Save notes locally for quick personal study capture
- Set reminders for upcoming deadlines and class sessions
- Color-code events by subject or priority level
- View daily, weekly, or monthly schedules

### Personalization and Student Experience

- Choose app appearance preferences (light/dark mode)
- Restore favorites and saved academic context across sessions
- Use account-based access for personalized experience
- Access a no-network experience for essential offline study tools
- Customize your dashboard layout and quick-access shortcuts
- Manage profile information and academic preferences

### Download and Offline Convenience

- Download and manage study files locally on your device
- Search through saved downloads with filtering options
- Keep important academic content accessible even without a live connection
- Continue using core planning features when connectivity is limited
- View download progress and manage storage usage
- Organize downloads into folders or categories

---

## Technology Stack

Studyhub is built as a robust mobile application using a modern React Native stack and supporting services commonly used for student-focused product experiences:

### Frontend

- **React Native** -> Cross-platform mobile application development
- **React Navigation** -> Screen-based navigation and app flow management
- **React Native PDF Viewer** -> In-app PDF rendering and document handling

### Backend & Services

- **Firebase Authentication** -> Secure account access and user management
- **Firestore** -> User profile data and supporting app data storage
- **Google Drive Integration** -> Providing large documents for free
- **Google Cloud run** -> Providing a server for running NodeJS

### Payments

- The Studyhub payment system is powered by **Safaricom's Daraja**

### Local Storage & Persistence

- **AsyncStorage** – Local data persistence for notes, tasks, and preferences
- **Local Device Storage** – Downloads and cached academic content management

### Additional Libraries & Integrations

- **OCR Integration** – Text extraction from documents for searchability
- **NetInfo** – Connectivity-aware behavior for offline/online transitions
- **Clipboard & Sharing Utilities** – Document workflows and resource sharing
- **Mobile Utility Libraries** – Enhanced mobile experience features

---

## How It Works

From a user perspective, Studyhub is a simple yet powerful academic dashboard that helps students stay on top of their learning activity:

### Getting Started

After signing in, users are taken into a home experience that surfaces course-related information, recent materials, quick access resources, and study tools. The intuitive interface ensures that even first-time users can quickly navigate and find what they need.

### Core Workflows

Users can:

- Browse their academic units and open lecture notes or downloads
- Review materials in the built-in PDF viewer with full functionality
- Maintain a timetable for classes, exams, and study sessions
- Keep tasks and reminders organized in a to-do list
- Capture personal notes and study ideas locally
- Access quick links to frequently used academic resources
- Search across all content types for specific information

### Offline Experience

The app supports downloaded documents and provides a more persistent study experience when users are offline or when they want to keep important files accessible without relying on a live connection. This ensures that studying never stops, even in areas with poor connectivity.

---

## Architecture

The project follows a straightforward mobile application architecture centered around a client-side experience and supporting cloud services:

### System Architecture

### Component Breakdown

- **Frontend:** A mobile application built with React Native and structured around app screens, navigation, and student-focused workflows
- **Authentication:** Firebase-based sign-in and account management with secure session handling
- **Data and Profile Storage:** Firestore-backed user profile and supporting app data
- **Local Persistence:** Device storage for tasks, schedules, downloaded file metadata, and user preferences
- **Document Handling:** PDF viewing, downloading, and storage management for study materials
- **External Content Sources:** Google Drive (To store large documents and therefore reducing server costs reducing cost per student) and hosted academic links used as part of the learning resource experience

This architecture keeps the application responsive and familiar for mobile users while still providing persistent academic data and cloud-backed account functionality.

---

## User Experience

The application is designed around the everyday habits of students and learners, focusing on utility, speed, and continuity across different study tasks rather than a heavy enterprise-oriented interface.

### Core User Actions

Users can:

- **Land on a home dashboard** with quick access to the parts of the app they use most
- **Browse course units** and find relevant materials quickly
- **Open lecture notes** and study resources in a clean reading experience
- **Download and organize** files needed for classwork and revision
- **Manage a weekly schedule** with academic events and commitments
- **Maintain a personal to-do list** for assignments, reading, and revision work
- **Use the app in a lightweight offline-oriented mode** when internet access is unavailable
- **Search across content** to quickly find specific materials or resources
- **Customize the experience** to match personal preferences

### Design Philosophy

- **Simplicity:** Clean, uncluttered interfaces that reduce cognitive load
- **Accessibility:** Easy-to-use controls and clear visual hierarchy
- **Consistency:** Predictable navigation patterns across all sections
- **Efficiency:** Quick access to frequently used features and resources
- **Reliability:** Stable performance even under varying network conditions

---

## Screenshots

Below is a visual walkthrough of the Studyhub application, showcasing the key screens and user flows:

### Onboarding & Authentication

| Screenshot                                     | Description                                                                                                                                                                                                                                   |
| ---------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Landing](/assets/images/landing-page.jpeg)   | **Landing Page** – The welcome screen that introduces new users to Studyhub. The design is clean and inviting, setting a positive first impression for new users.                                                                             |
| ![Sign-in](/assets/images/log-in.jpeg)         | **Sign-In Screen** – The secure login interface where returning users can enter their credentials. Includes email and password fields, a "Forgot Password" link, and social authentication options. The form is streamlined for quick access. |
| ![Sign-up](/assets/images/create-account.jpeg) | **Create Account Screen** – The registration interface for new users. Collects essential information including name, email, and password. Features validation to ensure data quality and a clear path to start using the app.                 |

### Dashboard & Navigation

| Screenshot                                          | Description                                                                                                                                                                                                                                |
| --------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| ![Home](/assets/images/home.jpeg)                   | **Home Dashboard** – The central hub of the application after login. Displays a personalized greeting, recent materials, and quick-access shortcuts. The dashboard is designed to give users an at-a-glance view of their academic status. |
| ![Search-screen](/assets/images/search-screen.jpeg) | **Search Interface** – The search functionality allowing users to quickly find past papers. Features filters.                                                                                                                              |
| ![user-Profile](/assets/images/profile.jpeg)        | **User Profile Screen** – Displays user information, academic details, and personal settings. Includes options to manage account preferences and customize app appearance.                                                                 |

### Academic Resources

| Screenshot                                                   | Description                                                                                                                                                                                                                        |
| ------------------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Lecture-notes](/assets/images/lecture-notes.jpeg)          | **Lecture Notes Section** – Displays organized academic units with associated lecture resources. Users can browse by semester, view resource lists, and access course materials with a single tap.                                 |
| ![Fetched-resources-list](/assets/images/fetched-items.jpeg) | **Fetched Resources List** – Shows detailed resource listings retrieved from connected data sources. Includes file names, types, dates, and direct access links. Designed for efficient browsing and selection of study materials. |
| ![Quicklinks](/assets/images/quicklinks.jpeg)                | **Quick Links Section** – Provides curated shortcuts to frequently used academic tools and external resources. Includes links to university portals, library services, research databases, and collaborative platforms.            |

### Document Management

| Screenshot                                       | Description                                                                                                                                                                                          |
| ------------------------------------------------ | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Downloads-page](/assets/images/downloads.jpeg) | **Downloads Management Page** – Displays all saved study materials with organization options.                                                                                                        |
| _PDF Viewer_                                     | Dedicated in-app PDF viewer with smooth rendering, page navigation, zoom controls, and an OCR to enable students extract texts from PDFs and share it with their preffered AI models to get answers. |

### Planning & Organization

| Screenshot                                                 | Description                                                                                                                                                                                                                                                               |
| ---------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| ![Add-classes](/assets/images/add-classes.jpeg)            | **Add Classes Interface** – Enables users to add new academic events or classes to their timetable. Includes fields for subject name, instructor, location, day/time, and color coding. Users can set recurrence patterns and add notes for each event.                   |
| ![Added-classes-list](/assets/images/list-of-classes.jpeg) | **Classes List View** – Shows all scheduled classes and events in an organized list format. Displays key information including time slots, subjects, and instructors. Users can edit, delete, or view details of individual events.                                       |
| ![To-do-list](/assets/images/todo-tasks.jpeg)              | **To-Do List Screen** – Interactive task management tool for assignments, revision, and study tasks. Features priority levels, due dates, completion status, and the ability to add, edit, or delete tasks. Helps students stay on top of deadlines and responsibilities. |

---

## Project Highlights

Studyhub distinguishes itself through several key strengths:

### Student-Centric Design

- **Built specifically for Egerton university Computer Science study workflows**, not generic productivity use cases
- Combines course access, task management, timetable tracking, and document reading in one mobile app
- Designed to feel lightweight and student-focused, with clear and purpose-driven navigation

### Comprehensive Feature Set

- **Supports PDF-based academic study** and a downloadable resource workflow
- **Offers a practical local persistence layer** for notes, tasks, schedules, and saved files
- **Includes connectivity-aware behavior** so learners can still access core functionality when offline
- **Surfaces course-specific lecture resources** and quick academic links in a structured experience

### Advanced Capabilities

- **Includes document extraction** and external AI application support for advanced reading and analysis workflows
- **Robust search functionality** across all content types
- **Personalization options** to match individual study preferences

### Technical Excellence

- **Modern technology stack** ensuring performance, reliability, and future extensibility
- **Secure authentication and data management**
- **Cross-platform compatibility** reaching a wide range of mobile devices

---

## Project Status

The repository contains an active mobile application codebase for a student study and productivity product. Core user-facing flows are fully functional, including:

- **Course browsing and resource access**
- **PDF viewing and management**
- **Downloads and offline storage**
- **Timetable management**
- **To-do planning**
- **Local note-taking**
- **Search and discovery**
- **User profile management**
- **App personalization**

The project is structured as a working application rather than a sample template or starter project, demonstrating a complete student-focused product experience across multiple screens and functionality areas.

### Future Development

Studyhub is positioned as a practical academic companion for learners who want a more organized and efficient way to manage schoolwork from a mobile device. It emphasizes everyday student needs: access to material, planning, revision, and personal organization without requiring users to fragment their workflow across multiple tools.

Potential future enhancements include:

- **Collaborative study features** – Shared notes and study groups
- **Advanced analytics** – Study time tracking and productivity insights
- **Integration with learning management systems** – Direct course synchronization
- **Enhanced document annotation** – Highlighting and note-taking within PDFs
- **Push notifications** – Reminders for deadlines and class sessions
- **AI powered system** – Let AI models do the heavy lifting and learners will focus on consuming content
- **Earning** - Contributors will get a share of the profits generated by this platform

---

## NOTE

The source code is currently not accessible publicy

## License

This project is licensed under the MIT License – see the LICENSE file for details.

---

## Acknowledgments

- All contributors, testers, and early adopters who helped shape Studyhub
- The open-source community for the excellent libraries and tools used in this project
- Paul Muiruri (https://pauloh.vercel.app) - _Lead developer_

---

[![Google-play](/assets/images/google_play_store.webp)](https://play.google.com/store/apps/details?id=com.eapp.elis)

**Studyhub** – Your academic companion, always by your side.
>>>>>>> df63ccd (Studyhub description)
