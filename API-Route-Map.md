### 1. **Language**
- **GET /languages** - Retrieve list of languages
- **POST /languages** - Create a new language (`CreateLanguageDto`)
- **GET /languages/{id}** - Retrieve specific language details (`LanguageDto`)

### 2. **Skill**
- **GET /skills** - Retrieve list of skills
- **POST /skills** - Create a new skill (`CreateSkillDto`)
- **GET /skills/{id}** - Retrieve specific skill details (`SkillDto`)

### 3. **Role**
- **GET /roles** - Retrieve list of user roles

### 4. **User**
- **POST /users** - Create a new user (`CreateUserDto`)
- **GET /users/{id}** - Retrieve specific user details (`UserDto`)
- **PUT /users/{id}** - Update user details (`UpdateUserDto`)
- **POST /users/{id}/follow** - Follow another user (`FollowUserDto`)
- **DELETE /users/{id}/unfollow** - Unfollow a user (`UnfollowUserDto`)
- **GET /users/{id}/following** - Retrieve list of followed users
- **GET /users/{id}/followers** - Retrieve list of followers

### 5. **Developer**
- **POST /developers** - Create developer profile (`CreateDeveloperDto`)
- **GET /developers/{id}** - Retrieve specific developer profile (`DeveloperDto`)
- **PUT /developers/{id}** - Update developer profile (`UpdateDeveloperDto`)
- **GET /developers** - Retrieve list of developers

### 6. **Specialization**
- **GET /specializations** - Retrieve list of specializations
- **POST /specializations** - Create a new specialization (`CreateSpecializationDto`)

### 7. **Education**
- **POST /educations** - Add education to a developer (`CreateEducationDto`)
- **GET /educations/{id}** - Retrieve specific education details (`EducationDto`)
- **PUT /educations/{id}** - Update education (`UpdateEducationDto`)

### 8. **Experience**
- **POST /experiences** - Add experience to a developer (`CreateExperienceDto`)
- **GET /experiences/{id}** - Retrieve specific experience details (`ExperienceDto`)
- **PUT /experiences/{id}** - Update experience (`UpdateExperienceDto`)

### 9. **Developer Skills**
- **POST /developers/{developerId}/skills** - Add a skill to a developer (`DeveloperSkillDto`)
- **DELETE /developers/{developerId}/skills/{skillId}** - Remove skill from a developer

### 10. **Developer Languages**
- **POST /developers/{developerId}/languages** - Add a language to a developer (`DeveloperLanguageDto`)
- **DELETE /developers/{developerId}/languages/{languageId}** - Remove language from a developer

### 11. **Recruiter**
- **POST /recruiters** - Create recruiter profile (`CreateRecruiterDto`)
- **GET /recruiters/{id}** - Retrieve specific recruiter profile (`RecruiterDto`)
- **PUT /recruiters/{id}** - Update recruiter profile (`UpdateRecruiterDto`)
- **GET /recruiters** - Retrieve list of recruiters

### 12. **Job**
- **POST /jobs** - Create a new job (`CreateJobDto`)
- **GET /jobs/{id}** - Retrieve specific job details (`JobDto`)
- **PUT /jobs/{id}** - Update job details (`UpdateJobDto`)
- **DELETE /jobs/{id}** - Delete a job
- **GET /jobs** - Retrieve list of jobs with pagination and filters (`JobFilterDto`)

### 13. **Job Skills**
- **POST /jobs/{jobId}/skills** - Add skills to a job (`JobSkillDto`)
- **DELETE /jobs/{jobId}/skills/{skillId}** - Remove skill from a job

### 14. **Job Languages**
- **POST /jobs/{jobId}/languages** - Add languages to a job (`JobLanguageDto`)
- **DELETE /jobs/{jobId}/languages/{languageId}** - Remove language from a job

### 15. **Job Applicants**
- **POST /jobs/{jobId}/applicants** - Apply to a job (`ApplyToJobDto`)
- **GET /jobs/{jobId}/applicants** - Retrieve list of job applicants
- **PUT /jobs/{jobId}/applicants/{developerId}/status** - Update application status (`ApplicantStatusDto`)

### **Job Applications by Developer**
- **GET /developers/{developerId}/applications** - Retrieve list of jobs a developer has applied to (`DeveloperApplicationsDto`)

### 16. **Review**
- **POST /reviews** - Create a review (`CreateReviewDto`)
- **GET /reviews/{reviewerId}/{reviewedId}** - Retrieve a specific review between users
- **PUT /reviews/{reviewerId}/{reviewedId}** - Update a review (`UpdateReviewDto`)
- **DELETE /reviews/{reviewerId}/{reviewedId}** - Delete a review

### 17. **Landing Info**
- **GET /landing-info** - Retrieve landing page information
- **POST /landing-info** - Create a new landing info entry (`CreateLandingInfoDto`)
- **PUT /landing-info/{id}** - Update landing page information (`UpdateLandingInfoDto`)
- **DELETE /landing-info/{id}** - Delete landing info entry