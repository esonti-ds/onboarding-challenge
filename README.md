# Video Streaming Application - Challenge Repository

This repository contains the progressive challenge instructions for building a full-stack video streaming application.

## Quest Structure

Each quest builds upon the previous one, teaching different aspects of full-stack development:

- **Quest 1 (quest-1)**: Infrastructure - Database setup with Docker
- **Quest 2 (quest-2)**: API Definition - Protocol Buffer schemas and gRPC  
- **Quest 3 (quest-3)**: Backend Implementation - Go server with clean architecture
- **Quest 4 (quest-4)**: Frontend Foundation - Flutter web application
- **Quest 5 (quest-5)**: Feature Development - Video streaming implementation
- **Quest 6 (quest-6)**: Production Deployment - Production-ready configuration

## Using This Repository

### For Instructors
- Each quest is tagged with `quest-N` format
- Use tags to create specific learning modules
- Solutions are maintained in a separate repository

### For Developers  
- Checkout specific quest tags to work on challenges
- Follow the challenge instructions in each quest directory
- Reference the main quest repository for complete setup

## Tags

- `quest-1`: Infrastructure setup
- `quest-2`: API design and Protocol Buffers
- `quest-3`: Backend implementation
- `quest-4`: Frontend development
- `quest-5`: Video streaming features
- `quest-6`: Production deployment

## Quick Start

```bash
# Clone this repository
git clone $CHALLENGE_REPO_URL

# Checkout a specific quest
git checkout quest-1

# Follow the instructions in the quest directory
cd quest-1-infrastructure/
cat challenge.md
```

## Tech Stack

- **Frontend**: Flutter Web
- **Backend**: Go with gRPC + HTTP file server
- **Database**: PostgreSQL
- **Video Streaming**: HTML5 Video Player
- **Containerization**: Docker & Docker Compose
