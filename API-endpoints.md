> This is the initial design without including the JSON output or input yet. 
## User profiles
- ```GET /profiles```: Get all user profiles.
- ```GET /profile/[user ID]```: Get a more detailed user profile with the specified user ID.
- ```POST /profile```: Create a user profile.
- ```PATCH /profile```: Update a user profile.
## Jobs
- ```GET /jobs```: Get all jobs.
- ```GET /job/search/[query]```: Search for the job with a query.
- ```GET /job/[job ID]```: Get the job with that ID.
- ```GET /job/[job ID]/applyer```: Get the job with that ID.
- ```POST /job/[job ID]```: Applying for that job.
- ```POST /job```: Creating a new job recruitment.
- ```POST /job/[job ID]/report```: Reporting the job.
- ```POST /job/[job ID]/applyer```: Accepting or rejecting an applyer.
- ```PATCH /job/[job ID]```: Update the job recruitment.
### Account verification and registration
- ```POST /login```: Verifying for a user logging in.
- ```POST /signup/user```: Registering a new account for an alumni user.
- ```POST /signup/enterprise```: Registering a new account for a company.
## Other
- ```GET /notifications```: Get the notifications for each users.
- ```GET /favorites```: Get the user's favorite job recruitment posts.