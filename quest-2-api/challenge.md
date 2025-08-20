# Quest 2: API Definition

## 🎯 Objective
Define Protocol Buffer schemas and generate gRPC code for Go backend and Flutter frontend.

## 📋 Tasks

### Task 2.1: Define Video Service Proto
Create the main service definition in `solutions/protos/video_service.proto`:

**Key Requirements:**
- Define `Video` message with id, title, file_path, duration
- Create `ListVideosRequest` and `ListVideosResponse` messages
- Define `VideoService` with `ListVideos` RPC method
- Add WebRTC signaling methods for future use

### Task 2.2: Generate Go Code
Install Protocol Buffer compiler and generate Go code:

```bash
# Install protoc and Go plugins
go install google.golang.org/protobuf/cmd/protoc-gen-go@latest
go install google.golang.org/grpc/cmd/protoc-gen-go-grpc@latest

# Generate Go code
protoc --go_out=solutions/backend --go-grpc_out=solutions/backend solutions/protos/*.proto
```

### Task 2.3: Generate Dart Code
Generate Dart code for Flutter:

```bash
# Install Dart protoc plugin
dart pub global activate protoc_plugin

# Generate Dart code
protoc --dart_out=grpc:solutions/frontend/lib/generated solutions/protos/*.proto
```

### Task 2.4: Verify Generated Code
Check that the generated code compiles:

**Go:**
```bash
cd solutions/backend
go mod tidy
go build ./...
```

**Dart:**
```bash
cd solutions/frontend
flutter pub get
flutter analyze
```

## 🛠️ Implementation Hints

### Proto File Structure
```protobuf
syntax = "proto3";

package video;
option go_package = "github.com/yourorg/video-streaming/proto";

// Define your messages and services here
```

### Key Messages to Define
- `Video`: Core video metadata
- `ListVideosRequest`: Empty or with pagination
- `ListVideosResponse`: Contains list of videos
- `StreamRequest`: For WebRTC streaming
- `SignalingMessage`: For WebRTC signaling

## 📝 Documentation Requirements

As you complete this quest, update your solution documentation:

### Task 2.5: Update Solution Documentation
Update the `README.md` file in your `solution/` directory to include:

- **Protocol Buffer Definitions**: Document your service contracts
- **API Documentation**: Describe each RPC method and message
- **Code Generation**: Instructions for regenerating client/server code
- **Integration Guide**: How frontend and backend will communicate
- **Schema Evolution**: How to handle future API changes

**Add to your README.md:**
```markdown
## gRPC API Definition

### Video Service
- `ListVideos()`: Returns all available videos
- [Document other methods]

### Message Types
- `Video`: [Describe fields and purpose]
- `ListVideosRequest`: [Describe request structure]
- `ListVideosResponse`: [Describe response structure]

### Code Generation
[Instructions for regenerating protobuf code]

### API Versioning
[How to handle breaking changes]
```

### Documentation Updates
- Document all proto file changes
- Include API examples and use cases
- Add code generation commands
- Update architecture diagrams if needed
- Note any breaking changes or migrations needed

## 🎉 Success Criteria
- [ ] Proto file defines all required messages and services
- [ ] Go code generates without errors
- [ ] Dart code generates without errors
- [ ] Both projects compile successfully
- [ ] **README.md updated with comprehensive API documentation**

## 🔍 What You've Learned
- Protocol Buffers schema definition
- gRPC service contracts
- Code generation for multiple languages
- Build system integration

## ➡️ Next Step
Proceed to **Quest 3: Backend Development**
