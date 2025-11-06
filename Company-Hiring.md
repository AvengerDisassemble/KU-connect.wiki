# Company Talent Acquisition - Production-Ready Sequence Diagrams

## Scenario 1: Company Registration with Verification Process
**Triggering Event**: HR Manager clicks "Register as Employer"

```mermaid
sequenceDiagram
    participant HR as HR Manager
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant S3 as AWS S3
    participant Email as SendGrid
    participant Admin as University Admin
    participant OCR as Document Scanner
    
    HR->>Frontend: Click "Register as Employer"
    Frontend->>Frontend: Generate CSRF token
    Frontend->>HR: Display comprehensive registration form
    HR->>Frontend: Fill company details + upload verification documents
    Frontend->>Frontend: Client-side validation (file types, sizes)
    Frontend->>Backend: GET /api/documents/presigned-url?fileType=pdf
    Backend->>S3: Generate presigned PUT URL
    S3-->>Backend: Presigned URL created
    Backend-->>Frontend: 200 OK + uploadUrl + fileKey
    Frontend->>S3: PUT business-license.pdf (direct upload)
    S3-->>Frontend: 200 OK + fileKey stored
    Frontend->>Backend: POST /api/auth/register-employer (with CSRF)
    
    Backend->>Backend: Validate CSRF token
    Backend->>Backend: Rate limiting check (max 3 registrations/day)
    Backend->>Backend: Validate company data with Joi schema
    Backend->>Backend: Hash password (bcrypt, salt rounds: 12)
    Backend->>Database: BEGIN TRANSACTION
    Backend->>Database: INSERT User (email, hashed_password, role: EMPLOYER, verified: FALSE)
    Database-->>Backend: User created with ID
    Backend->>Database: INSERT HR (userId, companyName, industry, companySize, verificationDocKey)
    Database-->>Backend: HR profile created
    Backend->>Database: COMMIT TRANSACTION
    
    Backend->>OCR: Queue document verification job
    OCR->>OCR: Extract company registration details
    OCR->>OCR: Validate business license authenticity
    OCR->>Database: Store verification results
    Database-->>OCR: Verification saved
    
    Backend->>Backend: Generate JWT access_token (15 min expiry)
    Backend->>Backend: Generate refresh_token (7 days expiry)
    Backend->>Database: INSERT RefreshToken (userId, token, expiresAt)
    Database-->>Backend: Token stored
    
    Backend->>Admin: Queue employer verification request
    Backend->>Email: Send registration confirmation
    Email->>HR: "Registration received - pending verification"
    Backend-->>Frontend: 201 Created + access_token + refresh_token
    Frontend->>Frontend: Store tokens in httpOnly cookies
    Frontend->>HR: Show "Verification in progress" dashboard
    
    Note over Admin, Database: Manual Verification Process
    Admin->>Frontend: Navigate to "Pending Verifications"
    Frontend->>Backend: GET /api/admin/pending-employers (with JWT)
    Backend->>Database: SELECT HR WHERE verified = FALSE
    Database-->>Backend: Pending employers list
    Backend-->>Frontend: 200 OK + verification queue
    Frontend->>Admin: Display employer verification dashboard
    Admin->>Frontend: Review company documents and details
    Admin->>Frontend: Click "Approve" for verified company
    Frontend->>Backend: PUT /api/admin/employers/:id/verify (status: APPROVED)
    Backend->>Database: UPDATE HR SET verified = TRUE
    Database-->>Backend: Company verified
    Backend->>Email: Send approval notification
    Email->>HR: "Your company is now verified on KU-Connect!"
    Backend->>HR: Send real-time verification update
```

## Scenario 2: Company Job Posting with Smart Matching
**Triggering Event**: HR Manager creates new job posting

