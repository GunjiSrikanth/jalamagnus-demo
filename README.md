# JALA Magnus – Interactive Web Application

## Project Overview

JALA Magnus is a modern, interactive web application built using Next.js, React, TypeScript, and Tailwind CSS.

The project provides a user interface with authentication screens, employee management functionality, profile options, and interactive component demonstrations.

## Technology Stack

- **Frontend Framework:** Next.js 16.5.3
- **UI Library:** React 19.3.1
- **Programming Language:** TypeScript
- **Styling:** Tailwind CSS 4
- **Package Manager:** npm

## Current Features

### 1. User Authentication
- User registration
- User login
- Forgot password interface
- User session handling using browser storage

### 2. User Profile
- User profile menu
- Profile information display
- Logout functionality

### 3. Employee Management
- Add employee records
- View employee information
- Edit employee records
- Delete employee records
- Search employees

### 4. Interactive Components
- Multiple interactive component demonstrations
- Form inputs and controls
- Dynamic user interface elements
- Dark mode functionality

## Project Structure

```text
magnus-demo/
│
├── app/
│   ├── favicon.ico
│   ├── globals.css
│   ├── layout.tsx
│   └── page.tsx
│
├── public/
│   ├── file.svg
│   ├── globe.svg
│   ├── next.svg
│   ├── vercel.svg
│   └── window.svg
│
├── .gitignore
├── AGENTS.md
├── eslint.config.mjs
├── next-env.d.ts
├── next.config.ts
├── package.json
├── package-lock.json
├── README.md
└── tsconfig.json
```

## Getting Started

### Prerequisites

Install the following:

- Node.js
- npm
- Visual Studio Code

### Installation

Clone or download the project and open its directory.

Install dependencies:

```bash
npm install
```

### Run Development Server

```bash
npm run dev
```

Open the application:

http://localhost:3000

### Production Build

```bash
npm run build
```

Start the production server:

```bash
npm run start
```

## Database Integration – Planned

PostgreSQL and Prisma integration are planned for the next development phase.

Planned functionality:

- PostgreSQL database connection
- Prisma ORM
- Secure user authentication
- Password hashing
- Email-based password recovery
- Database-backed employee management
- User profiles and role-based access
- Admin dashboard

**Note:** PostgreSQL and Prisma are not yet configured in the current project.

## Development Status

**Current Stage:** Frontend implementation completed; backend integration pending.

The next phase focuses on implementing a secure backend, persistent database storage, authentication, and administrative functionality.

## Project Information

**Project Name:** JALA Magnus  
**Project Type:** Interactive Web Application  
**Framework:** Next.js  
**Status:** Under Development

---

*Developed as a web application project using modern JavaScript technologies.*
