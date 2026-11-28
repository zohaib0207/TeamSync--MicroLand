# Database Design

Database: MySQL

ORM: Spring Data JPA + Hibernate

Database Type: Relational SQL Database

## Planned Entities

## Planned Entities

### User
- id
- name
- email
- passwordHash
- college
- branch
- year
- bio
- githubUrl

### Skill
- id
- name
- category

### UserSkill
- id
- userId
- skillId
- proficiency

### Project
- id
- title
- description
- ownerId
- category
- status

### ProjectRequirement
- id
- projectId
- skillId
- requiredLevel

### Team
- id
- projectId
- teamName

### TeamMember
- id
- teamId
- userId
- role

### Invitation
- id
- projectId
- senderId
- receiverId
- status

Note:
Final relationships and constraints will be defined during backend implementation.