```mermaid
sequenceDiagram
    participant HR as HR Manager
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant ML as Matching Service
    participant Cache as Redis
    participant Email as SendGrid
    participant Students as Matching Students
    
    HR->>Frontend: Click "Post New Job"
    Frontend->>Backend: GET /api/jobs/create (with JWT)
    Backend->>Backend: Verify JWT and company verification status
    Backend->>Database: Get company profile for pre-fill
    Database-->>Backend: Company details retrieved
    Backend->>Database: Get job templates and common requirements
    Database-->>Backend: Templates retrieved
    Backend-->>Frontend: 200 OK + job creation form + templates
    Frontend->>HR: Display comprehensive job posting form
    HR->>Frontend: Fill job details, requirements, benefits, salary range
    Frontend->>Frontend: Real-time validation and character counts
    HR->>Frontend: Click "Preview Job Posting"
    Frontend->>Frontend: Render job preview with company branding
    HR->>Frontend: Click "Post Job" (publish immediately)
    Frontend->>Backend: POST /api/jobs (with JWT + jobData)
    
    Backend->>Backend: Verify JWT and company verification
    Backend->>Backend: Validate job posting data
    Backend->>Backend: Check company posting limits (based on subscription)
    Database->>Database: Check remaining job postings
    Database-->>Backend: Posting limit verified
    Backend->>Database: BEGIN TRANSACTION
    Backend->>Database: INSERT Job (title, description, salaryRange, deadline, etc.)
    Database-->>Backend: Job created with unique ID
    Backend->>Database: INSERT multiple Requirements (from jobData.requirements)
    Database-->>Backend: Requirements saved
    Backend->>Database: INSERT multiple Qualifications
    Database-->>Backend: Qualifications saved
    Backend->>Database: INSERT multiple Responsibilities
    Database-->>Backend: Responsibilities saved
    Backend->>Database: INSERT multiple Benefits
    Database-->>Backend: Benefits saved
    Backend->>Database: INSERT JobTags (jobId, tagId) from selected tags
    Database-->>Backend: Tags associated
    Backend->>Database: COMMIT TRANSACTION
    
    Backend->>ML: Trigger smart matching algorithm
    ML->>Database: Get student profiles with skills and interests
    Database-->>ML: Student candidate pool
    ML->>ML: Calculate match scores based on job requirements vs student profiles
    ML->>ML: Apply NLP to job description for skill extraction
    ML->>ML: Filter by graduation year, location preferences, availability
    ML->>Cache: Store top 50 matching candidates with scores
    Cache-->>ML: Match results cached
    ML-->>Backend: Matching completed with candidate pool
    
    Backend->>Cache: Store job posting in search cache
    Backend->>Database: Log job posting event
    Database-->>Backend: Event logged
    Backend->>Email: Queue targeted notifications to matching students
    Email->>Students: "New job matching your skills is now available!"
    
    Backend-->>Frontend: 201 Created + job posting data + match statistics
    Frontend->>HR: Show job posted successfully + "X students matched"
    Frontend->>HR: Display top matching candidates preview
    
    Note over Students, Cache: Real-time Job Matching Updates
    Students->>Frontend: Receive real-time job match notifications
    Frontend->>Cache: Get personalized job recommendations
    Cache-->>Frontend: Matching jobs for student
    Frontend->>Students: Show "New job matches your profile!" notification
```

## Scenario 3: Company Application Review with AI Assistance
**Triggering Event**: HR Manager reviews applications for specific job

