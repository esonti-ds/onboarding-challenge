# Onboarding Quest: ## 📚 Quest Structure

Each quest contains:
- **Instructions** (`challenge.md`) - What to build and learn
- **Solution** (`solution/` directory) - Working code at this stage
- **Documentation** (`solution/README.md`) - Comprehensive technical guide

The solutions build progressively - each quest's solution contains everything from previous quests plus new components.ack Video Streaming Application

Welcome to the team! 🎉 This onboarding quest will guide you through building a complete full-stack application using our tech stack.

## 🎯 Quest Objective

Build a video streaming application that:
- Lists available MP4 videos stored in a PostgreSQL database
- Streams videos from a Go backend to a Flutter web frontend using HTML5 video
- Uses gRPC for metadata API communication and HTTP for video file serving
- Runs entirely in Docker containers for local development

## 🛠️ Tech Stack

- **Frontend**: Flutter Web
- **Backend**: Go with gRPC + HTTP file server
- **Database**: PostgreSQL
- **Video Streaming**: HTML5 Video Player
- **Containerization**: Docker & Docker Compose

## � Quest Structure

Each quest contains:
- **Instructions** (`README.md`) - What to build and learn
- **Solution** (`solution/` directory) - Working code at this stage

The solutions build progressively - each quest's solution contains everything from previous quests plus new components.

## 🗺️ Quest Map

### [Quest 1: Infrastructure](./quests/quest-1-infrastructure/)
- Set up Docker environment
- Create PostgreSQL database with video metadata
- Verify database connectivity
- **Solution**: Database container with sample data

### [Quest 2: API Definition](./quests/quest-2-api/)
- Define Protocol Buffer schemas
- Generate Go and Dart gRPC code
- Create basic service contracts
- **Solution**: Database + Protocol buffer definitions

### [Quest 3: Backend Implementation](./quests/quest-3-backend/)
- Build Go backend server with clean architecture
- Implement gRPC services and HTTP file server
- Add database connectivity and repository pattern
- **Solution**: Database + Proto + Go backend (ports 8080, 8081)

### [Quest 4: Frontend Foundation](./quests/quest-4-frontend/)
- Create Flutter web application
- Implement gRPC client and state management
- Build video catalog UI with Material Design
- **Solution**: Database + Proto + Backend + Flutter frontend

### [Quest 5: Feature Development](./quests/quest-5-feature/)
- Implement HTML5 video player
- Add video playback functionality
- Configure CORS for video file access
- **Solution**: Complete video streaming application

### [Quest 6: Production Deployment](./quests/quest-6-deployment/)
- Production-ready Docker configuration
- Add health checks and resource management
- Implement proper service orchestration
- **Solution**: Production-ready containerized application

## 🚀 Getting Started

### Prerequisites
- Docker Desktop installed and running
- Docker Compose available
- Text editor (VS Code recommended)
- Basic knowledge of command line

### Start Your Journey
1. Begin with [Quest 1](./quests/quest-1-infrastructure/) - Infrastructure
2. Follow each quest in sequential order
3. Each quest has detailed instructions and a working solution
4. Test solutions with `docker-compose up` in the solution directory

### Quick Navigation
```bash
# View all quests
ls quests/

# Start Quest 1
cd quests/quest-1-infrastructure/
cat challenge.md

# Test Quest 1 solution
cd quests/quest-1-infrastructure/solution/
docker-compose up
```

## 📁 Project Structure

```
├── quests/                      # Main quest directory
│   ├── README.md               # Quest overview and instructions
│   ├── quest-1-infrastructure/ # Database foundation
│   │   ├── challenge.md        # Quest 1 instructions
│   │   └── solution/           # Working database setup
│   │       └── README.md       # Comprehensive solution documentation
│   ├── quest-2-api/            # Protocol definitions
│   │   ├── challenge.md        # Quest 2 instructions  
│   │   └── solution/           # Database + Proto definitions
│   │       └── README.md       # API documentation
│   ├── quest-3-backend/        # Go server implementation
│   │   ├── challenge.md        # Quest 3 instructions
│   │   └── solution/           # Database + Proto + Backend
│   │       └── README.md       # Backend architecture documentation
│   ├── quest-4-frontend/       # Flutter web application
│   │   ├── challenge.md        # Quest 4 instructions
│   │   └── solution/           # Database + Proto + Backend + Frontend
│   │       └── README.md       # Full-stack documentation
│   ├── quest-5-feature/        # Video streaming implementation
│   │   ├── challenge.md        # Quest 5 instructions
│   │   └── solution/           # Complete video streaming app
│   │       └── README.md       # Video streaming documentation
│   └── quest-6-deployment/     # Production ready deployment
│       ├── challenge.md        # Quest 6 instructions
│       └── solution/           # Production containerized app
│           └── README.md       # Production deployment documentation
├── sample-videos/              # Video files for testing
├── solutions/                  # Final complete solution (reference)
└── docs/                       # Additional documentation
```
## 🎓 Learning Outcomes

By completing this quest, you will:
- Understand our microservices architecture
- Master gRPC API development
- Learn WebRTC streaming implementation
- Practice containerization with Docker
- Experience full-stack development workflow

## 🆘 Need Help?

- Check the `docs/` directory for additional resources
- Review solution code in `solutions/` directory
- Ask team members for guidance
- Create issues for quest improvements

Let's begin your adventure! Start with [Quest 1: Infrastructure](./quests/quest-1-infrastructure/). 🚀
