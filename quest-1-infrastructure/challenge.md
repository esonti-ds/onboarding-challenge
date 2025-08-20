# Quest 1: Infrastructure

## 🎯 Objective
Set up the development environment and create a PostgreSQL database with video metadata.

## 📋 Tasks

### Task 1.1: Verify Prerequisites
Ensure you have the following installed:
- Docker Desktop
- Docker Compose
- Git
- Code editor (VS Code recommended)

**Verification Commands:**
```bash
docker --version
docker-compose --version
```

### Task 1.2: Start PostgreSQL Database
Start the PostgreSQL container using the solution in this quest:

```bash
cd quests/quest-1-setup/solution
docker-compose up postgres
```

**Expected Output:**
- Container starts successfully
- Database initializes with sample data
- Health check passes

### Task 1.3: Connect to Database
Connect to the database and verify the schema:

```bash
# Connect to PostgreSQL
docker exec -it onboarding-quest-postgres-1 psql -U questuser -d video_streaming_db

# List tables
\dt

# Query videos table
SELECT * FROM videos;

# Exit PostgreSQL
\q
```

### Task 1.4: Explore Sample Videos
The sample videos are mounted in the container. Check available files:

```bash
docker exec -it onboarding-quest-postgres-1 ls -la /var/lib/postgresql/videos/
```

## 📝 Documentation Requirements

As you complete this quest, create and update the following documentation:

### Task 1.5: Create Solution Documentation
Create a comprehensive `README.md` file in your `solution/` directory that includes:

- **Architecture Overview**: Database design and container setup
- **Setup Instructions**: Step-by-step deployment guide
- **Database Schema**: Document tables, columns, and relationships
- **Connection Details**: How to access and query the database
- **Troubleshooting**: Common issues and solutions
- **Sample Data**: Description of the included video metadata

**Template:**
```markdown
# Quest 1 Solution: Database Foundation

## Architecture Overview
[Describe your database architecture]

## Setup Instructions
[Step-by-step setup guide]

## Database Schema
[Document your tables and relationships]

## Testing and Verification
[How to test the database setup]

## Troubleshooting
[Common issues and solutions]
```

### Documentation Best Practices
- Use clear, concise language
- Include code examples and commands
- Add screenshots for complex UI elements
- Document any custom configurations
- Update documentation when you make changes

## 🎉 Success Criteria
- [ ] PostgreSQL container is running
- [ ] Database contains `videos` table with sample data
- [ ] Sample video files are accessible
- [ ] Can connect to database successfully
- [ ] **README.md created in solution/ directory with comprehensive documentation**

## 🔍 What You've Learned
- Docker container orchestration
- PostgreSQL database setup
- Container volume mounting
- Database initialization scripts

## 📁 Solution
The complete solution for this quest is available in the `solution/` directory:
- `docker-compose.yml` - Database container configuration
- `database/init.sql` - Database schema and sample data

To run the solution:
```bash
cd quests/quest-1-setup/solution
docker-compose up
```

## ➡️ Next Step
Proceed to **Quest 2: API Definition**
