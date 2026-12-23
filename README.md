# EduAI - AI-Powered EdTech Platform

EduAI is a comprehensive AI-powered educational technology platform designed for teachers and administrators to manage students, generate quizzes, analyze performance, and interact with an advanced AI chatbot.

## Features

- **User Roles**: Admin and Teacher authentication
- **AI Chatbot**: RAG-based assistant for academic tutoring
- **Quiz Generator**: AI-powered quiz creation and management
- **Student Analytics**: Performance tracking and risk analysis
- **Email Alerts**: Automated notifications for high-risk students
- **File Upload**: Support for PDF, DOCX, and TXT academic materials
- **Dashboard**: Role-based dashboards with analytics and insights

## Tech Stack

- **Backend**: Flask, PostgreSQL, SQLAlchemy
- **AI/ML**: OpenAI API, SentenceTransformers, FAISS, ChromaDB
- **Frontend**: HTML, CSS, Bootstrap, JavaScript, Chart.js
- **Deployment**: Ready for production deployment

## Installation

1. Clone the repository
2. Install dependencies: `pip install -r requirements.txt`
3. Set up PostgreSQL database
4. Configure environment variables in `.env`
5. Run database migrations
6. Start the application: `python backend/app.py`

## Database Setup

Run the provided SQL scripts to create tables and insert sample data.

## Usage

- Admin: Manage teachers, students, courses, and platform settings
- Teacher: Access student analytics, generate quizzes, use AI chatbot, upload materials

## Architecture

The platform uses a modular architecture with separate components for:
- Authentication and authorization
- AI chatbot with RAG pipeline
- Quiz generation and management
- Analytics and reporting
- File upload and processing