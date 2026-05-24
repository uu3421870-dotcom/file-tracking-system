# File Tracking System Portal

A comprehensive web-based file tracking system for managing, monitoring, and auditing file uploads, downloads, and access.

## Features

- **User Authentication**: Secure login and user management
- **File Management**: Upload, download, and organize files
- **Access Control**: Role-based permissions and file sharing
- **Audit Logs**: Track all file operations and user activities
- **Search & Filter**: Find files quickly with advanced search
- **Version Control**: Keep track of file versions
- **Dashboard**: Real-time overview of file activities
- **Responsive Design**: Works on desktop and mobile devices

## Tech Stack

- **Frontend**: React.js with TypeScript
- **Backend**: Node.js with Express.js
- **Database**: PostgreSQL
- **Authentication**: JWT (JSON Web Tokens)
- **Containerization**: Docker

## Project Structure

file-tracking-system/ ├── frontend/ # React application │ ├── src/ │ │ ├── components/ # Reusable React components │ │ ├── pages/ # Page components │ │ ├── services/ # API services │ │ ├── store/ # State management │ │ └── styles/ # CSS/styling │ ├── public/ │ └── package.json ├── backend/ # Express.js application │ ├── src/ │ │ ├── controllers/ # Route controllers │ │ ├── models/ # Database models │ │ ├── routes/ # API routes │ │ ├── middleware/ # Custom middleware │ │ ├── config/ # Configuration files │ │ └── utils/ # Utility functions │ ├── database/ │ │ └── migrations/ # Database migrations │ └── package.json ├── docker-compose.yml # Docker configuration ├── .env.example # Environment variables template └── docs/ # Documentation


