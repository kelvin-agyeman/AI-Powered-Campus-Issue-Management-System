# AI-Powered Campus Issue Management System (CampusDesk)

[![Node.js](https://img.shields.io/badge/Node.js-22.x-green.svg)](https://nodejs.org) [![Express](https://img.shields.io/badge/Express-5.x-blue.svg)](https://expressjs.com) [![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue.svg)](https://www.typescriptlang.org) [![React](https://img.shields.io/badge/React-19.x-61DAFB.svg)](https://react.dev) [![MongoDB](https://img.shields.io/badge/MongoDB-Database-green.svg)](https://www.mongodb.com) [![License](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

> CampusDesk is an AI-powered campus issue management platform that helps students report campus-related problems and enables administrators and staff to review, assign, track, and resolve them through a centralized system.

## Overview

CampusDesk is a full-stack web application designed to improve the way campus maintenance and facility-related issues are reported and managed. Students can submit issues with descriptions, locations, and supporting images, while administrators review reports, make assignment decisions, and monitor progress. Staff can access assigned issues, provide progress updates, and record resolutions.

The system integrates large language models (LLMs) through LangChain.js and Groq to assist with the initial analysis of submitted issues. It generates recommendations for issue categories, priority levels, and responsible departments, as well as summaries, reasoning, duplicate analysis, and resolution support. AI recommendations remain subject to administrative review, keeping final decisions under human control.

CampusDesk also includes role-based access, email and in-app notifications, image storage, and an analytics dashboard to support the overall issue-management process.

## Live Demo

- **Application:** [CampusDesk](https://campus-desk-ten.vercel.app)
- **API:** [Backend API](https://campusdesk-nz62.onrender.com)
- **API Documentation:** [Swagger Documentation](https://campusdesk-nz62.onrender.com/api-docs)

## Screenshots

### Login Page

![Login Page](./screenshots/Login-page.png)

### Student Dashboard

![Student Dashboard](./screenshots/Student-Dashboard.png)

### Issue Reporting

![Report Issue](./screenshots/Report-Issue-Page.png)

### Admin Dashboard

![Admin Dashboard](./screenshots/Admin-dashboard-page.png)

### Staff Dashboard

![Staff Dashboard](./screenshots/Staff-Dashboard-page.png)

## Table of Contents

- [Features](#features)
- [Technology Stack](#technology-stack)
- [System Architecture](#system-architecture)
- [Project Structure](#project-structure)
- [Prerequisites](#prerequisites)
- [Installation](#installation)
- [Environment Variables](#environment-variables)
- [Running the Project](#running-the-project)
- [API Documentation](#api-documentation)
- [Authentication and Security](#authentication-and-security)
- [Application Workflow](#application-workflow)
- [Database Design](#database-design)
- [Testing](#testing)
- [Deployment](#deployment)
- [Available Scripts](#available-scripts)
- [Future Improvements](#future-improvements)
- [Contributions](#contributions)
- [Author](#author)
- [License](#license)

---

# Features

CampusDesk provides functionality for four main user roles: students, staff, administrators, and super administrators.

## Authentication and Authorization

- Student registration and account verification.
- Login using an Institution ID and password.
- JWT-based authentication using HTTP-only cookies.
- Email verification and password recovery.
- Role-based access control for students, staff, administrators, and super administrators.
- Account activation and deactivation.

## Student Features

- Submit campus issues with descriptions, locations, and multiple images.
- View submitted issues and their details.
- Track issue status and progress updates.
- Update or delete issues that are still pending administrative review.
- View AI-generated issue recommendations.
- Receive in-app notifications.
- Manage profile information and request an Institution ID change.

## Administrator Features

- View pending and reported issues.
- Review AI-generated recommendations.
- Approve or modify recommendations, or reject issues with a reason.
- Assign approved issues to staff members.
- Monitor issue progress and resolution.
- Broadcast announcements to users.
- View issue statistics and analytics.

## Staff Features

- View assigned issues.
- Update issue progress with notes.
- Upload resolution images as supporting evidence.
- Mark assigned issues as resolved.
- Receive notifications about relevant assignments and updates.

## Super Administrator Features

- Register administrators and staff members.
- View and manage user accounts.
- Review and approve student Institution ID change requests.
- Broadcast system-wide announcements.
- Access administrative analytics.

## AI Features

- **Issue classification:** Recommends an appropriate category for each submitted issue.
- **Department recommendation:** Suggests the department responsible for handling the issue.
- **Priority prediction:** Recommends an issue priority level.
- **Confidence scoring:** Provides a confidence score for the AI recommendation.
- **Issue summarization:** Generates a concise title and summary from the submitted description.
- **Reasoning:** Provides an explanation for the generated recommendations.
- **Duplicate analysis:** Identifies potentially duplicate issue reports and provides a similarity assessment.
- **Resolution support:** Suggests possible actions, required resources, estimated resolution time, and relevant safety notes.

AI-generated recommendations are presented to administrators for review. They do not automatically replace administrative decisions.

---

# Technology Stack

The project uses the following technologies and services.

## Frontend

| Technology                 | Purpose                                   |
| -------------------------- | ----------------------------------------- |
| React                      | User interface development                |
| TypeScript                 | Type-safe frontend development            |
| Tailwind CSS               | Interface styling                         |
| TanStack Query             | Server-state management and data fetching |
| TanStack Router            | Client-side routing                       |
| Axios                      | HTTP communication with the backend       |
| Recharts                   | Data visualization for analytics          |
| Sonner                     | Application toast notifications           |
| Lucide React / React Icons | Interface icons                           |

## Backend

| Technology            | Purpose                                          |
| --------------------- | ------------------------------------------------ |
| Node.js               | JavaScript runtime environment                   |
| Express.js            | Backend framework and REST API development       |
| TypeScript            | Type-safe backend development                    |
| MongoDB               | NoSQL database for application data              |
| Mongoose              | MongoDB object modelling and database operations |
| Zod                   | Request data validation                          |
| JSON Web Tokens (JWT) | User authentication                              |
| bcryptjs              | Password hashing                                 |
| Brevo                 | Email delivery                                   |

## Artificial Intelligence

| Technology         | Purpose                                                                                                                  |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------ |
| LangChain.js       | Building and managing LLM-powered application workflows                                                                  |
| Groq               | LLM inference API provider                                                                                               |
| Groq-supported LLM | Issue analysis, classification, recommendations, and resolution support; [insert the model(s) configured in the project] |

## Infrastructure and Third-Party Services

| Technology    | Purpose                                            |
| ------------- | -------------------------------------------------- |
| Cloudinary    | Cloud storage for issue and resolution images      |
| Brevo         | Email delivery                                     |
| Vercel        | Frontend deployment                                |
| Render        | Backend deployment                                 |
| MongoDB Atlas | Hosted cloud database for storing application data |

## Development and Documentation

| Technology        | Purpose                                       |
| ----------------- | --------------------------------------------- |
| Git               | Version control                               |
| GitHub            | Source code hosting and repository management |
| Swagger / OpenAPI | REST API documentation                        |
| Postman           | Manual API testing                            |

---

# System Architecture

CampusDesk follows a **layered backend architecture** with a separate React frontend. The design separates user-interface responsibilities, API handling, business logic, AI functionality, and data management.

Its major components include:

- **Presentation Layer:** The React frontend provides interfaces for students, staff, administrators, and super administrators.
- **API Layer:** The Express REST API exposes endpoints and handles incoming HTTP requests and responses.
- **Controller Layer:** Controllers process requests, coordinate application operations, and return responses.
- **Business Logic Layer:** Service modules handle core operations such as authentication, issue management, user management, notifications, and analytics.
- **AI Layer:** LangChain.js and Groq handle AI-assisted issue analysis, recommendations, duplicate analysis, and resolution support.
- **Data Access and Database Layers:** Mongoose manages communication with MongoDB, where users, issues, notifications, and profile-change requests are stored.

The frontend communicates with the backend through RESTful APIs. The backend validates requests, applies business rules, interacts with the database or external services, and returns the appropriate response. Keeping AI functionality separate from the core issue-management logic supports maintainability and makes it easier to update the AI integration independently.

---

# Project Structure

```text
AI-Powered-Campus-Issue-Management-System/
│
├── client/                         # React frontend
│   ├── public/
│   ├── src/
│   │   ├── assets/
│   │   │   ├── fonts/
│   │   │   ├── icons/
│   │   │   └── images/
│   │   ├── components/
│   │   │   └── ui/
│   │   ├── hooks/
│   │   ├── layouts/
│   │   ├── lib/
│   │   ├── loaders/
│   │   ├── pages/
│   │   │   ├── admin/
│   │   │   ├── auth/
│   │   │   ├── staff/
│   │   │   ├── student/
│   │   │   └── super-admin/
│   │   ├── services/
│   │   ├── styles/
│   │   ├── types/
│   │   ├── utils/
│   │   ├── App.tsx
│   │   ├── index.css
│   │   └── main.tsx
│   ├── eslint.config.js
│   ├── index.html
│   ├── package.json
│   ├── tsconfig.app.json
│   ├── tsconfig.json
│   ├── tsconfig.node.json
│   ├── vercel.json
│   └── vite.config.ts
│
├── server/                         # Express backend
│   ├── src/
│   │   ├── config/
│   │   ├── controllers/
│   │   ├── docs/
│   │   │   └── swagger.yaml
│   │   ├── middleware/
│   │   ├── models/
│   │   ├── routes/
│   │   ├── services/
│   │   │   ├── admin/
│   │   │   ├── ai/
│   │   │   ├── analytics/
│   │   │   ├── auth/
│   │   │   ├── duplicate/
│   │   │   ├── email/
│   │   │   ├── fileUpload/
│   │   │   ├── issue/
│   │   │   ├── notification/
│   │   │   ├── staff/
│   │   │   ├── superAdmin/
│   │   │   └── user/
│   │   ├── types/
│   │   ├── validators/
│   │   ├── utils/
│   │   └── server.ts
│   │
│   ├── package.json
│   └── tsconfig.json
│
├── screenshots/
├── .gitignore
├── README.md
└── LICENSE
```

---

# Prerequisites

Ensure the following are available before setting up the project:

- Node.js v22 or later.
- npm.
- Git.
- A MongoDB database and connection string.
- A Groq API key.
- Cloudinary account credentials.
- Brevo account credentials configured for application email delivery.

---

# Installation

## 1. Clone the Repository

```bash
git clone https://github.com/kelvin-agyeman/AI-Powered-Campus-Issue-Management-System.git
```

## 2. Navigate to the Project Directory

```bash
cd AI-Powered-Campus-Issue-Management-System
```

## 3. Install Backend Dependencies

```bash
cd server
npm install
```

## 4. Install Frontend Dependencies

Open another terminal from the project root, or return to the root directory, then run:

```bash
cd client
npm install
```

## 5. Configure Environment Variables

Create the required `.env` files and provide the credentials and configuration values described in [Environment Variables](#environment-variables).

## 6. Run the Application

Start the backend and frontend using the commands in [Running the Project](#running-the-project).

---

# Environment Variables

Create a `.env` file inside the `server/` directory. The following variables are based on the existing backend configuration; provide the actual values locally.

```env
# Application
NODE_ENV=development
PORT=3000

# Database
MONGO_URL=

# Authentication
JWT_SECRET=

# Frontend URL
CLIENT_URL=

# Email - Brevo
BREVO_API_KEY=
BREVO_SENDER_EMAIL=

# Cloudinary
CLOUDINARY_CLOUD_NAME=
CLOUDINARY_API_KEY=
CLOUDINARY_API_SECRET=

# Groq AI
GROQ_API_KEY=
```

Create a `.env` file inside the `client/` directory for production builds:

```env
VITE_API_URL=
```

### Environment Variable Reference

| Variable                | Description                                                                     | Required                |
| ----------------------- | ------------------------------------------------------------------------------- | ----------------------- |
| `VITE_API_URL`          | Backend URL for relevant client configuration                                   | Yes                     |
| `NODE_ENV`              | Application environment, such as development or production                      | Yes                     |
| `PORT`                  | Port used by the backend server                                                 | Yes                     |
| `MONGO_URL`             | MongoDB connection string                                                       | Yes                     |
| `JWT_SECRET`            | Secret used to sign and verify JWTs                                             | Yes                     |
| `CLIENT_URL`            | Frontend URL used for relevant server configuration, such as CORS               | Yes                     |
| `BREVO_API_KEY`         | API key used to authenticate requests to Brevo's email service                  | Yes, for email features |
| `BREVO_SENDER_EMAIL`    | Verified sender email address used for sending application emails through Brevo | Yes, for email features |
| `CLOUDINARY_CLOUD_NAME` | Cloudinary cloud name                                                           | Yes, for image uploads  |
| `CLOUDINARY_API_KEY`    | Cloudinary API key                                                              | Yes, for image uploads  |
| `CLOUDINARY_API_SECRET` | Cloudinary API secret                                                           | Yes, for image uploads  |
| `GROQ_API_KEY`          | API key used to access Groq models                                              | Yes, for AI features    |

---

# Running the Project

Run the backend and frontend in separate terminals.

## Backend

From the `server/` directory:

### Development

```bash
npm run dev
```

### Build

```bash
npm run build
```

### Production

```bash
npm start
```

## Frontend

From the `client/` directory, use the scripts defined in its `package.json`. For a Vite-based setup, the development command is commonly:

```bash
npm run dev
```

---

# API Documentation

The backend API is documented using Swagger / OpenAPI. Start the backend and open:

```text
http://localhost:3000/api-docs
```

**Deployed documentation:** [Swagger Documentation](https://campusdesk-nz62.onrender.com/api-docs)

**API base URL:** [Backend API](https://campusdesk-nz62.onrender.com)

### Main API Modules

| Module         | Description                                                                  |
| -------------- | ---------------------------------------------------------------------------- |
| Authentication | Registration, login, logout, email verification, and password recovery       |
| Users          | User profiles and account management                                         |
| Issues         | Issue submission, retrieval, updates, deletion, review, and resolution       |
| Administration | Issue review, staff assignment, announcements, and administrative operations |
| Staff          | Assigned issues and progress updates                                         |
| Analytics      | Issue statistics and dashboard data                                          |
| Notifications  | In-app notifications and notification management                             |

---

# Authentication and Security

CampusDesk uses JWT-based authentication and role-based authorization to protect user accounts and application resources.

Implemented security mechanisms include:

- Password hashing with bcryptjs.
- JWT-based authentication, with tokens stored in HTTP-only cookies.
- Role-based access control for students, staff, administrators, and super administrators.
- Zod validation for incoming data.
- Email verification and password recovery workflows.
- Account activation and deactivation controls.
- Cookie security configuration with appropriate HTTP-only, Secure, and SameSite attributes.
- Rate limiting to restrict excessive requests and help prevent API abuse.
- CORS configuration to control permitted frontend origins and support credential-based requests.

---

# Application Workflow

The main issue-management process follows these steps:

1. A student submits an issue with a description, location, and optional supporting images.
2. The backend validates the submission and stores the issue.
3. The AI component analyses the report and generates recommendations, including category, department, priority, summary, and resolution support.
4. The system performs duplicate analysis to identify potentially similar reports.
5. An administrator reviews the issue and its AI-generated recommendations.
6. The administrator approves, modifies, or rejects the issue.
7. An approved issue is assigned to an appropriate staff member.
8. The assigned staff member updates progress and uploads resolution evidence where applicable.
9. The staff member marks the issue as resolved, and relevant users receive notifications throughout the workflow.
10. Issue information contributes to the administrative analytics dashboard.

---

# Database Design

CampusDesk uses **MongoDB** for data storage and **Mongoose** for object modelling, validation, and database operations.

### Main Collections

- **Users:** Stores user identity, login credentials, roles, department information, account status, and profile details.
- **Issues:** Stores issue descriptions, locations, image references, AI recommendations, duplicate analysis, assignments, progress updates, and resolution details.
- **Notifications:** Stores notification recipients, messages, notification types, read status, and related issue references.
- **Edit Details Requests:** Stores requests to change a user's Institution ID, including the reason and approval status.

### Relationships and Embedded Data

- A user can report multiple issues.
- An issue can be assigned to a staff member and reviewed by an administrator.
- A user can receive multiple notifications, and a notification may reference a related issue.
- An edit-details request is associated with the user who submitted it.
- AI recommendations, duplicate analysis, resolution support, and progress updates are stored as embedded data within an issue document.

---

# Testing

The application was evaluated through functional checks of its main modules and workflows. Testing covered the user interface, database operations, integration between system components, and end-to-end system behaviour.

### Testing Areas

- **UI Testing:** Checked forms, navigation, dashboards, issue reporting, and role-specific functionality.
- **Database Testing:** Checked data creation, retrieval, updates, soft deletion, and stored relationships.
- **Integration Testing:** Checked communication between the frontend, backend, MongoDB, AI services, Cloudinary, and Brevo.
- **System Testing:** Checked complete workflows such as registration, authentication, issue submission, AI analysis, administrative review, staff assignment, and issue resolution.

### API Testing

Postman can be used to send requests to the backend endpoints and inspect their responses. Add any automated testing framework and commands here only if they are configured in the repository.

---

# Deployment

The application components are deployed using the following platforms:

| Component | Platform      | URL                                                 |
| --------- | ------------- | --------------------------------------------------- |
| Frontend  | Vercel        | [CampusDesk](https://campus-desk-ten.vercel.app)    |
| Backend   | Render        | [Backend API](https://campusdesk-nz62.onrender.com) |
| Database  | MongoDB Atlas | Hosted cloud database for storing application data  |

### Deployment Notes

- Configure the production environment variables in the relevant hosting dashboards.
- Set the backend's `CLIENT_URL` to the deployed frontend origin.
- Configure the frontend to use the deployed backend API URL.
- Ensure the backend can connect to the hosted MongoDB database and the required external services.

---

# Available Scripts

The following backend scripts are referenced by the project setup. Confirm that they match the current `server/package.json` before publishing.

| Command         | Description                           |
| --------------- | ------------------------------------- |
| `npm run dev`   | Starts the backend development server |
| `npm run build` | Compiles the backend for production   |
| `npm start`     | Starts the production server          |
| `npm run lint`  | Runs ESLint, if configured            |

See the `client/package.json` and `server/package.json` files for the complete and current list of scripts.

---

# Future Improvements

Potential future enhancements include:

- Real-time issue updates and notifications.
- A dedicated mobile application and push notifications.
- An AI chatbot to support issue reporting and user enquiries.
- Predictive maintenance analytics based on historical issue data.
- Multi-campus support.
- GIS-based visualization of reported issues and their locations.
- Image-based issue analysis using multimodal AI models.

---

# Contributions

Contributions, suggestions, and bug reports are welcome.

To contribute:

1. Fork the repository.
2. Create a branch for your changes.
3. Implement your changes and test them.
4. Commit your changes with a descriptive commit message.
5. Open a pull request describing your contribution.

---

# Author

**Kelvin Oppong Agyeman**
  
Software Engineer | Backend Development

- **GitHub:** [GitHub Profile](https://github.com/kelvin-agyeman)
- **LinkedIn:** [Connect with me](https://www.linkedin.com/in/kelvin-agyeman-83b2142a7)
- **Email:** kelvinagyeman11@gmail.com

---

# License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.
