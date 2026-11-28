# System Architecture

## Project
TeamSync AI

AI-powered student collaboration and intelligent team formation platform.

## Architecture Components

1. Frontend: React + Tailwind CSS
2. Mobile: Capacitor + WebView
3. Backend: Java + Spring Boot
4. Database: PostgreSQL
5. AI Integration: Gemini API / LLM

## Application Flow

User → React Frontend → Spring Boot REST APIs → PostgreSQL Database

AI Assistant → Spring Boot APIs → Candidate Matching → LLM-generated Recommendations

## Core Modules

- Authentication
- User Profiles
- Skills Management
- Project Management
- Team Matching
- Team Management
- AI Assistant

## Architecture Style

Modular Monolithic Backend with REST API communication.
