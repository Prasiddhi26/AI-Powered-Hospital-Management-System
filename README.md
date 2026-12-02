# MediFlow – AI-Powered Hospital Management System

## Overview

MediFlow is a full-stack AI-powered hospital management application designed to streamline interactions between patients, doctors and administrators.

The application provides centralized hospital management features, appointment handling, medical report management and AI-assisted symptom analysis.

It combines a React frontend with a Node.js and Express backend, MongoDB database integration and Google's Gemini AI for intelligent symptom analysis.

## Live Demo

**Live Application:** [Open MediFlow]((https://ai-powered-hospital-management-system-tlql.onrender.com/))

Explore the deployed application to experience its hospital management features, user authentication, and AI-assisted functionality.

## Key Features

- **User Authentication:** JWT-based authentication and password hashing using bcryptjs.
- **Role-Based Access:** Access control for different user roles.
- **Patient Management:** Manage patient information and related activities.
- **Doctor Management:** Doctor-related information and management.
- **Appointment Management:** Handle appointment-related operations.
- **AI Symptom Analysis:** Uses Google Gemini to analyze user-provided symptoms and generate preliminary health information.
- **Specialty Recommendation:** AI-assisted suggestions for relevant medical specializations.
- **Medical Reports:** Upload and manage medical reports using Cloudinary.
- **Notifications:** Notification management for application users.
- **Admin Module:** Administrative operations and system management.

## Technology Stack

| Component | Technology |
|---|---|
| Frontend | React.js |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT |
| Password Security | bcryptjs |
| AI Integration | Google Gemini API |
| File Storage | Cloudinary |
| API Communication | Axios, REST APIs |
| Styling | Tailwind CSS |
| Routing | React Router |

## System Architecture

The application follows a client-server architecture.

1. **Frontend Layer:** React.js provides the user interface and communicates with backend services.
2. **Backend Layer:** Node.js and Express.js handle business logic and API requests.
3. **Database Layer:** MongoDB stores application data using Mongoose.
4. **Authentication Layer:** JWT handles user authentication, while password hashing helps protect stored credentials.
5. **AI Integration Layer:** Google Gemini API powers symptom analysis and specialty recommendations.
6. **File Management Layer:** Cloudinary handles medical report and file storage.


## Project Structure

```text
AI-Powered-Hospital-Management-System/
│
├── frontend/
│   ├── public/
│   ├── src/
│   └── package.json
│
├── backend/
│   ├── config/
│   ├── controllers/
│   ├── middleware/
│   ├── models/
│   ├── routes/
│   ├── seed/
│   ├── services/
│   ├── utils/
│   ├── server.js
│   └── package.json
│
└── README.md
```

## Installation and Setup

### Prerequisites

- Node.js and npm
- MongoDB database
- Google Gemini API key
- Cloudinary account

### 1. Clone the Repository

```bash
git clone https://github.com/Prasiddhi26/AI-Powered-Hospital-Management-System.git

cd AI-Powered-Hospital-Management-System
```

### 2. Install Backend Dependencies

```bash
cd backend
npm install
```

### 3. Configure Environment Variables

Create a `.env` file inside the backend folder.

```env
PORT=5000
NODE_ENV=production
MONGO_URI=your_mongodb_connection_string
JWT_SECRET=your_jwt_secret
JWT_EXPIRE=7d
GEMINI_API_KEY=your_gemini_api_key
CLOUDINARY_CLOUD_NAME=your_cloudinary_name
CLOUDINARY_API_KEY=your_cloudinary_api_key
CLOUDINARY_API_SECRET=your_cloudinary_api_secret
```

Use the exact variable names required by the application configuration. Never upload actual credentials to GitHub.

### 4. Start the Backend

```bash
npm run dev
```

### 5. Install Frontend Dependencies

Open another terminal:

```bash
cd frontend
npm install
```

### 6. Start the Frontend

```bash
npm start
```

The application will run locally using the configured frontend and backend URLs.

## Learning Outcomes

Through this project, I gained practical experience in:

- Developing a full-stack web application.
- Designing and integrating REST APIs.
- Connecting frontend and backend services.
- Implementing JWT-based authentication.
- Working with database operations using MongoDB.
- Integrating third-party AI services using the Gemini API.
- Handling file uploads and cloud storage.
- Organizing backend functionality using controllers, routes and middleware.

## Disclaimer

The AI symptom analysis feature provides preliminary informational assistance only. It is not a substitute for professional medical diagnosis or consultation.
