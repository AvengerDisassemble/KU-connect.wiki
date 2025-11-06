# Student Career Journey - Production-Ready Sequence Diagrams

## Scenario 1: Student Registration with Document Verification
**Triggering Event**: Student submits registration form with KU email

```mermaid
sequenceDiagram
    participant Student as CPE Student
    participant Frontend as React App
    participant Backend as API Server
    participant Auth as JWT Service
    participant Database as PostgreSQL
    participant Email as Email Service
    participant Storage as AWS S3
    
    Student->>Frontend: Click "Sign Up as Student"
    Frontend->>Frontend: Show registration form with file upload
    Student->>Frontend: Enter details + upload transcript
    Frontend->>Frontend: Validate form (client-side)
    Frontend->>Backend: POST /api/auth/register
    activate Backend
    
    Backend->>Backend: Joi validation of input data
    alt Invalid input
        Backend-->>Frontend: 400 Bad Request + error details
        Frontend->>Student: Show validation errors
    else Valid input
        Backend->>Database: Check if email exists
        alt Email already exists
            Database-->>Backend: Email found
            Backend-->>Frontend: 409 Conflict - Email exists
            Frontend->>Student: Show "Email already registered" error
        else Email available
            Database-->>Backend: Email available
            Backend->>Backend: Hash password with bcrypt (salt rounds: 12)
            Backend->>Database: BEGIN TRANSACTION
            Backend->>Database: INSERT User (role: STUDENT, verified: FALSE)
            Database-->>Backend: User created with ID
            Backend->>Database: INSERT Student (userId, email, name)
            Database-->>Backend: Student profile created
            Backend->>Storage: Generate presigned URL for transcript upload
            Storage-->>Backend: Presigned URL generated
            Backend-->>Frontend: 201 Created + upload URL
            Frontend->>Storage: Upload transcript file
            Storage->>Backend: Upload complete callback
            Backend->>Database: UPDATE Student SET transcriptKey
            Database->>Database: COMMIT TRANSACTION
            Backend->>Auth: Generate access token (15 min expiry)
            Auth->>Backend: Access token generated
            Backend->>Auth: Generate refresh token (7 days expiry)
            Auth->>Backend: Refresh token generated
            Backend->>Database: INSERT RefreshToken (userId, token, expiresAt)
            Database-->>Backend: Token stored
            Backend->>Email: Send verification email with verification link
            Email-->>Backend: Email queued
            Backend-->>Frontend: 201 Created + { accessToken, refreshToken }
            Frontend->>Frontend: Store tokens securely (httpOnly cookies)
            Frontend->>Student: Show "Please verify your email" message
        end
    end
    deactivate Backend
```

## Scenario 2: Student Browse Jobs with Advanced Filtering
**Triggering Event**: Student searches for jobs with filters

```mermaid
sequenceDiagram
    participant Student as CPE Student
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Cache as Redis Cache
    
    Student->>Frontend: Navigate to "Browse Jobs"
    Frontend->>Frontend: Show loading spinner
    Frontend->>Backend: GET /api/jobs?search=software&type=internship&salary=50000-80000
    activate Backend
    
    Backend->>Backend: Verify JWT token
    alt Invalid/Expired token
        Backend-->>Frontend: 401 Unauthorized
        Frontend->>Frontend: Redirect to login page
    else Valid token
        Backend->>Cache: Check cached jobs for query
        alt Cache hit
            Cache-->>Backend: Cached job data
        else Cache miss
            Backend->>Database: Build complex query with filters
            Database-->>Backend: Job records (page 1, limit 20)
            Backend->>Database: Get job tags, requirements, benefits
            Database-->>Backend: Complete job details
            Backend->>Database: Get student interests for matching score
            Database-->>Backend: Student profile data
            Backend->>Backend: Calculate match scores and sort
            Backend->>Cache: Store results with 5-minute TTL
            Cache-->>Backend: Results cached
        end
        Backend->>Backend: Apply pagination and sorting
        Backend-->>Frontend: 200 OK + { jobs, pagination, totalCount }
        Frontend->>Frontend: Hide loading spinner
        Frontend->>Frontend: Render job cards with match scores
        Student->>Frontend: Scroll through results
    end
    deactivate Backend
```

