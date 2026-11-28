# API Contracts

Base URL:
http://localhost:8080

## Authentication

POST /api/auth/register

POST /api/auth/login

## User Profiles

GET /api/users/me

PUT /api/users/me

PUT /api/users/me/skills

## Projects

POST /api/projects

GET /api/projects

GET /api/projects/{id}

## Matching

GET /api/projects/{id}/matches

## Invitations

POST /api/invitations

PATCH /api/invitations/{id}/accept

## AI Assistant

POST /api/ai/assist

Note:
These are proposed endpoints. Request and response JSON structures will be finalized during backend implementation.
