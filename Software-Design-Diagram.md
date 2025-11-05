# Software Architecture Document - KU-Connect
**A Unified Hiring Platform for CPE/SKE KU**

**Document Version:** 1.0  
**Date:** November 5, 2025  
**Status:** Current State Analysis & Improvement Roadmap

---

## Table of Contents
1. [Executive Summary](#executive-summary)
2. [Current Architecture Overview](#current-architecture-overview)
3. [Quality Attributes Assessment](#quality-attributes-assessment)
4. [Areas for Improvement](#areas-for-improvement)
5. [Implementation Roadmap](#implementation-roadmap)
6. [Metrics & Success Criteria](#metrics--success-criteria)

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

---

## Quality Attributes Assessment

### 1. Security ⭐⭐⭐⭐☆ (High Priority)

#### ✅ **Current Strengths**
- **RBAC Fully Implemented:** All endpoints enforce role-based access control via `authMiddleware` and `roleMiddleware`
- **JWT Dual-Token System:** Access (15min) + Refresh tokens (7 days) with database storage for revocation
- **Password Security:** bcrypt hashing with 12 salt rounds
- **OAuth2.0 Integration:** Google login implemented with proper Account/Identity separation
- **User Status Control:** 4-tier status system (PENDING, APPROVED, REJECTED, SUSPENDED) blocks unauthorized access
- **Rate Limiting:** 9 specialized rate limiters deployed:
  - General API (100 req/15min)
  - Authentication (5 attempts/15min)
  - Write operations (20 req/15min)
  - Search operations (50 req/15min)
  - Admin operations (60-20 req/15min)
  - Critical admin actions (20 req/hour)
- **Input Validation:** Joi schemas on all endpoints
- **Audit Logging:** Document access logging implemented
- **Secure File Access:** Owner-based authorization with pre-signed URLs (S3)

#### ⚠️ **Gaps Identified**
- **No Helmet.js:** Missing HTTP security headers (X-Frame-Options, X-Content-Type-Options, etc.)
- **No CSRF Protection:** Cookie-based auth vulnerable to CSRF attacks
- **CORS Configuration:** Basic setup, needs tightening for production
- **SQL Injection:** Mitigated by Prisma ORM but no explicit sanitization middleware
- **File Upload Validation:** Size limits exist, but MIME type validation could be stronger
- **Secrets Management:** `.env` file used; consider AWS Secrets Manager or HashiCorp Vault for production
- **Monitoring:** No security event monitoring (e.g., Sentry, DataDog)

#### 🎯 **Target Improvements**
1. Add Helmet.js middleware for security headers
2. Implement CSRF protection (csurf or double-submit cookie pattern)
3. Tighten CORS to whitelist specific origins
4. Add express-mongo-sanitize (if moving to MongoDB) or input sanitization layer
5. Implement security logging with Winston + Sentry
6. Set up automated vulnerability scanning (npm audit, Snyk, Dependabot)
7. Add API gateway with WAF rules (production)

---

### 2. Maintainability ⭐⭐⭐⭐☆ (High Priority)

#### ✅ **Current Strengths**
- **JavaScript Standard Style:** Enforced across codebase
- **JSDoc Documentation:** Comprehensive function-level documentation
- **Modular Architecture:**
  - Clear separation: Controllers → Services → Models
  - Feature-based routing (`/admin`, `/jobs`, `/auth`, etc.)
  - Reusable middleware
- **Prisma ORM:** Type-safe database queries with migration history
- **Testing Infrastructure:**
  - Jest configured with custom reporter
  - Test helpers and mocks
  - 64+ test files across services and controllers
  - Custom rate limiter cleanup in test setup
- **Error Handling:** Centralized `errorHandler` middleware with consistent response format
- **Code Organization:**
  ```
  backend/src/
  ├── app.js (entry point)
  ├── controllers/ (request handlers)
  ├── services/ (business logic)
  ├── middlewares/ (auth, validation, rate limit)
  ├── models/ (Prisma client)
  ├── routes/ (API endpoints)
  ├── validators/ (Joi schemas)
  └── utils/ (helpers)
  ```

#### ⚠️ **Gaps Identified**
- **Test Coverage Unknown:** No coverage reports in repo; target should be 80%+
- **API Documentation:** No OpenAPI/Swagger spec (only markdown docs exist)
- **Logging:** Console.log used everywhere; no structured logging (Winston/Bunyan)
- **ADRs Missing:** No Architecture Decision Records for major choices
- **Frontend Type Safety:** TypeScript used but needs stricter config (`strict: true`)
- **Linting in CI/CD:** No automated linting pipeline visible
- **Magic Numbers/Strings:** Some hardcoded values (e.g., rate limits) should be config-driven
- **Frontend State Management:** React Query used but no global state patterns documented

#### 🎯 **Target Improvements**
1. Generate and review code coverage report (target: 80%+)
2. Implement Swagger/OpenAPI with swagger-jsdoc + swagger-ui-express
3. Replace console.log with Winston logger (structured JSON logs)
4. Create ADR documentation for major architectural decisions
5. Add ESLint + Prettier to CI/CD pipeline (GitHub Actions)
6. Create developer onboarding guide with setup scripts
7. Document frontend state management patterns
8. Extract configuration to dedicated config files (rate limits, constants)
9. Add Storybook for UI component documentation

---

### 3. Performance ⭐⭐⭐☆☆ (Medium Priority)

#### ✅ **Current Strengths**
- **React Query Caching:** Frontend caches API responses with smart invalidation
- **Efficient Queries:** Prisma ORM with proper select/include patterns
- **Connection Pooling:** Prisma handles database connection pooling
- **Pre-signed URLs:** S3 pre-signed URLs offload file downloads from server
- **Sequential Test Execution:** `maxWorkers: 1` prevents database conflicts (good for tests)
- **Frontend Optimizations:**
  - Vite for fast builds
  - React 19 with concurrent rendering
  - Custom HTTP client with request deduplication & throttling
  - Cooldown mechanism prevents API hammering

#### ⚠️ **Gaps Identified**
- **No Caching Layer:** No Redis for session storage or frequent queries
- **No Response Time Monitoring:** Goal is <200ms but no APM tools configured
- **No Database Indexes:** Prisma schema lacks explicit @@ index directives for common queries
- **No Pagination Standard:** Some endpoints missing pagination (potential N+1 issues)
- **No Query Optimization:** No EXPLAIN ANALYZE for slow queries
- **No CDN:** Static assets served directly (should use CloudFront/Cloudflare)
- **No Database Query Monitoring:** No pg_stat_statements or slow query logs
- **No Load Testing:** No baseline performance metrics under load
- **Frontend Bundle Size:** No bundle analysis or code splitting strategy documented

#### 🎯 **Target Improvements**
1. **Add Redis Caching:**
   - Session storage (replace in-memory refresh tokens)
   - Frequently accessed data (degree types, user lookups)
   - Rate limiter storage (distributed rate limiting)
2. **Implement APM:**
   - New Relic or DataDog for request tracing
   - Custom middleware to track endpoint response times
   - Dashboard for P95/P99 latency
3. **Database Optimization:**
   - Add indexes on foreign keys and frequently queried fields
   ```prisma
   @@index([userId, status]) // Example
   @@index([email]) // Already unique, but explicit
   ```
   - Implement pagination standard (limit/offset or cursor-based)
   - Use `findMany({ take: 20 })` consistently
4. **CDN Setup:**
   - CloudFront distribution for S3 assets
   - Vite build with asset hashing for cache-busting
5. **Load Testing:**
   - k6 or Apache JMeter scenarios
   - Target: 200ms P95 latency for core operations
   - 100 concurrent users baseline
6. **Frontend Performance:**
   - Run Lighthouse audits (target: 90+ performance score)
   - Implement code splitting with React.lazy()
   - Analyze bundle size with vite-bundle-visualizer
   - Lazy load routes and heavy components

---

### 4. Usability ⭐⭐⭐⭐☆ (High Priority)

#### ✅ **Current Strengths**
- **Responsive Design:** Tailwind CSS used throughout
- **Component Library:** shadcn/ui provides accessible components
- **Accessibility Features:**
  - ARIA labels and roles in registration forms
  - `aria-invalid`, `aria-describedby` for form validation
  - `aria-live` regions for status updates
  - Semantic HTML structure
- **Multi-Role Support:** Separate dashboards for STUDENT, EMPLOYER, PROFESSOR, ADMIN
- **Form Validation:** react-hook-form + zod for client-side validation
- **Toast Notifications:** sonner library for user feedback
- **Dark Mode:** next-themes integration
- **Progressive Enhancement:** Client-side routing with fallback

#### ⚠️ **Gaps Identified**
- **No Accessibility Audit:** WCAG 2.1 compliance not verified
- **No Error Boundaries:** React error boundaries not implemented
- **No Loading States:** Inconsistent loading indicators
- **No Offline Support:** No PWA features (service workers)
- **No Internationalization:** English-only (future KU alumni may prefer Thai)
- **No User Onboarding:** No first-time user guides
- **Mobile Testing:** No documented mobile testing strategy
- **No Analytics:** No user behavior tracking (Google Analytics, Mixpanel)
- **Form UX:** No autosave for long forms (job postings, student profiles)

#### 🎯 **Target Improvements**
1. **Accessibility Audit:**
   - Run axe-core automated tests
   - Manual keyboard navigation testing
   - Screen reader testing (NVDA/JAWS)
   - Target: WCAG 2.1 AA compliance
2. **Enhanced Error Handling:**
   - React Error Boundaries for graceful failures
   - Fallback UI components
   - Error logging to Sentry
3. **Loading & Feedback:**
   - Global loading indicator
   - Skeleton screens for content loading
   - Optimistic UI updates
4. **PWA Implementation:**
   - Service worker for offline support
   - App manifest for mobile "Add to Home Screen"
   - Background sync for applications
5. **User Experience:**
   - Interactive onboarding flow for new users
   - Autosave for forms (localStorage + periodic saves)
   - Keyboard shortcuts for power users
   - Contextual help tooltips
6. **Mobile Optimization:**
   - Bottom navigation for mobile
   - Touch gesture support
   - Reduced motion preferences
7. **Analytics:**
   - Google Analytics 4 or Plausible
   - Track user flows and drop-off points
   - A/B testing framework

---

## Areas for Improvement

### Critical (Weeks 1-4) 🔴

| Category | Issue | Impact | Solution |
|----------|-------|--------|----------|
| Security | No HTTP security headers | High | Add Helmet.js middleware |
| Security | CSRF vulnerability | High | Implement csurf or double-submit cookie |
| Security | No security monitoring | High | Integrate Sentry + Winston logging |
| Maintainability | No API documentation | High | Generate OpenAPI spec with swagger-jsdoc |
| Maintainability | Console logging in production | Medium | Replace with Winston structured logging |
| Performance | No caching layer | High | Deploy Redis for sessions & rate limiting |
| Usability | No error boundaries | Medium | Implement React Error Boundaries |

### High Priority (Weeks 5-8) 🟡

| Category | Issue | Impact | Solution |
|----------|-------|--------|----------|
| Performance | No response time monitoring | Medium | Integrate New Relic or DataDog APM |
| Performance | Missing database indexes | Medium | Add Prisma indexes on foreign keys |
| Performance | No pagination standard | Medium | Implement cursor-based pagination |
| Maintainability | Test coverage unknown | Medium | Generate coverage report (target 80%) |
| Usability | No accessibility audit | High | Run axe-core + manual testing |
| Security | Secrets in .env file | Medium | Move to AWS Secrets Manager (prod) |

### Medium Priority (Weeks 9-12) 🟢

| Category | Issue | Impact | Solution |
|----------|-------|--------|----------|
| Performance | No CDN | Low | Set up CloudFront distribution |
| Performance | No load testing | Low | k6 scenarios for baseline metrics |
| Usability | No PWA features | Low | Add service worker + manifest |
| Maintainability | No ADRs | Low | Document architectural decisions |
| Usability | No user onboarding | Medium | Create interactive tutorial |

### Low Priority (Weeks 13-16) 🔵

| Category | Issue | Impact | Solution |
|----------|-------|--------|----------|
| Usability | No i18n support | Low | Add react-i18next for Thai localization |
| Usability | No analytics | Low | Integrate Google Analytics 4 |
| Performance | Frontend bundle size | Low | Code splitting + bundle analysis |
| Maintainability | Frontend docs | Low | Set up Storybook for components |

---

## Implementation Roadmap

### Phase 1: Security & Foundation (Weeks 1-4)

**Goals:** Eliminate critical security vulnerabilities, establish observability

**Tasks:**
1. **Security Hardening (Week 1-2)**
   ```bash
   npm install helmet csurf express-mongo-sanitize
   ```
   - Add Helmet.js to `app.js` before routes
   - Implement CSRF protection for cookie-based auth
   - Tighten CORS configuration (whitelist specific origins)
   - Add input sanitization middleware
   - Configure security headers:
     ```javascript
     app.use(helmet({
       contentSecurityPolicy: {
         directives: {
           defaultSrc: ["'self'"],
           styleSrc: ["'self'", "'unsafe-inline'"],
           scriptSrc: ["'self'"],
           imgSrc: ["'self'", "data:", "https:"]
         }
       },
       hsts: { maxAge: 31536000, includeSubDomains: true }
     }))
     ```

2. **Logging Infrastructure (Week 2)**
   ```bash
   npm install winston winston-daily-rotate-file @sentry/node
   ```
   - Replace console.log with Winston logger
   - Configure log levels (error, warn, info, http, debug)
   - Set up daily log rotation
   - Integrate Sentry for error tracking
   - Add request logging middleware

3. **API Documentation (Week 3)**
   ```bash
   npm install swagger-jsdoc swagger-ui-express
   ```
   - Add Swagger annotations to routes/controllers
   - Generate OpenAPI 3.0 spec
   - Serve Swagger UI at `/api-docs`
   - Document authentication flow
   - Add request/response examples

4. **CI/CD Pipeline (Week 4)**
   ```yaml
   # .github/workflows/test.yml
   name: Test & Lint
   on: [push, pull_request]
   jobs:
     test:
       runs-on: ubuntu-latest
       steps:
         - uses: actions/checkout@v3
         - run: npm ci
         - run: npm run lint
         - run: npm test -- --coverage
         - uses: codecov/codecov-action@v3
   ```
   - Set up GitHub Actions for automated testing
   - Add ESLint to pipeline
   - Configure code coverage reporting
   - Add automated security scanning (npm audit)

**Deliverables:**
- ✅ Helmet.js configured with security headers
- ✅ CSRF protection enabled
- ✅ Winston logging with Sentry integration
- ✅ Swagger UI documentation live
- ✅ CI/CD pipeline running on every commit

---

### Phase 2: Performance & Reliability (Weeks 5-8)

**Goals:** Improve response times, establish monitoring, optimize database

**Tasks:**
1. **Redis Caching (Week 5)**
   ```bash
   npm install redis ioredis
   ```
   - Deploy Redis instance (AWS ElastiCache or local)
   - Migrate rate limiters to Redis store
   - Cache frequently accessed data:
     - Degree types
     - User profile lookups (5-minute TTL)
     - Job listings (1-minute TTL)
   - Implement cache invalidation on updates
   - Store refresh tokens in Redis (currently in PostgreSQL)

2. **Database Optimization (Week 6)**
   ```prisma
   // Add indexes to schema.prisma
   model User {
     @@index([email])
     @@index([role, status])
   }
   model Job {
     @@index([hrId])
     @@index([application_deadline])
   }
   model Application {
     @@index([studentId, status])
     @@index([jobId, status])
   }
   ```
   - Add indexes for foreign keys and filtered queries
   - Implement pagination on all list endpoints
   - Run EXPLAIN ANALYZE on slow queries
   - Enable Prisma query logging in development
   - Set up connection pooling parameters

3. **APM Integration (Week 7)**
   ```bash
   npm install newrelic # or @datadog/datadog-apm
   ```
   - Integrate New Relic or DataDog
   - Add custom instrumentation for critical endpoints
   - Set up dashboards for:
     - API response times (P50, P95, P99)
     - Error rates
     - Database query performance
     - External API calls (S3, OAuth)
   - Configure alerts (>200ms P95, >5% error rate)

4. **Load Testing (Week 8)**
   ```javascript
   // k6 script
   import http from 'k6/http';
   export let options = {
     stages: [
       { duration: '2m', target: 100 },
       { duration: '5m', target: 100 },
       { duration: '2m', target: 0 }
     ]
   };
   ```
   - Create k6 load testing scenarios
   - Test critical flows (login, job search, application submit)
   - Establish baseline metrics
   - Identify bottlenecks
   - Document performance requirements

**Deliverables:**
- ✅ Redis deployed for caching and sessions
- ✅ Database indexes added and tested
- ✅ APM dashboards showing <200ms P95
- ✅ Load testing reports with baseline metrics

---

### Phase 3: Code Quality & Maintainability (Weeks 9-12)

**Goals:** Increase test coverage, improve documentation, establish standards

**Tasks:**
1. **Test Coverage Improvement (Week 9-10)**
   ```bash
   npm test -- --coverage --collectCoverageFrom='src/**/*.js'
   ```
   - Generate current coverage report
   - Identify untested services/controllers
   - Write unit tests for business logic (target: 80% coverage)
   - Add integration tests for critical flows
   - Document testing strategy

2. **Frontend Testing (Week 10-11)**
   ```bash
   npm install -D vitest @testing-library/react @testing-library/user-event
   ```
   - Set up Vitest for frontend tests
   - Add component tests for critical UI
   - Test form validation logic
   - Test error states and loading states
   - Add E2E tests with Playwright (optional)

3. **Documentation (Week 11)**
   - Create Architecture Decision Records (ADRs)
     - Why Prisma over raw SQL
     - Why JWT over sessions
     - Why S3 dual provider
   - Write developer onboarding guide
   - Document deployment process
   - Create API usage examples
   - Document database schema diagrams

4. **Code Refactoring (Week 12)**
   - Extract configuration to dedicated files
   - Move hardcoded values to config
   - Standardize error messages
   - Create shared utilities
   - DRY up repeated code patterns

**Deliverables:**
- ✅ 80%+ test coverage
- ✅ Frontend tests with Vitest
- ✅ ADRs documented
- ✅ Developer onboarding guide
- ✅ Cleaner codebase with less duplication

---

### Phase 4: User Experience & Polish (Weeks 13-16)

**Goals:** Enhance usability, accessibility, and mobile experience

**Tasks:**
1. **Accessibility Audit (Week 13)**
   ```bash
   npm install -D @axe-core/react eslint-plugin-jsx-a11y
   ```
   - Run automated axe-core tests
   - Manual keyboard navigation testing
   - Screen reader testing (NVDA)
   - Fix WCAG 2.1 AA violations
   - Add accessibility ESLint rules

2. **PWA Implementation (Week 14)**
   ```bash
   npm install -D vite-plugin-pwa
   ```
   - Add service worker for offline support
   - Create app manifest
   - Implement background sync for applications
   - Add "Add to Home Screen" prompt
   - Test offline functionality

3. **User Onboarding (Week 15)**
   ```bash
   npm install react-joyride # or shepherd.js
   ```
   - Create interactive tutorial for new users
   - Add contextual help tooltips
   - Implement first-time user checklist
   - Add keyboard shortcuts guide
   - Create video tutorials for key features

4. **Mobile Optimization (Week 16)**
   - Implement bottom navigation for mobile
   - Add touch gesture support (swipe to navigate)
   - Optimize for small screens (320px+)
   - Test on real devices (iOS/Android)
   - Improve form UX on mobile (larger inputs, better keyboards)

**Deliverables:**
- ✅ WCAG 2.1 AA compliant
- ✅ PWA with offline support
- ✅ Interactive onboarding flow
- ✅ Mobile-optimized UI

---

## Metrics & Success Criteria

### Security Metrics

| Metric | Current | Target | Measurement Method |
|--------|---------|--------|-------------------|
| Security Headers | ❌ Not implemented | ✅ A+ on securityheaders.com | Mozilla Observatory |
| CSRF Protection | ❌ Not implemented | ✅ Enabled on all state-changing ops | Manual testing |
| Vulnerability Count | ⚠️ Unknown | 0 critical, <5 high | `npm audit`, Snyk |
| Rate Limiting | ✅ 9 limiters active | ✅ No changes | Functional testing |
| JWT Token Management | ✅ Dual-token system | ✅ No changes | Code review |
| OAuth Integration | ✅ Google OAuth working | ✅ No changes | Integration tests |
| Security Incidents | 0 (no monitoring) | 0 (with monitoring) | Sentry alerts |

### Maintainability Metrics

| Metric | Current | Target | Measurement Method |
|--------|---------|--------|-------------------|
| Test Coverage | ⚠️ Unknown | >80% statements | Jest coverage report |
| API Documentation | ⚠️ Markdown only | ✅ Swagger UI live | `/api-docs` endpoint |
| Linting Errors | ✅ 0 (Standard style) | ✅ 0 | ESLint in CI |
| Code Duplication | ⚠️ Unknown | <5% | jscpd analysis |
| Documentation | ⚠️ Partial (JSDoc) | ✅ Complete (ADRs + guides) | Manual review |
| Logging | ⚠️ Console only | ✅ Winston structured logs | Code review |
| Cyclomatic Complexity | ⚠️ Unknown | <10 per function | ESLint complexity rule |

### Performance Metrics

| Metric | Current | Target | Measurement Method |
|--------|---------|--------|-------------------|
| API Response Time (P95) | ⚠️ Unknown | <200ms | APM dashboard |
| API Response Time (P99) | ⚠️ Unknown | <500ms | APM dashboard |
| Error Rate | ⚠️ Unknown | <1% | APM dashboard |
| Database Query Time | ⚠️ Unknown | <50ms avg | Prisma logs + APM |
| Frontend Load Time (FCP) | ⚠️ Unknown | <1.8s | Lighthouse |
| Frontend Load Time (LCP) | ⚠️ Unknown | <2.5s | Lighthouse |
| Time to Interactive (TTI) | ⚠️ Unknown | <3.8s | Lighthouse |
| Concurrent Users Supported | ⚠️ Unknown | >100 | Load testing (k6) |
| CDN Cache Hit Rate | ❌ No CDN | >80% | CloudFront metrics |

### Usability Metrics

| Metric | Current | Target | Measurement Method |
|--------|---------|--------|-------------------|
| Lighthouse Accessibility | ⚠️ Unknown | >90 | Lighthouse audit |
| WCAG 2.1 Compliance | ⚠️ Unknown | AA | Manual audit + axe-core |
| Mobile Responsiveness | ✅ Tailwind CSS | ✅ 320px+ support | BrowserStack |
| PWA Score | ❌ 0 | >80 | Lighthouse PWA audit |
| User Onboarding Completion | ⚠️ N/A | >70% | Analytics tracking |
| Form Abandonment Rate | ⚠️ Unknown | <30% | Analytics tracking |
| Support Tickets (UX issues) | ⚠️ Unknown | <5 per week | Ticketing system |
| User Satisfaction (NPS) | ⚠️ Not measured | >50 | User surveys |

---

## Technology Recommendations

### Immediate Adoption (Phase 1-2)

| Tool/Library | Purpose | Priority | Effort |
|--------------|---------|----------|--------|
| Helmet.js | HTTP security headers | 🔴 Critical | Low |
| csurf | CSRF protection | 🔴 Critical | Low |
| Winston | Structured logging | 🔴 Critical | Medium |
| Sentry | Error monitoring | 🔴 Critical | Low |
| swagger-jsdoc | API documentation | 🔴 Critical | Medium |
| Redis | Caching & session storage | 🟡 High | Medium |
| New Relic / DataDog | APM monitoring | 🟡 High | Medium |
| k6 | Load testing | 🟡 High | Low |

### Future Consideration (Phase 3-4)

| Tool/Library | Purpose | Priority | Effort |
|--------------|---------|----------|--------|
| Vitest | Frontend testing | 🟢 Medium | Medium |
| Storybook | Component documentation | 🔵 Low | High |
| react-i18next | Internationalization | 🔵 Low | High |
| Playwright | E2E testing | 🔵 Low | High |
| Google Analytics 4 | User analytics | 🔵 Low | Low |
| react-joyride | User onboarding | 🟢 Medium | Low |
| CloudFront | CDN | 🟢 Medium | Medium |

---

## Risk Assessment

### High Risk Items

1. **Database Migration (Add Indexes)**
   - **Risk:** Downtime during index creation on large tables
   - **Mitigation:** Use `CREATE INDEX CONCURRENTLY` (PostgreSQL), test in staging first

2. **Redis Migration (Sessions)**
   - **Risk:** Session loss during transition
   - **Mitigation:** Gradual rollout, dual-write to both stores initially

3. **CSRF Protection**
   - **Risk:** Breaking existing API clients
   - **Mitigation:** Phased rollout, provide migration guide for frontend

4. **Security Header Changes**
   - **Risk:** Breaking embedded content or third-party scripts
   - **Mitigation:** Test thoroughly in staging, configure CSP report-only mode first

### Medium Risk Items

1. **Logging Migration**
   - **Risk:** Performance impact of structured logging
   - **Mitigation:** Use async logging, monitor resource usage

2. **API Documentation**
   - **Risk:** Maintaining Swagger annotations
   - **Mitigation:** Integrate into development workflow, CI checks

3. **Load Testing**
   - **Risk:** Exposing performance bottlenecks late
   - **Mitigation:** Start early, iterate on fixes

---

## Conclusion

KU-Connect has a **solid architectural foundation** with robust authentication, RBAC, comprehensive rate limiting, and a well-organized codebase. The primary gaps are in **observability, performance monitoring, and security hardening**.

### Key Takeaways

✅ **Strengths:**
- Excellent separation of concerns (MVC-like architecture)
- Comprehensive rate limiting (9 specialized limiters)
- Dual-token JWT + OAuth integration
- Accessibility features in frontend
- Type-safe database layer with Prisma

⚠️ **Critical Improvements:**
- Add Helmet.js and CSRF protection (Week 1)
- Implement structured logging with Winston + Sentry (Week 2)
- Deploy Redis for caching and sessions (Week 5)
- Set up APM monitoring with New Relic/DataDog (Week 7)
- Achieve 80%+ test coverage (Week 9-10)
- Complete accessibility audit for WCAG 2.1 AA (Week 13)

### Next Steps

1. **Week 1:** Review this document with the team
2. **Week 1:** Set up GitHub Issues/Projects for roadmap tracking
3. **Week 2:** Begin Phase 1 security hardening
4. **Weekly:** Progress review meetings
5. **Monthly:** Metrics dashboard review

---

**Document Prepared By:** AI Architecture Analyst  
**Review Status:** Pending Team Review  
**Next Review Date:** December 5, 2025

---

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
