# Civix – CleanStreet 🌱
### Civic Issue Reporting and Tracking Application

Civix – CleanStreet is a web-based civic issue reporting and tracking platform designed to bridge the communication gap between citizens and municipal authorities. It empowers citizens to report public infrastructure and sanitation issues, monitor complaint progress, and actively contribute to building cleaner, safer, and more sustainable communities.

The platform provides a centralized interface for reporting civic problems, viewing submitted complaints, and tracking their progress, promoting transparency, accountability, and community participation.

## 🎯 Project Objectives

- Simplify the process of reporting civic and sanitation-related issues.
- Improve communication between citizens and local authorities.
- Provide visibility into reported complaints and their progress.
- Encourage public participation in maintaining clean and safe neighborhoods.
- Build a centralized and accessible civic issue management system.

## ✨ Key Features

### 1. User Authentication
- Secure user registration and login.
- JWT-based authentication.
- Password hashing using bcryptjs.
- User profile management.

### 2. Interactive Dashboard
- Clean and responsive dashboard interface.
- Centralized navigation for accessing application features.
- Quick access to issue reporting and complaint viewing.
- Overview of the CleanStreet platform.

### 3. Report an Issue
- Submit civic complaints through the application.
- Report sanitation and public infrastructure-related problems.
- Upload supporting images where applicable.
- Provide relevant information about the reported issue.

### 4. View and Track Complaints
- Access submitted civic complaints.
- View complaint information and progress.
- Improve transparency in the complaint management process.

### 5. Location and Map Integration
- Map-related functionality using Leaflet and React Leaflet.
- Support for displaying geographical information associated with civic issues.

### 6. User Profile
- Access personal account information.
- Manage user profile details.

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, Vite |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| Database | MongoDB, Mongoose |
| Authentication | JWT, bcryptjs |
| Maps | Leaflet, React Leaflet |
| Data Visualization | Recharts |
| File Uploads | Multer |
| Routing | React Router |
| Icons | Lucide React |
| Development Tools | VS Code, Postman, Git, GitHub |

## 🏗️ Project Structure

```text
Civic-Issue-Reporting-Tracking-Application/
│
├── Backend/
│   ├── src/
│   ├── server.js
│   └── package.json
│
├── Frontend/
│   ├── src/
│   ├── public/
│   └── package.json
│
├── Figma Designs/
│
└── README.md
```

## ⚙️ Installation and Setup

Follow these steps to run the application locally.

### Prerequisites

Make sure you have installed:

- Node.js and npm
- MongoDB or MongoDB Atlas
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/Aditya28-Adi/Civic-Issue-Reporting-Tracking-Application.git
```

```bash
cd Civic-Issue-Reporting-Tracking-Application
```

### 2. Set Up the Backend

```bash
cd Backend
npm install
```

Configure your MongoDB connection and any required environment variables according to the backend configuration.

Start the backend server:

```bash
npm start
```

The backend server runs on:

```text
http://localhost:5000
```

### 3. Set Up the Frontend

Open another terminal:

```bash
cd Frontend
npm install
```

Start the Vite development server:

```bash
npm run dev
```

Open the local URL displayed in your terminal to access the application.

## 🎨 UI/UX Design

The application interface is designed with a clean, accessible, and user-friendly approach.

The frontend design focuses on:
- Simple and intuitive navigation.
- Responsive layouts.
- Clear complaint-reporting workflows.
- Consistent visual styling.
- Easy access to essential application features.

## 🚀 Future Enhancements

- Real-time complaint status notifications.
- Dedicated municipal authority and administrator dashboards.
- Complaint prioritization based on severity.
- Advanced analytics and reporting.
- Improved geographical complaint visualization.
- Integration with municipal complaint management systems.

## 🌍 Project Impact

Civix – CleanStreet aims to encourage responsible citizenship by making civic issue reporting more accessible and transparent. By providing a centralized digital platform, the project supports community engagement and contributes towards cleaner, safer, and better-maintained public spaces.

## 👨‍💻 Author

**Aditya Yogesh Kedar**

Computer Engineering Graduate

GitHub: [Aditya28-Adi](https://github.com/Aditya28-Adi)

---

⭐ If you find this project useful, consider giving the repository a star!
