# University Impact - Individual Interaction Scenarios

## Scenario 1: Student Update Employment Status
**Triggering Event**: Graduate updates profile to "Employed"

```mermaid
sequenceDiagram
    participant Graduate as CPE Graduate
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    
    Graduate->>Frontend: Click "Update Employment Status"
    Frontend->>Graduate: Show employment update form
    Graduate->>Frontend: Enter company, position, start date
    Frontend->>Backend: PUT /api/student/employment (with JWT)
    Backend->>Backend: Verify JWT and student role
    Backend->>Database: UPDATE Student SET employed = TRUE
    Database-->>Backend: Employment status updated
    Backend->>Database: INSERT employment record
    Database-->>Backend: Employment details saved
    Backend-->>Frontend: 200 OK + employment data
    Frontend->>Graduate: Employment status updated successfully
```

## Scenario 2: Student Share Success Story
**Triggering Event**: Graduate clicks "Share My Story"

```mermaid
sequenceDiagram
    participant Graduate as CPE Graduate
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    
    Graduate->>Frontend: Click "Share My Story"
    Frontend->>Graduate: Display success story form
    Graduate->>Frontend: Write career journey and experience
    Frontend->>Backend: POST /api/student/success-story (with JWT)
    Backend->>Backend: Validate story content
    Backend->>Database: INSERT SuccessStory with studentId
    Database-->>Backend: Success story created
    Backend->>Database: Update student profile with story link
    Database-->>Backend: Profile updated
    Backend-->>Frontend: 201 Created + story ID
    Frontend->>Graduate: Success story submitted for review
```

## Scenario 3: University Generate Employment Report
**Triggering Event**: Admin clicks "Generate Graduate Report"

```mermaid
sequenceDiagram
    participant Admin as University Admin
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    
    Admin->>Frontend: Click "Generate Graduate Report"
    Frontend->>Backend: GET /api/admin/graduate-report (with JWT)
    Backend->>Backend: Verify JWT and admin role
    Backend->>Database: SELECT employed graduates by department
    Database-->>Backend: Employment statistics
    Backend->>Database: Get success stories and company data
    Database-->>Backend: Complete report data
    Backend->>Backend: Generate PDF/Excel report
    Backend-->>Frontend: 200 OK + report download URL
    Frontend->>Admin: Download graduate employment report
```

## Scenario 4: University Track Institutional Metrics
**Triggering Event**: Admin views platform analytics

```mermaid
sequenceDiagram
    participant Admin as University Admin
    participant Frontend as React App
    participant Backend as API Server
    participant Database as PostgreSQL
    
    Admin->>Frontend: Navigate to "Platform Analytics"
    Frontend->>Backend: GET /api/admin/analytics (with JWT)
    Backend->>Backend: Verify JWT and admin privileges
    Backend->>Database: Get student registration trends
    Database-->>Backend: Registration data
    Backend->>Database: Get job posting and hiring statistics
    Database-->>Backend: Hiring data
    Backend->>Database: Calculate employment rate and satisfaction
    Database-->>Backend: Analytics compiled
    Backend-->>Frontend: 200 OK + analytics data
    Frontend->>Frontend: Render analytics dashboard
    Frontend->>Admin: Display institutional impact metrics
```

## Scenario 5: Partnership Development Flow
**Triggering Event**: Company requests premium partnership

```mermaid
sequenceDiagram
    participant Company as Tech Company
    participant Backend as API Server
    participant Database as PostgreSQL
    participant Admin as University Admin
    participant University as CPE/SKE Administration
    
    Company->>Backend: POST /api/partnership/request
    Backend->>Backend: Validate company partnership request
    Backend->>Database: INSERT PartnershipRequest
    Database-->>Backend: Request created
    Backend->>Admin: Send partnership request notification
    Backend-->>Company: Partnership request submitted
    Admin->>Backend: GET /api/admin/partnership-requests
    Backend->>Database: SELECT pending partnership requests
    Database-->>Backend: Requests retrieved
    Backend-->>Admin: Partnership requests list
    Admin->>Backend: PUT /api/partnerships/:id/approve
    Backend->>Database: UPDATE Partnership SET status = APPROVED
    Database-->>Backend: Partnership approved
    Backend->>University: Send new partnership notification
    Backend->>Company: Send partnership approval
    Backend-->>Admin: Partnership activated