```mermaid
sequenceDiagram
    participant HR as HR Manager
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant AI as AI Assistant
    participant S3 as AWS S3
    participant Analytics as Analytics Service
    
    HR->>Frontend: Navigate to "My Jobs" → "View Applications" for Software Engineer
    Frontend->>Backend: GET /api/jobs/:jobId/applications (with JWT)
    activate Backend
    
    Backend->>Backend: Verify JWT and job ownership
    Backend->>Database: Get application count and basic stats
    Database-->>Backend: Application statistics
    Backend-->>Frontend: 200 OK + application overview + pagination
    deactivate Backend
    
    Frontend->>HR: Display application dashboard with filters
    HR->>Frontend: Apply filters: "GPA > 3.5", "Has Experience", "Available Immediately"
    Frontend->>Backend: GET /api/applications/search?jobId=123&gpa=3.5&experience=true&available=true
    activate Backend
    
    Backend->>Database: Build complex filtered query
    Backend->>Database: SELECT applications JOIN students JOIN users WHERE filters
    Database-->>Backend: Filtered application list (25 records)
    Backend->>Database: Get resume keys and student profiles
    Database-->>Backend: Complete applicant data
    Backend->>AI: Request resume analysis for filtered applicants
    AI->>AI: Extract key skills and experience from resumes
    AI->>AI: Calculate skill match scores for job requirements
    AI->>AI: Identify red flags and notable achievements
    AI-->>Backend: AI analysis complete
    Backend->>Cache: Store filtered results with AI insights
    Cache-->>Backend: Results cached
    Backend-->>Frontend: 200 OK + filtered applications + AI insights
    deactivate Backend
    
    Frontend->>HR: Display applications with AI match scores and insights
    HR->>Frontend: Click "View Details" on top candidate (Alice Chen)
    Frontend->>Backend: GET /api/applications/:applicationId/full-profile (with JWT)
    activate Backend
    
    Backend->>Database: Get complete student profile
    Database-->>Backend: Student academic and career data
    Backend->>Database: Get application history and status changes
    Database-->>Backend: Application timeline
    Backend->>S3: Generate presigned URLs for resume and transcript
    S3-->>Backend: Document URLs created
    Backend->>AI: Request detailed candidate analysis
    AI->>AI: Deep analysis of resume and transcript
    AI->>AI: Compare skills against job requirements
    AI->>AI: Generate interview questions based on profile
    AI-->>Backend: Detailed candidate analysis
    Backend-->>Frontend: 200 OK + complete profile + document URLs + AI analysis
    deactivate Backend
    
    Frontend->>HR: Display comprehensive candidate profile
    Frontend->>HR: Show AI-generated interview suggestions
    HR->>Frontend: Click "Move to Interview" for Alice Chen
    Frontend->>Backend: PUT /api/applications/:applicationId/status (status: INTERVIEW_SCHEDULED)
    activate Backend
    
    Backend->>Database: BEGIN TRANSACTION
    Backend->>Database: UPDATE Application SET status = 'INTERVIEW_SCHEDULED'
    Database-->>Backend: Status updated
    Backend->>Database: INSERT ApplicationStatusHistory
    Database-->>Backend: Status change logged
    Backend->>Database: COMMIT TRANSACTION
    
    Backend->>Analytics: Track application status change
    Analytics->>Analytics: Update hiring funnel metrics
    Backend->>Email: Queue interview invitation to student
    Email->>Student: "Interview invitation for Software Engineer position!"
    Backend->>Database: Log interview scheduling event
    Database-->>Backend: Event logged
    Backend-->>Frontend: 200 OK + updated application
    deactivate Backend
    
    Frontend->>HR: Update UI - Alice moved to "Interview" stage
    Frontend->>HR: Show suggested interview times from AI analysis
    HR->>Frontend: Schedule interview with calendar integration
```

## Scenario 4: Company Bulk Operations and Analytics
**Triggering Event**: HR Manager performs bulk actions on multiple applications