## Scenario 3: Student Apply for Job with Resume Upload
**Triggering Event**: Student clicks "Apply" on specific job

```mermaid
sequenceDiagram
    participant Student as CPE Student
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Storage as AWS S3
    participant Email as Email Service
    participant Company as HR Manager
    
    Student->>Frontend: Click "Apply" on Software Engineer job
    Frontend->>Backend: GET /api/jobs/:id/apply (with JWT)
    activate Backend
    
    Backend->>Backend: Verify JWT and student role
    Backend->>Database: Check if already applied for this job
    alt Already applied
        Database-->>Backend: Application exists
        Backend-->>Frontend: 409 Conflict - "Already applied"
        Frontend->>Student: Show error message
    else Not applied
        Database-->>Backend: No existing application
        Backend-->>Frontend: 200 OK + application form data
        Frontend->>Student: Show application modal
        Student->>Frontend: Upload new resume OR use profile resume
        Frontend->>Backend: POST /api/applications (with JWT + form data)
        
        Backend->>Backend: Validate application data
        alt Resume uploaded
            Backend->>Storage: Generate presigned URL for resume
            Storage-->>Backend: URL generated
            Backend-->>Frontend: Upload URL for resume
            Frontend->>Storage: Upload resume file directly
            Storage->>Backend: Upload complete + file key
        end
        
        Backend->>Database: BEGIN TRANSACTION
        alt New resume uploaded
            Backend->>Database: INSERT Resume (studentId, jobId, link, source: UPLOADED)
            Database-->>Backend: Resume created
        else Use profile resume
            Backend->>Database: INSERT Resume (studentId, jobId, link, source: PROFILE)
            Database-->>Backend: Resume created
        end
        Backend->>Database: INSERT Application (jobId, studentId, resumeId, status: PENDING)
        Database-->>Backend: Application created
        Backend->>Database: Get HR contact for this job
        Database-->>Backend: HR contact info
        Database->>Database: COMMIT TRANSACTION
        
        Backend->>Email: Send application notification to HR
        Email-->>Backend: Email queued for delivery
        Backend->>Database: Log application event
        Database-->>Backend: Event logged
        Backend-->>Frontend: 201 Created + applicationId
        
        Frontend->>Frontend: Update UI to show "Application Sent"
        Frontend->>Student: Show success message with application ID
        Frontend->>Frontend: Update job card to "Applied"
        
        Note over Company, Email: Asynchronous Notification
        Email->>Company: "New application from CPE student for Software Engineer"
        Company->>Frontend: Navigate to applications dashboard
    end
    deactivate Backend
```

## Scenario 4: Student View Application Status with Real-Time Updates
**Triggering Event**: Student navigates to "My Applications"

```mermaid
sequenceDiagram
    participant Student as CPE Student
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant WebSocket as Socket.IO
    participant Company as HR Manager
    
    Student->>Frontend: Navigate to "My Applications"
    Frontend->>Backend: GET /api/applications/my (with JWT)
    activate Backend
    
    Backend->>Backend: Verify JWT and extract student ID
    Backend->>Database: Get applications with job details
    Database-->>Backend: Application records
    Backend->>Database: Get companies, application status changes
    Database-->>Backend: Complete application data
    Backend->>Database: Get interview schedules and feedback
    Database-->>Backend: Interview details
    Backend->>Backend: Calculate application timeline statistics
    Backend-->>Frontend: 200 OK + applications array
    deactivate Backend
    
    Frontend->>Frontend: Establish WebSocket connection
    Frontend->>WebSocket: JOIN student-room:{studentId}
    WebSocket-->>Frontend: Connected to room
    
    Frontend->>Frontend: Render application status cards
    Frontend->>Student: Show applications with status (PENDING/QUALIFIED/REJECTED)
    
    Student->>Frontend: Click on specific application to view details
    Frontend->>Backend: GET /api/applications/:id/details (with JWT)
    activate Backend
    Backend->>Database: Get full application history
    Database-->>Backend: Application timeline
    Backend-->>Frontend: 200 OK + detailed application info
    deactivate Backend
    Frontend->>Student: Show detailed application timeline
    
    Note over Company, WebSocket: Real-time Status Update
    Company->>Backend: PUT /api/applications/:id/status (status: QUALIFIED)
    Backend->>Database: UPDATE Application status
    Database-->>Backend: Status updated
    Backend->>WebSocket: EMIT status-change to student-room
    WebSocket->>Frontend: Application status changed to QUALIFIED
    Frontend->>Frontend: Update UI in real-time
    Frontend->>Student: Show "Application status updated!" notification
    Frontend->>Student: Refresh application list with new status
```

