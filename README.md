# 🛡️ CyberPedia – Cybersecurity Learning Platform

<p align="center">
  <img src="https://img.shields.io/badge/Domain-Cybersecurity-00ff66?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Frontend-React-61DAFB?style=for-the-badge&logo=react" />
  <img src="https://img.shields.io/badge/Backend-Node.js-339933?style=for-the-badge&logo=node.js" />
  <img src="https://img.shields.io/badge/Framework-Express.js-black?style=for-the-badge" />
  <img src="https://img.shields.io/badge/Deployment-Vercel-black?style=for-the-badge&logo=vercel" />
</p>

<p align="center">
  <b>Learn Cybersecurity. Explore Tools. Build Practical Knowledge.</b>
</p>

<p align="center">
  A beginner-friendly, web-based cybersecurity learning platform that brings structured learning resources, cybersecurity concepts, and practical guidance together in one place.
</p>

<p align="center">
  🌐 <a href="https://cyberpedia-frontend.vercel.app/"><b>Explore Live Project</b></a>
</p>

---

## 📌 About the Project

**CyberPedia** is a web-based cybersecurity learning platform developed to make cybersecurity education more structured, accessible, and beginner-friendly.

The platform provides organized learning resources across different cybersecurity domains, helping learners understand fundamental concepts, explore security tools, and gradually develop practical cybersecurity knowledge.

With its modular learning structure, intuitive interface, and interactive learning features, CyberPedia aims to simplify the process of exploring cybersecurity for beginners and students.

## ✨ Key Features

- 🔐 **User Authentication:** Login functionality for accessing the learning platform.
- 🔍 **Topic Navigation:** Explore and access cybersecurity topics.
- 📚 **Structured Learning:** Organized learning modules across multiple cybersecurity domains.
- 📈 **Learning Roadmap:** Domain-based learning roadmap functionality.
- 🖥️ **Virtual Lab Simulator:** Practice supported cybersecurity commands in a simulated terminal environment.
- 📖 **Beginner-Friendly Content:** Simplified explanations of cybersecurity concepts and terminology.
- ⚡ **Responsive Interface:** Clean and user-friendly interface for an accessible learning experience.
- 🎯 **Learning Progress:** Progress overview for learning topics.

## 📚 Learning Domains

### 1. Ethical Hacking
- Introduction to Ethical Hacking
- Reconnaissance
- Vulnerability Assessment
- Penetration Testing Concepts
- Cybersecurity Tools and Techniques

### 2. Network Fundamentals
- OSI Model
- TCP/IP Protocol Suite
- IP Addressing
- Routing and Switching
- Network Security Basics

### 3. Linux Fundamentals
- Introduction to Linux
- Linux Commands
- File System Management
- User and Permission Management
- Shell Scripting Basics
- Linux Security Concepts

## 🏗️ System Architecture

CyberPedia follows a client-server architecture with separate frontend and backend applications.

```text
             USER
               |
               v
       REACT FRONTEND
     (User Interface)
               |
               v
       AXIOS API CLIENT
               |
               v
      NODE.JS + EXPRESS
      (Backend API Logic)
               |
        +------+------+
        |      |      |
        v      v      v
      AUTH  ROADMAP  CONTENT
        |      |      |
        +------+------+
               |
               v
       JSON-BASED DATA
```

## 🛠️ Technology Stack

| Category | Technologies |
|---|---|
| Frontend | React.js, HTML5, CSS3, JavaScript |
| Styling | Tailwind CSS |
| Backend | Node.js, Express.js |
| API Communication | Axios, REST APIs |
| Data Management | JSON-based data files |
| Deployment | Vercel |
| Version Control | Git, GitHub |

## ⚙️ Core Functionalities

### 🔐 Authentication
Provides a login interface for users to access the platform.

### 📚 Learning Modules
Organizes cybersecurity topics into structured learning sections for easier navigation and understanding.

### 🗺️ Learning Roadmap
Provides a domain-based learning roadmap to help users explore cybersecurity concepts in a structured manner.

### 🖥️ Virtual Lab Simulator
Offers a terminal-style environment where users can interact with supported cybersecurity commands and explore their outputs.

### 📈 Progress Overview
Provides a visual overview of learning topics and progress within the platform.

## 🚀 Live Deployment

CyberPedia is deployed on **Vercel**, with frontend and backend hosted as separate projects.

| Component | Deployment |
|---|---|
| Frontend | [CyberPedia Live Website](https://cyberpedia-frontend.vercel.app/) |
| Backend | [CyberPedia Backend](https://cyberpedia-backend.vercel.app/) |
| API Health Check | [Check Backend Status](https://cyberpedia-backend.vercel.app/api/health) |
| GitHub Repository | [View Source Code](https://github.com/ChhaviAmbasta/CyberPedia) |

## 💻 Getting Started

Follow these steps to run CyberPedia locally.

### Prerequisites

- Node.js
- npm
- Git

### 1. Clone the Repository

```bash
git clone https://github.com/ChhaviAmbasta/CyberPedia.git
cd CyberPedia
```

### 2. Setup the Backend

```bash
cd cyberpedia/backend
npm install
npm start
```

The backend runs locally on:

```text
http://localhost:5000
```

### 3. Setup the Frontend

Open another terminal:

```bash
cd cyberpedia/frontend
npm install
npm start
```

The frontend will be available at:

```text
http://localhost:3000
```

### 4. Configure Backend API URL

For local development, configure the frontend environment variable:

```env
REACT_APP_API_URL=http://localhost:5000/api
```

For production, use the deployed backend API URL:

```env
REACT_APP_API_URL=https://cyberpedia-backend.vercel.app/api
```

## 🔮 Future Enhancements

- 🤖 AI-powered personalized learning recommendations.
- 🧪 Advanced interactive cybersecurity laboratories.
- 🏆 Certification and assessment modules.
- 💬 Community discussion and collaboration forum.
- ☁️ Expanded cloud security learning modules.
- 📊 Enhanced learning analytics and progress tracking.
- 🔑 Improved authentication and persistent user accounts.

## 👥 Project Team

Developed collaboratively by:

- **Chhavi Ambasta**
- Ishita Awasthi
- Pranov Goswami
- Param Shourya Mishra

## 🎓 Academic Information

**Project Type:** B.Tech Minor Project

**Department:** School of Computer Science, UPES Dehradun

**Specialization:** Computer Science and Engineering – Cyber Security & Digital Forensics

## 🤝 Contributing

Contributions, suggestions, and feedback are welcome!

If you would like to contribute:

1. Fork the repository.
2. Create a new feature branch.
3. Commit your changes.
4. Push your branch.
5. Open a Pull Request.

## ⭐ Support

If you find CyberPedia useful, consider giving this repository a ⭐ on GitHub!

---

<p align="center">
  <b>🛡️ CyberPedia – Making Cybersecurity Learning Accessible to Everyone.</b>
</p>