```mermaid
sequenceDiagram
    participant HR as HR Manager
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Queue as Job Queue
    participant Email as SendGrid
    participant Analytics as Analytics Service
    participant Excel as Report Generator
    
    HR->>Frontend: Navigate to "Application Management"
    Frontend->>Backend: GET /api/applications/bulk-operations (with JWT)
    activate Backend
    Backend->>Backend: Verify JWT and company permissions
    Backend->>Database: Get application statistics by job and status
    Database-->>Backend: Application metrics
    Backend->>Database: Get recent application trends
    Database-->>Backend: Trend data
    Backend-->>Frontend: 200 OK + bulk operation dashboard
    deactivate Backend
    
    Frontend->>HR: Display application overview with filtering options
    HR->>Frontend: Select multiple applications: "Select All PENDING for Software Engineer"
    Frontend->>Backend: POST /api/applications/bulk-reject (with JWT + applicationIds)
    activate Backend
    
    Backend->>Backend: Validate bulk operation limits (max 100 at once)
    Backend->>Backend: Verify application ownership
    Backend->>Database: BEGIN TRANSACTION
    loop Each application
        Backend->>Database: UPDATE Application SET status = 'REJECTED'
        Backend->>Database: INSERT ApplicationStatusHistory
        Backend->>Database: INSERT rejection reason
    end
    Database->>Database: COMMIT TRANSACTION
    
    Backend->>Queue: Bulk email notification job
    Queue->>Queue: Process email queue in batches
    loop Each rejected candidate
        Queue->>Email: Send rejection notification
        Email->>Student: "Update on your application status"
    end
    
    Backend->>Analytics: Log bulk rejection event
    Analytics->>Analytics: Update hiring funnel metrics
    Analytics->>Analytics: Calculate average response time
    Backend->>Database: Log bulk operation event
    Database-->>Backend: Event logged with metadata
    Backend-->>Frontend: 200 OK + operation summary
    deactivate Backend
    
    Frontend->>HR: Show "50 applications rejected successfully"
    
    Note over HR, Excel: Export Application Analytics
    HR->>Frontend: Click "Export Application Report"
    Frontend->>Backend: GET /api/analytics/exports/applications?dateRange=30days&format=excel
    activate Backend
    
    Backend->>Database: Query application data with complex aggregations
    Database-->>Backend: Raw application data
    Backend->>Analytics: Generate comprehensive analytics
    Analytics->>Analytics: Calculate conversion rates
    Analytics->>Analytics: Generate source channel analysis
    Analytics->>Analytics: Create time-based trend analysis
    Analytics-->>Backend: Complete analytics dataset
    Backend->>Excel: Generate Excel report with charts
    Excel-->>Backend: Excel file created
    Backend->>S3: Upload report to secure storage
    S3-->>Backend: Report stored
    Backend->>Database: Save export record
    Database-->>Backend: Export logged
    Backend-->>Frontend: 200 OK + download link
    deactivate Backend
    
    Frontend->>HR: Show "Report ready for download"
    HR->>Frontend: Click download link
    Frontend->>S3: Download generated Excel report
    S3-->>Frontend: File download
    Frontend->>HR: Open comprehensive application analytics report
```

## Scenario 5: Company Subscription and Partnership Management
**Triggering Event**: Company HR manages subscription and partnership details

