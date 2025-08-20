# Quest 3: Go Backend Development

## 🎯 Objective
Build a Go gRPC server that connects to PostgreSQL and serves video metadata.

## 📋 Tasks

### Task 3.1: Initialize Go Module
Set up the Go project structure:

```bash
cd solutions/backend
go mod init github.com/yourorg/video-streaming-backend
```

### Task 3.2: Database Connection
Implement PostgreSQL connection using `database/sql` and `pq` driver:

**Key Requirements:**
- Connection pooling
- Health check endpoint
- Environment variable configuration
- Graceful shutdown handling

### Task 3.3: Video Repository
Create a repository pattern for video operations:

**Interface:**
```go
type VideoRepository interface {
    ListVideos(ctx context.Context) ([]*Video, error)
    GetVideoByID(ctx context.Context, id int64) (*Video, error)
}
```

### Task 3.4: gRPC Server Implementation
Implement the `VideoService` gRPC server:

**Key Requirements:**
- Implement `ListVideos` method
- Handle database errors gracefully
- Add logging and metrics
- Validate input parameters

### Task 3.5: Server Bootstrap
Create the main server application:

**Key Features:**
- Configuration management
- Database migration
- gRPC server setup
- Health checks
- Graceful shutdown

### Task 3.6: Testing
Write unit tests for:
- Repository layer
- gRPC service layer
- Database connection

## 🛠️ Implementation Hints

### Project Structure
```
solutions/backend/
├── cmd/server/main.go
├── internal/
│   ├── config/
│   ├── database/
│   ├── repository/
│   ├── service/
│   └── server/
├── proto/ (generated code)
├── go.mod
├── go.sum
└── Dockerfile
```

### Key Dependencies
```go
require (
    google.golang.org/grpc v1.58.0
    github.com/lib/pq v1.10.9
    github.com/joho/godotenv v1.4.0
    // Add other dependencies as needed
)
```

### Database Query Example
```sql
SELECT id, title, file_path, duration, created_at 
FROM videos 
ORDER BY created_at DESC;
```

## 📝 Documentation Requirements

As you complete this quest, update your solution documentation:

### Task 3.7: Update Solution Documentation
Expand the `README.md` file in your `solution/` directory to include:

- **Backend Architecture**: Document your Go application structure
- **Database Integration**: Connection details and repository patterns
- **API Implementation**: gRPC service implementation details
- **Configuration**: Environment variables and setup requirements
- **Testing Guide**: How to run tests and verify functionality
- **Performance Notes**: Database queries and optimization considerations

**Add to your README.md:**
```markdown
## Go Backend Architecture

### Project Structure
[Document your file organization]

### Database Layer
- Repository Pattern: [Explain your implementation]
- Connection Management: [Pool configuration]
- Query Optimization: [Performance considerations]

### gRPC Service Layer
- Service Implementation: [Document each method]
- Error Handling: [How errors are managed]
- Validation: [Input validation approach]

### Configuration Management
[Environment variables and configuration options]

### Testing Strategy
[Unit tests, integration tests, and test data]

### Performance Monitoring
[Logging, metrics, and health checks]
```

### Documentation Updates
- Document all major code structures and patterns
- Include API endpoint examples and responses
- Add database query examples and performance notes
- Document error handling strategies
- Include testing procedures and examples
- Update architecture diagrams with backend components

## 🎉 Success Criteria
- [ ] Go server starts without errors
- [ ] Connects to PostgreSQL successfully
- [ ] gRPC `ListVideos` method works
- [ ] Returns sample video data
- [ ] Unit tests pass
- [ ] Code follows Go best practices
- [ ] **README.md updated with comprehensive backend documentation**

## 🔍 What You've Learned
- Go project structure and modules
- gRPC server implementation in Go
- Database connection and repository patterns
- Error handling and logging
- Unit testing in Go

## ➡️ Next Step
Proceed to **Quest 4: Frontend Development**
