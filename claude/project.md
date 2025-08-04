# Spring Boot TODO Application with JWT Authentication and Google Pub/Sub

## Project Overview
A Spring Boot REST API for managing TODO items with JWT token authentication and Google Pub/Sub integration for messaging when items are created, updated, or deleted.

## Step-by-Step Implementation Plan

### Step 1: Basic Dependencies Setup
**Goal**: Set up basic Spring Boot application with web capabilities
**Result**: Application starts successfully and responds to basic health checks

**Checklist:**
- [x] Add Spring Boot Actuator dependency to build.gradle
- [x] Add Spring Boot Validation dependency to build.gradle
- [x] Create basic health check controller (`/api/health`)
- [x] Update application.properties with basic configurations
- [x] Run application and verify it starts without errors
- [x] Test health check endpoint returns 200 OK
- [x] Verify application runs on default port 8080

### Step 2: Database Integration
**Goal**: Add database support and basic TODO entity
**Result**: Application with database connectivity and TODO entity persistence

**Checklist:**
- [ ] Add Spring Data JPA dependency to build.gradle
- [ ] Add H2 database dependency to build.gradle
- [ ] Create TODO entity class with annotations
  - [ ] @Entity annotation on class
  - [ ] @Id and @GeneratedValue for id field
  - [ ] id (Long), name (String), dueDate (LocalDate) fields
  - [ ] Default constructor and getters/setters
- [ ] Create TodoRepository interface extending JpaRepository
- [ ] Add database configuration to application.properties
  - [ ] H2 console enabled
  - [ ] JPA show-sql enabled
  - [ ] Database URL and driver configuration
- [ ] Run application and verify database connection
- [ ] Access H2 console at /h2-console and verify TODO table exists
- [ ] Test basic repository operations in a test method

### Step 3: Basic REST API Endpoints
**Goal**: Implement CRUD operations for TODO items
**Result**: Fully functional REST API for TODO management (without authentication)

**Checklist:**
- [ ] Create TodoService class with business logic
  - [ ] findAll() method
  - [ ] findById() method
  - [ ] save() method
  - [ ] deleteById() method
- [ ] Create TodoController class with REST endpoints
  - [ ] @RestController and @RequestMapping("/api/todos")
  - [ ] GET /api/todos - list all todos
  - [ ] GET /api/todos/{id} - get todo by id
  - [ ] POST /api/todos - create new todo
  - [ ] PUT /api/todos/{id} - update existing todo
  - [ ] DELETE /api/todos/{id} - delete todo
- [ ] Create TodoRequest DTO for input validation
  - [ ] @NotBlank validation for name field
  - [ ] Optional dueDate field
- [ ] Add @Valid annotation to controller methods
- [ ] Test all endpoints using Postman/curl:
  - [ ] Create a new todo (POST)
  - [ ] Get all todos (GET)
  - [ ] Get specific todo (GET by ID)
  - [ ] Update todo (PUT)
  - [ ] Delete todo (DELETE)
- [ ] Verify proper HTTP status codes (200, 201, 404, etc.)

### Step 4: JWT Authentication & Security
**Goal**: Secure the API with JWT token validation
**Result**: Protected API that validates Bearer tokens from external authorization service

**Checklist:**
- [ ] Add Spring Security dependency to build.gradle
- [ ] Add JWT library dependency (io.jsonwebtoken:jjwt-api, jjwt-impl, jjwt-jackson)
- [ ] Create JwtUtil class for token operations
  - [ ] extractUsername() method
  - [ ] extractExpiration() method
  - [ ] validateToken() method
  - [ ] isTokenExpired() method
- [ ] Create JwtAuthenticationFilter class
  - [ ] Extend OncePerRequestFilter
  - [ ] Extract Bearer token from Authorization header
  - [ ] Validate token and set authentication
