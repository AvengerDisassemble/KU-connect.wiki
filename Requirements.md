# KU-Connect Functional and Non-Functional Requirements

## Functional Requirements  
1. User Access and Verification  
   1.1. Only people with a KU account can access the system.  
   1.2. Separate user groups: job seekers (students) and job hirers (HR/employers).  
   1.3. Both students and HR must verify their identities to access the platform.  

2. Job Application Eligibility  
   2.1. Faculty members cannot apply for jobs.  
   2.2. Only students from SKE and CPE (both current and graduated) can apply for jobs.  

3. Job Application Process  
   3.1. Students can submit applications through the website.  
   3.2. Applications can include transcripts and other supporting documents.  
   3.3. After submission, students receive confirmation that the application is received (no detailed progress tracking required).  

4. Employer Features  
   4.1. Employers (HR) can log in to the website.  
   4.2. Employers receive notifications when there is a new application.  
   4.3. Employers can review applications but cannot create new types of application forms.  
   4.4. Employers manage job postings but no company profile or company data is stored, only contact points.  

5. Administration  
   5.1. Administrative users can approve or disapprove user registrations.  
   5.2. Administrative users can approve or disapprove job recruitments.  

6. Spam and Security  
   6.1. The system must prevent bots and spam registrations or submissions.  

7. Platform Usability  
   7.1. The system should be easy to use.  
   7.2. A large number of users should be able to join and use the system smoothly.  

8. Additional Notes  
   8.1. The system design should allow starting with a focused, targeted group (per employer feedback).  
   8.2. Similar in concept to the Thammasat and job hunting Facebook group.  
   8.3. JobsDB can be used as a reference or starting point.  
   8.4. Monetization features are planned for later and are not part of the current scope.  

***

## Non-Functional Requirements  
1. Security  
   1.1. Ensure verified access only for KU-affiliated users.  
   1.2. Protect against bots and spam.  

2. Performance and Scalability  
   2.1. Support a large number of concurrent users easily (aim for scalability).  
   2.2. Fast notification delivery to HR when new applications arrive.  

3. Usability  
   3.1. User interface should be intuitive and simple for both students and employers.  
   3.2. Minimal friction for user registration and job application processes.  

4. Reliability  
   4.1. System should reliably confirm application submissions.  
   4.2. Ensure uptime during peak application periods.  

5. Maintainability  
   5.1. Avoid complex features such as detailed application progress tracking to reduce maintenance overhead.  
   5.2. Allow for easy addition of future features like monetization or expanded user groups.  

6. Compatibility  
   6.1. Accessible from common operating systems and browsers.  