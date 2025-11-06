# Software Architecture Document - KU-Connect
**A Unified Hiring Platform for CPE/SKE KU**

**Document Version:** 1.0  
**Date:** November 5, 2025  
**Status:** Current State Analysis & Improvement Roadmap

---

## Executive Summary

KU-Connect is a full-stack web application connecting students, employers, professors, and administrators within the Kasetsart University Computer Engineering and Software Engineering ecosystem. This document evaluates the current architecture against four priority quality attributes (Security, Maintainability, Performance, and Usability), identifies gaps, and proposes concrete improvements.

### Technology Stack
- **Frontend:** React 19.1.1, TypeScript 5.8.3, Vite 7.1.2, Tailwind CSS 4.1.12, React Query 5.90.2
- **Backend:** Node.js 18+, Express.js 5.1.0, Prisma 6.16.3, SQLite (test) / PostgreSQL (prod)
- **Authentication:** JWT 9.0.2, Passport.js 0.7.0, bcrypt 6.0.0
- **File Storage:** AWS S3 + Local (dual provider support)
- **Testing:** Jest 30.2.0, Supertest 7.1.4

---

## Current Architecture Overview

### System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                    Frontend (React)                     │
│  • React Router for SPA navigation                      │
│  • React Query for state management & caching           │
│  • shadcn/ui components for accessibility               │
│  • Tailwind CSS for responsive design                   │
└────────────────────┬────────────────────────────────────┘
                     │ HTTPS/REST API
┌────────────────────▼────────────────────────────────────┐
│                 Backend (Express.js)                    │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Middleware Layer                       │   │
│  │  • CORS                                          │   │
│  │  • express-rate-limit (9 rate limiters)          │   │
│  │  • JWT Authentication                            │   │
│  │  • RBAC (Role-Based Access Control)              │   │ 
│  │  • Joi Validation                                │   │
│  │  • Error Handler (centralized)                   │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Application Layer                      │   │
│  │  • Controllers (request handling)                │   │
│  │  • Services (business logic)                     │   │
│  │  • Validators (Joi schemas)                      │   │
│  └──────────────────────────────────────────────────┘   │
│                                                         │
│  ┌──────────────────────────────────────────────────┐   │
│  │           Data Layer                             │   │
│  │  • Prisma ORM                                    │   │
│  │  • Models (12+ entities)                         │   │
│  │  • Migration system                              │   │
│  └──────────────────────────────────────────────────┘   │
└────────────────────┬────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────┐
│                PostgreSQL Database                      │
│  • Users & Authentication (JWT refresh tokens)          │
│  • Job Postings & Applications                          │
│  • Announcements & Notifications                        │
│  • Student Profiles & Resumes                           │
│  • HR/Employer & Professor data                         │
└─────────────────────────────────────────────────────────┘
```

### Database Schema Highlights
- **12+ Models:** User, Student, HR, Professor, Admin, Job, Application, Resume, Announcement, Notification, RefreshToken, Account (OAuth)
- **4 User Roles:** STUDENT, PROFESSOR, EMPLOYER, ADMIN
- **User Statuses:** PENDING, APPROVED, REJECTED, SUSPENDED
- **Security:** Password hashing (bcrypt), JWT dual-token system, OAuth2.0 (Google)

### API Architecture
- **RESTful Design:** `/api/*` prefix for all endpoints
- **Modular Routes:** Separated by feature (auth, jobs, admin, profile, documents)
- **Authentication Flow:** Access tokens (15min) + Refresh tokens (7 days)
- **File Uploads:** Multer + AWS S3 / Local storage with pre-signed URLs


## Appendix A: Current Security Configuration

```javascript
// backend/src/app.js (current state)
const cors = require('cors')
app.use(cors({
  origin: process.env.FRONTEND_URL || 'http://localhost:3000',
  credentials: true
}))

// Rate limiters applied:
// - generalLimiter (100 req/15min)
// - authLimiter (5 req/15min for login/register)
// - writeLimiter (20 req/15min for POST/PATCH/DELETE)
// - strictLimiter (30 req/15min for expensive queries)
// - searchLimiter (50 req/15min)
// - adminReadLimiter (60 req/15min per user)
// - adminWriteLimiter (30 req/15min per admin)
// - adminCriticalLimiter (20 req/hour per admin)
// - adminAnnouncementLimiter (10 req/hour per admin)
```

## Appendix B: Database Schema Summary

**Total Models:** 19
- **Core:** User, RefreshToken, Account
- **Roles:** Student, Professor, HR, Admin
- **Jobs:** Job, Application, Resume, Tag, Requirement, Qualification, Responsibility, Benefit
- **Social:** Announcement, Notification, JobReport
- **Academic:** DegreeType, StudentInterest

**Relationships:**
- User → Student/Professor/HR/Admin (1:1)
- User → RefreshToken (1:N)
- HR → Job (1:N)
- Student → Application (1:N)
- Job → Application (1:N)
- Announcement → Notification (1:N)

**Enums:** Role, Industry, CompanySize, ResumeSource, ApplicationStatus, UserStatus, AnnouncementAudience, NotificationPriority

## Appendix C: API Endpoints Overview

**Total Routes:** 50+ endpoints across:
- `/api/auth` - Authentication (login, register, refresh, logout, OAuth)
- `/api/user-profile` - User profile management
- `/api/profile` - Profile updates (avatar, documents)
- `/api/jobs` - Job postings (CRUD, search, applications)
- `/api/admin` - Admin operations (user management, announcements, dashboard)
- `/api/documents` - Document downloads (resumes, transcripts, verification docs)
- `/api/degree` - Degree type management

**Authentication:** JWT access token (15min) + refresh token (7 days)  
**Authorization:** RBAC via middleware (authMiddleware + roleMiddleware)
