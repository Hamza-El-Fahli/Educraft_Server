# 🌐 EDUCRAFT — Web Platform & Backend Server

[![Repository](https://img.shields.io/badge/GitHub-Educraft__Server-blue?logo=github)](https://github.com/Hamza-El-Fahli/Educraft_Server)
[![Mobile App](https://img.shields.io/badge/Mobile_Client-EDUCRAFT-green?logo=react)](https://github.com/Hamza-El-Fahli/EDUCRAFT)

**Educraft_Server** is the core web application and backend infrastructure for **EDUCRAFT**, an E-learning platform developed as a Final Year Project (*Projet de Fin d'Études - PFE*) for **Groupe EFET** (*École Française d'Enseignement Technique*).

This repository houses the **Next.js** web interfaces for both **Students** and **Professors/Administrators**, alongside the **Express.js** backend server and **MariaDB** database integration.

> 📱 Looking for the cross-platform student mobile app? Check out the [EDUCRAFT React Native Repository](https://github.com/Hamza-El-Fahli/EDUCRAFT).

---

## 📋 Table of Contents

- [Overview & Objectives](#-overview--objectives)
- [Features](#-features)
  - [Student Web Portal](#-student-web-portal)
  - [Professor & Admin Dashboard](#-professor--admin-dashboard)
- [Architecture & Tech Stack](#-architecture--tech-stack)
- [Database Schema (Merise)](#-database-schema-merise)
- [Getting Started](#-getting-started)
- [Testing & Security](#-testing--security)
- [Project Credits](#-project-credits)

---

## 🎯 Overview & Objectives

EDUCRAFT was built to modernize course delivery and academic tracking at EFET by eliminating geographical and logistical constraints. This web & server repository provides:

- **Unified Web Experience:** Responsive web portals tailored separately for learners and teaching staff.
- **Optimized Media Delivery:** Dedicated Express.js file handling for PDFs and video lessons to keep the Next.js web server fast and responsive.
- **Centralized Management:** Complete administrative control over users, academic tracks (*Filières*), courses, modules, chapters, and quizzes.

---

## ✨ Features

### 👨‍🎓 Student Web Portal
- **Secure Authentication:** Role-based login redirecting students directly to their learning workspace.
- **Course Catalog:** Browse courses filtered by academic track (e.g., *Réseaux Informatiques - CCNA 1-4*, *SE Open Source*, *Gestion des Bases de Données*).
- **Structured Learning:** Navigate through Modules and Chapters, view/download **PDF** documents, and watch instructional videos.
- **Interactive Chapter Quizzes:** Complete Multiple-Choice Quizzes (MCQs) with instant grading and sequential progression unlocking.

### 👨‍🏫 Professor & Admin Dashboard
- **Analytics Overview:** Visual charts displaying weekly student logins, user role distribution, new student registrations by track (*TGI*, *TSSRI*, *FC*), and recently added courses.
- **User Management (`Users Management`):** Create, edit, and delete student and instructor accounts with assigned academic year (*Année*) and track (*Filière*).
- **Curriculum Builder:** Full CRUD management across the entire educational hierarchy:
  - **Courses Management**
  - **Modules Management**
  - **Chapters Management**
- **Content & Assessment Tools:**
  - **Lessons Management:** Upload and attach PDFs, videos, or plain text lessons to specific chapters.
  - **Quizzes Management:** Build MCQ banks, set correct answers, and filter questions by course, module, chapter, or quiz number.

---

## 🏗️ Architecture & Tech Stack

The system implements a **3-Tier Client-Server Architecture** following the **MVC (Model-View-Controller)** pattern:

```
┌─────────────────────────────────────────────────────────────┐
│                    PRESENTATION TIER                        │
│        Next.js Web App (Student Portal & Admin Panel)       │
└──────────────────────────────┬──────────────────────────────┘
                               │ HTTP/HTTPS (JWT)
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                   APPLICATION / LOGIC TIER                  │
│   Express.js Server (REST API + PDF/Video Media Storage)    │
└──────────────────────────────┬──────────────────────────────┘
                               │
                               ▼
┌─────────────────────────────────────────────────────────────┐
│                         DATA TIER                           │
│               MariaDB Relational Database                   │
└─────────────────────────────────────────────────────────────┘
```

| Component | Technology | Role |
| :--- | :--- | :--- |
| **Web Frontend** | **Next.js** (React) | SSR, dynamic routing, Student Web UI, and Teacher/Admin Dashboard. |
| **Backend & Storage** | **Node.js & Express.js** | REST API endpoints, authentication logic, and media/PDF file server. |
| **Database** | **MariaDB** | Relational storage for users, curriculum hierarchy, quizzes, and progress. |
| **Language** | **JavaScript / TypeScript** | Core development languages. |
| **Containerization** | **Docker** | Environment consistency across development and deployment. |
| **E2E Testing** | **Cypress** | Automated end-to-end user flow testing. |

---

## 🗄️ Database Schema (Merise)

Designed using the **Merise** methodology (MCD / MLD / MCT), the MariaDB database includes the following tables:

- **`UTILISATEUR`**: User credentials, role/profile (`Admin`, `Professeur`, `Apprenant`), academic year (`annee_scolaire`), and track (`filiere`).
- **`COURS`**: Courses (e.g., *CCNA 1*) associated with an instructor (`#id-Utilisateur`).
- **`MODULE`**: Course modules linked to `#id-cours`.
- **`CHAPITRE`**: Chapters linked to `#id-module`.
- **`LESSON`**: Lesson resources (`contenu`, `type`: PDF/Video/Text) linked to `#id-chapitre`.
- **`TEST`**: Quiz questions, answer choices, and correct answers linked to `#id-chapitre`.
- **`PROGRESSION`**: Tracks student chapter completion dates (`#id-Utilisateur`, `#id-chapitre`, `date`).

---

## 🚀 Getting Started

### Prerequisites
- [Node.js](https://nodejs.org/) (v18+ recommended)
- [MariaDB](https://mariadb.org/) Server
- [Docker](https://www.docker.com/) (optional)

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Hamza-El-Fahli/Educraft_Server.git
   cd Educraft_Server
   ```

2. **Database Configuration**
   - Create a MariaDB database (e.g., `educraft`).
   - Initialize the tables based on the Merise MLD schema (`UTILISATEUR`, `COURS`, `MODULE`, `CHAPITRE`, `LESSON`, `TEST`, `PROGRESSION`).

3. **Install Dependencies & Configure Environment**
   - Install packages for the Next.js application and Express.js server:
     ```bash
     npm install
     ```
   - Create the required `.env` file(s) with your database credentials, JWT secret, and server ports:
     ```env
     DB_HOST=localhost
     DB_USER=root
     DB_PASSWORD=your_password
     DB_NAME=educraft
     JWT_SECRET=your_jwt_secret
     PORT=5000
     ```

4. **Run the Application**
   - Start the Express.js backend/media server and the Next.js web server:
     ```bash
     npm run dev
     ```
   - Open `http://localhost:3000` in your browser.

---

## 🔒 Testing & Security

- **JWT Authentication:** Stateless token-based authentication securing API routes and enforcing role-based access control.
- **HTTPS:** Encrypted data transmission between clients and servers.
- **Cypress E2E Tests:** Automated test suites simulating login, course navigation, and CRUD workflows.

---

## 🎓 Project Credits

- **Author:** Hamza El Fahli
- **Supervisor (*Encadrant*):** M. Abdelilah El Moudni
- **Institution:** Groupe EFET — *École Française d'Enseignement Technique*
- **Program (*Filière*):** *Technicien Spécialisé en Systèmes et Réseaux Informatiques (TSSRI)*
- **Academic Year:** 2023 – 2024
