> This will be migrated to Postman
## Authentication
- ```GET /auth/me```: Get current user profile.
- ```GET /login```: login with email and password.
- ```GET /logout```: logout the current user.
- ```GET /auth/refresh```: Get the refresh token of current user since the token will expire in every 15 min.

## User profiles
- ```GET /profile```: Get all user profiles.
- ```GET /profile/[user ID]```: Get a more detailed user profile with the specified user ID.
- ```PATCH /profile```: Update a user profile.

## Jobs
- ```POST /job/list```: Get all jobs with filter.
- ```GET /job/[job ID]```: Get the job with that ID.
- ```GET /job/[job ID]/applyer```: Get the applicants for that job.
- ```POST /job/[job ID]```: Applying for that job.
- ```POST /job```: Creating a new job recruitment.
- ```POST /job/[job ID]/report```: Reporting the job.
- ```POST /job/[job ID]/applyer```: Accepting or rejecting an applyer.
- ```PATCH /job/[job ID]```: Update the job recruitment.
- ```DELETE /job/[job ID]```: Deleting the job.

# Job Report
- ```POST /job/report/[job ID]```: Submit report for a job by ID.
- ```GET /job/report/list```: Get all reports.
- ```DELETE /job/report/[report ID]```: Delete or Resolve report.

## Account verification and registration
- ```POST /login```: Verifying for a user logging in.
- ```POST /signup/user```: Registering a new account for an alumni user.
- ```POST /signup/enterprise```: Registering a new account for a company.

## Admin dashboard
- (To Be Added)

## Other
- ```GET /notifications```: Get the notifications for each users.
- ```GET /favorites```: Get the user's favorite job recruitment posts.

## API Document
[API Document](https://avengerdisassemble.postman.co/workspace/ae01a7ff-e1ff-43f6-8d10-4b98ef3a0e7b/request/38929855-fb2f98a5-463a-4d97-94b8-aedecf62c540)