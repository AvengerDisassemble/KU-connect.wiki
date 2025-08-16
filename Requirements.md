# KU-Connect Functional and Non-Functional Requirements

## Functional Requirements

1. **User Access and Verification**  
    - Only people with a KU account can access the system.  
    - Separate user groups: job seekers (students) and job hirers (HR/employers).  
    - Both students and HR must verify their identities to access the platform.

2. **Job Application Eligibility**  
    - Faculty members cannot apply for jobs.  
    - Only students from SKE and CPE (both current and graduated) can apply for jobs.

3. **Job Application Process**  
    - Students can submit applications through the website.  
    - Applications can include transcripts and other supporting documents.  
    - After submission, students receive confirmation that the application is received (no detailed progress tracking required).

4. **Employer Features**  
    - Employers (HR) can log in to the website.  
    - Employers receive notifications when there is a new application.  
    - Employers can review applications but cannot create new types of application forms.  
    - Employers manage job postings but no company profile or company data is stored, only contact points.

5. **Administration**  
    - Administrative users can approve or disapprove user registrations.  
    - Administrative users can approve or disapprove job recruitments.

6. **Spam and Security**  
    - The system must prevent bots and spam registrations or submissions.

7. **Platform Usability**  
    - The system should be easy to use.  
    - A large number of users should be able to join and use the system smoothly.

8. **Additional Notes**  
    - The system design should allow starting with a focused, targeted group (per employer feedback).  
    - Similar in concept to the Thammasat and job hunting Facebook group.  
    - JobsDB can be used as a reference or starting point.  
    - Monetization features are planned for later and are not part of the current scope.

---

## Non-Functional Requirements

1. **Security**  
    - Ensure verified access only for KU-affiliated users.  
    - Protect against bots and spam.

2. **Performance and Scalability**  
    - Support a large number of concurrent users easily (aim for scalability).  
    - Fast notification delivery to HR when new applications arrive.

3. **Usability**  
    - User interface should be intuitive and simple for both students and employers.  
    - Minimal friction for user registration and job application processes.

4. **Reliability**  
    - System should reliably confirm application submissions.  
    - Ensure uptime during peak application periods.

5. **Maintainability**  
    - Avoid complex features such as detailed application progress tracking to reduce maintenance overhead.  
    - Allow for easy addition of future features like monetization or expanded user groups.

6. **Compatibility**  
    - Accessible from common operating systems and browsers.