```mermaid
sequenceDiagram
    participant HR as HR Manager
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Billing as Stripe
    participant Admin as University Admin
    participant Analytics as Analytics Service
    participant University as KU Partnership Office
    
    HR->>Frontend: Navigate to "Account & Billing"
    Frontend->>Backend: GET /api/company/subscription (with JWT)
    activate Backend
    Backend->>Database: Get current subscription details
    Database-->>Backend: Subscription data
    Backend->>Database: Get usage statistics and limits
    Database-->>Backend: Usage metrics
    Backend->>Billing: Get billing information from Stripe
    Billing-->>Backend: Billing details
    Backend-->>Frontend: 200 OK + subscription overview
    deactivate Backend
    
    Frontend->>HR: Display subscription status and available plans
    HR->>Frontend: Click "Upgrade to Premium Partnership"
    Frontend->>Backend: GET /api/company/subscription/plans
    Backend-->>Frontend: 200 OK + available partnership plans
    Frontend->>HR: Show premium partnership benefits and pricing
    HR->>Frontend: Click "Subscribe to Premium"
    Frontend->>Backend: POST /api/company/subscription/upgrade (with JWT)
    activate Backend
    
    Backend->>Backend: Validate upgrade request
    Backend->>Database: Check existing subscription status
    Database-->>Backend: Current subscription verified
    Backend->>Billing: Create Stripe checkout session
    Billing-->>Backend: Checkout session created
    Backend->>Database: INSERT SubscriptionChange (status: PENDING_PAYMENT)
    Database-->>Backend: Change recorded
    Backend-->>Frontend: 200 OK + checkout session URL
    deactivate Backend
    
    Frontend->>Frontend: Redirect to Stripe checkout
    HR->>Billing: Complete payment process
    Billing->>Billing: Process payment successfully
    Billing->>Backend: Webhook: payment_intent.succeeded
    Backend->>Backend: Verify webhook signature
    Backend->>Database: BEGIN TRANSACTION
    Backend->>Database: UPDATE Company SET partnershipLevel = 'PREMIUM'
    Database-->>Backend: Partnership upgraded
    Backend->>Database: UPDATE Subscription SET status = 'ACTIVE', expiresAt
    Database-->>Backend: Subscription updated
    Backend->>Database: UPDATE SubscriptionChange SET status = 'COMPLETED'
    Database-->>Backend: Change completed
    Database->>Database: COMMIT TRANSACTION
    
    Backend->>Analytics: Track subscription upgrade
    Backend->>Admin: Queue partnership upgrade notification
    Backend->>Email: Send upgrade confirmation
    Email->>HR: "Welcome to Premium Partnership!"
    
    Note over University, Admin: University Partnership Process
    Admin->>Frontend: Navigate to "Premium Partners"
    Frontend->>Backend: GET /api/admin/premium-partners (with JWT)
    Backend->>Database: Get all premium partner companies
    Database-->>Backend: Premium partners list
    Backend-->>Frontend: 200 OK + partners list
    Frontend->>Admin: Display premium partnership dashboard
    Admin->>Frontend: Click "Schedule Partnership Meeting" for new premium partner
    Frontend->>Backend: POST /api/admin/partnership-meeting (with JWT)
    Backend->>Database: INSERT PartnershipMeeting
    Database-->>Backend: Meeting scheduled
    Backend->>Email: Send meeting invitation to HR and university contact
    Email->>HR: "Partnership strategy meeting scheduled"
    Email->>University: "New premium partner onboarding meeting"
    Backend-->>Frontend: 201 Created + meeting details
    
    Note over HR, Analytics: Premium Benefits Activation
    HR->>Frontend: Navigate to "Premium Features"
    Frontend->>Backend: GET /api/company/premium-features (with JWT)
    Backend->>Database: Get available premium features
    Database-->>Backend: Feature list
    Backend-->>Frontend: 200 OK + premium features
    Frontend->>HR: Display enhanced features: unlimited job postings, priority support, campus recruiting events
    HR->>Frontend: Click "Request Campus Recruiting Event"
    Frontend->>Backend: POST /api/company/campus-event-request (with JWT)
    Backend->>Database: INSERT CampusEventRequest
    Database-->>Backend: Event request saved
    Backend->>University: Notify university career services
    Backend-->>Frontend: 201 Created + request ID
    Frontend->>HR: Show "Campus event request submitted"
```

## Key Production Enhancements Made:

### 1. **Security & Compliance**
- CSRF token validation
- Rate limiting and abuse prevention
- Document verification with OCR scanning
- University admin approval workflow
- Secure document storage with AWS S3

### 2. **Advanced Features**
- AI-powered resume analysis and matching
- Smart job candidate recommendations
- Bulk operations with queue processing
- Real-time notifications and WebSocket updates
- Advanced analytics and reporting

### 3. **Business Logic**
- Subscription and partnership management
- Billing integration with Stripe
- Usage limits and tiered features
- Campus recruiting coordination
- Company verification workflow

### 4. **Performance & Scalability**
- Redis caching for job matching
- Asynchronous email queue processing
- Background job processing for heavy tasks
- Pagination and filtered search
- Database transaction management

### 5. **User Experience**
- Real-time status updates
- Comprehensive dashboards
- Bulk action capabilities
- Export functionality
- Calendar integration for scheduling

### 6. **Enterprise Features**
- Multi-level approval workflows
- Audit trails and event logging
- Advanced filtering and search
- Custom reporting and analytics
- Integration with external services (Stripe, S3, OCR)