- [ ] Create SecurityConfig class
  - [ ] @EnableWebSecurity annotation
  - [ ] Configure security filter chain
  - [ ] Disable CSRF for stateless API
  - [ ] Add JWT filter before UsernamePasswordAuthenticationFilter
  - [ ] Secure /api/** endpoints
  - [ ] Allow /api/health endpoint without authentication
- [ ] Add JWT configuration to application.properties
  - [ ] jwt.secret or jwt.public-key property
- [ ] Test authentication:
  - [ ] Access protected endpoint without token (401 Unauthorized)
  - [ ] Access protected endpoint with invalid token (401 Unauthorized)
  - [ ] Access protected endpoint with valid token (200 OK)
  - [ ] Health endpoint accessible without token

### Step 5: Google Pub/Sub Integration
**Goal**: Publish messages to Google Pub/Sub on TODO operations
**Result**: Complete application that publishes events to Pub/Sub

**Checklist:**
- [ ] Add Google Cloud Pub/Sub dependency to build.gradle
- [ ] Create PubSubConfig configuration class
  - [ ] Configure PubSubTemplate bean
  - [ ] Set up topic and subscription configuration
- [ ] Create TodoEventPublisher service class
  - [ ] publishTodoCreated() method
  - [ ] publishTodoUpdated() method
  - [ ] publishTodoDeleted() method
  - [ ] Handle async publishing with CompletableFuture
- [ ] Create TodoEvent DTO class
  - [ ] action field (CREATE/UPDATE/DELETE)
  - [ ] todoId, todoName, dueDate fields
  - [ ] timestamp field
- [ ] Integrate publishing in TodoService
  - [ ] Publish CREATE event after saving new todo
  - [ ] Publish UPDATE event after updating todo
  - [ ] Publish DELETE event after deleting todo
- [ ] Add Pub/Sub configuration to application.properties
  - [ ] spring.cloud.gcp.project-id
  - [ ] pubsub.topic.name
- [ ] Add error handling for Pub/Sub operations
  - [ ] Log publishing failures
  - [ ] Don't fail main operation if publishing fails
- [ ] Test message publishing:
  - [ ] Create todo and verify message published
  - [ ] Update todo and verify message published
  - [ ] Delete todo and verify message published

### Step 6: Enhanced Error Handling & Validation
**Goal**: Improve application robustness and user experience
**Result**: Production-ready error handling and validation

**Checklist:**
- [ ] Create GlobalExceptionHandler class
  - [ ] @ControllerAdvice annotation
  - [ ] Handle ValidationException (400 Bad Request)
  - [ ] Handle EntityNotFoundException (404 Not Found)
  - [ ] Handle JwtException (401 Unauthorized)
  - [ ] Handle generic Exception (500 Internal Server Error)
- [ ] Create ErrorResponse DTO class
  - [ ] timestamp, status, error, message, path fields
- [ ] Add custom exceptions
  - [ ] TodoNotFoundException
  - [ ] InvalidTokenException
- [ ] Enhance validation in TodoRequest
  - [ ] @Size annotation for name field
  - [ ] Custom validation for dueDate (not in past)
- [ ] Add logging configuration
  - [ ] Configure logback-spring.xml
  - [ ] Add meaningful log messages in services
- [ ] Test error scenarios:
  - [ ] Invalid input validation (400)
  - [ ] Non-existent todo ID (404)
  - [ ] Invalid JWT token (401)
  - [ ] Server errors handled gracefully (500)

### Step 7: Testing & Documentation
**Goal**: Ensure code quality and provide API documentation
**Result**: Well-tested application with comprehensive documentation

**Checklist:**
- [ ] Add testing dependencies
  - [ ] Spring Boot Test Starter
  - [ ] TestContainers (if using real database)
- [ ] Create unit tests
  - [ ] TodoServiceTest class
  - [ ] TodoEventPublisherTest class
  - [ ] JwtUtilTest class
- [ ] Create integration tests
  - [ ] TodoControllerTest class with @WebMvcTest
  - [ ] Full integration test with @SpringBootTest
- [ ] Create security tests
  - [ ] Test JWT authentication flow
  - [ ] Test authorization on protected endpoints
- [ ] Add API documentation
  - [ ] Add springdoc-openapi dependency
  - [ ] Add @OpenAPIDefinition annotation
  - [ ] Document API endpoints with @Operation annotations
  - [ ] Configure Swagger UI
- [ ] Create README.md with:
  - [ ] Project description
  - [ ] Setup instructions
  - [ ] API documentation
  - [ ] Environment variables
- [ ] Final testing:
  - [ ] All unit tests pass
  - [ ] All integration tests pass
  - [ ] API documentation accessible at /swagger-ui.html
  - [ ] Full end-to-end flow works

## Implementation Notes

### Authentication Flow
1. External service generates JWT tokens
2. Client includes token in Authorization header: `Bearer <token>`
3. Application validates token signature and claims
4. Protected endpoints accessible with valid tokens

### TODO Entity Structure
```json
{
  "id": "long (auto-generated)",
  "name": "string (required)",
  "dueDate": "date (optional)"
}
```

### Google Pub/Sub Message Format
```json
{
  "action": "CREATE|UPDATE|DELETE",
  "todoId": "long",
  "todoName": "string",
  "dueDate": "date (optional)",
  "timestamp": "datetime"
}
```

### API Endpoints
- `GET /api/todos` - List all TODO items
- `GET /api/todos/{id}` - Get specific TODO item
- `POST /api/todos` - Create new TODO item
- `PUT /api/todos/{id}` - Update existing TODO item
- `DELETE /api/todos/{id}` - Delete TODO item

### Required Environment Variables
- `JWT_SECRET` or `JWT_PUBLIC_KEY` - For token validation
- `GOOGLE_CLOUD_PROJECT` - Google Cloud project ID
- `PUBSUB_TOPIC_NAME` - Pub/Sub topic name
- `GOOGLE_APPLICATION_CREDENTIALS` - Path to service account key (for local development)

## Current Status
- [x] Initial Spring Boot application created
- [x] **Step 1: Basic Dependencies Setup** (7/7 tasks completed) ✅
- [ ] **Step 2: Database Integration** (0/11 tasks completed)
- [ ] **Step 3: Basic REST API Endpoints** (0/15 tasks completed)
- [ ] **Step 4: JWT Authentication & Security** (0/13 tasks completed)
- [ ] **Step 5: Google Pub/Sub Integration** (0/12 tasks completed)
- [ ] **Step 6: Enhanced Error Handling & Validation** (0/11 tasks completed)
- [ ] **Step 7: Testing & Documentation** (0/15 tasks completed)

## Progress Tracking
**Total Tasks: 84**
**Completed: 8/84 (9.5%)**

## Next Steps
Ready to begin **Step 2: Database Integration**

---
*Use this checklist to track your progress. Mark each checkbox as [ ] → [x] when completed.*