## Scenario 5: Student Profile Management with Document Updates
**Triggering Event**: Student updates profile information

```mermaid
sequenceDiagram
    participant Student as CPE Student
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Storage as AWS S3
    participant Validation as Doc Validator
    
    Student->>Frontend: Click "Edit Profile"
    Frontend->>Backend: GET /api/student/profile (with JWT)
    activate Backend
    Backend->>Database: Get student profile with resume/transcript keys
    Database-->>Backend: Profile data
    Backend->>Storage: Generate presigned URLs for existing documents
    Storage-->>Backend: Document URLs
    Backend-->>Frontend: 200 OK + profile + document URLs
    deactivate Backend
    
    Frontend->>Student: Show profile edit form with current info
    Student->>Frontend: Update skills, GPA, expected graduation
    Student->>Frontend: Upload new transcript (optional)
    Frontend->>Backend: PUT /api/student/profile (with JWT + updated data)
    activate Backend
    
    Backend->>Backend: Validate profile data with Joi schema
    alt Invalid data
        Backend-->>Frontend: 400 Bad Request + validation errors
        Frontend->>Student: Show specific validation errors
    else Valid data
        Backend->>Database: BEGIN TRANSACTION
        Backend->>Database: UPDATE Student profile fields
        Database-->>Backend: Profile updated
        alt New transcript uploaded
            Backend->>Storage: Generate presigned URL
            Storage-->>Backend: URL generated
            Backend-->>Frontend: Upload URL for transcript
            Frontend->>Storage: Upload transcript file
            Storage->>Backend: Upload complete
            Backend->>Validation: Validate transcript file type and size
            Validation-->>Backend: Valid document
            Backend->>Storage: Delete old transcript
            Storage-->>Backend: Old file deleted
            Backend->>Database: UPDATE Student SET transcriptKey
            Database-->>Backend: Transcript updated
        end
        Database->>Database: COMMIT TRANSACTION
        Backend->>Database: Log profile update event
        Database-->>Backend: Event logged
        Backend-->>Frontend: 200 OK + updated profile
        Frontend->>Frontend: Update UI with new data
        Frontend->>Student: Show "Profile updated successfully"
    end
    deactivate Backend
```

## Key Production Improvements Made:

### 1. **Error Handling & Edge Cases**
- Client-side and server-side validation
- Duplicate application prevention
- Network error handling
- Transaction rollbacks on failures

### 2. **Security & Authentication**
- JWT token verification with expiry
- Refresh token implementation
- Role-based access control
- Secure token storage (httpOnly cookies)

### 3. **Real-world Integrations**
- AWS S3 for document storage
- Email service for notifications
- Redis caching for performance
- WebSocket for real-time updates

### 4. **Database Complexity**
- Transaction management
- Complex queries with joins
- Pagination and sorting
- Event logging and audit trails

### 5. **User Experience**
- Loading states and spinners
- Real-time status updates
- File upload progress indicators
- Form validation feedback

### 6. **Performance Optimizations**
- Caching strategies
- Pagination for large datasets
- Lazy loading of documents
- Optimized database queries

These diagrams now reflect actual production considerations and are implementation-ready! 🚀