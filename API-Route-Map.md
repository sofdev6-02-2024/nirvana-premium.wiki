## Users

### GET /api/users-jobs/users/{identityId:guid} 🔴

Auth: Default Authentication

Description: Get User by Identity Id

Route Params:
  - identityId: The Identity Id of the User (Clerk)

Difficulty: Medium

Link to Clickup: https://app.clickup.com/t/868aw4ybx

Response:
```jsonc
{
  "id": "user uuid",
  "role": "user role", // `Recruiter` | `Developer`
  "email": "user email",
  "doOnboarding": true // (bollean) true if the user already to the onboarding
  "developerId": "developer uuid" // (Opcional) possible null
  "recruiterId": "recruiter uuid" // (Opcional) possible null
}
```

### POST /api/users-jobs/users 🔴 

Auth: Open

Description: Post a new user

Difficulty: Medium

Link to Clickup: https://app.clickup.com/t/868avr4h2

Response:

```jsonc
{
  "identityId": "user identity id",
  "role": "user role", // `Recruiter` | `Developer`,
  "email": "user email"
}
```

## Recruiters

### GET /api/users-jobs/recruiters 🟢

Auth: Open

Description: Retrieve list of all Recruiters with pagination

Query Params:
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size

Difficulty: Hard

Link to Clickup: https://app.clickup.com/t/868aw7pz5

Response:

```jsonc
{
  "items": [
    {
       "id": "recruiter uuid",
       "name": "recruiter name",
       "location": "recruiter location", // string? | posible null
       "description": "recruiter description", // string? | possible null
       "profilePictureUrl": "recruiter profile picture Url", // string? | possible null
       "isVerified": true, // (boolean)
       "userId": "the user uuid",
       "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
       "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
    },
  ],
  "page": "selected page",
  "pageSize": "size of the selected page",
  "totalCount": "total number of jobs",
  "hasNextPage": true, // (boolean) | if there are a next page
  "hasPreviousPage": true // (boolean) | if there are a previous page
}
```

### GET /api/users-jobs/recruiters/{recruiterId:guid}/jobs 🔴

Auth: Open

Description: Retrieve a list of jobs of a recruiter with pagination

Route Params:
  - recruiterId: The recruiter id

Query Params:
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size

Difficulty: Hard

Link to Clickup: https://app.clickup.com/t/868aw6b21

Response:

```jsonc
{
  "items": [
    {
       "id": "job uuid",
       "title": "job title",
       "salaryPerHour": 0.00, // (double) | job salary per hour
       "schedule": "job schedule", //  `Full Time` | `Part Time`
       "modality": "job modality", // `Remote` | `On Site`
       "status": "job status", // `Open` | `In Progress` | `For Review` | `Done`
       "description": "job description", // string? | possible null
       "location": "job location", // string? | posible null
       "recruiterId": "job recruiter uuid",
       "recruiterLogo": "job recruiter url logo", // string? | posible null
       "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
       "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
    },
  ],
  "page": "selected page",
  "pageSize": "size of the selected page",
  "totalCount": "total number of jobs",
  "hasNextPage": true, // (boolean) | if there are a next page
  "hasPreviousPage": true // (boolean) | if there are a previous page
}
```

### GET /api/users-jobs/recruiters/{recruiterId:guid}/applicants/{jobId:guid} 🔴 

Auth: Recruiters

Desciption: Retrieve list of all Jobs applicants of a recruiter with pagination

Route Params:
  - recruiterId: The Id of the Recruiter
  - jobId: The Id of the job of the recruiter

Query Params:
  - status: "Published" | "Accepted" | "Rejected" | "Viewed" // (Default null) Optional
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size

Difficulty: VeryHard

Link to Clickup: https://app.clickup.com/t/868aw5xed

Response:

```jsonc
{
  "jobId": "uuid of job",
  "jobTitle": "Title of the job",
  "developers": {
    "items": [
      "developerId": "uuid of the applicant developer",
      "developerProfileUrl": "link url of the profile picture of the developer",
      "developerName": "The name of the developer",
      "developerLastName": "The last name of the developer",
      "status": "Application status", // `Published`,  `Viewed`, `Accepted`, `Rejected`
      "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
      "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
    ],
    "page": "selected page",
    "pageSize": "size of the selected page",
    "totalCount": "total number of jobs",
    "hasNextPage": true, // (boolean) | if there are a next page
    "hasPreviousPage": true // (boolean) | if there are a previous page
  },
}
```

### GET /api/users-jobs/recruiters/{recruiterId:guid}/applicants/{jobId:guid}/stats 🔴 

Auth: Recruiters

Description: Stats of the recruiter applicants in a specific job

Route Params:
  - recruiterId: The Id of the recruiter
  - jobId: The Id of the job

Difficulty: Medium

Link to clickup: https://app.clickup.com/t/868aw6dwn

Response:

```json
{
  "total": 45,
  "pending": 20,
  "accepted": 15,
  "rejected": 8,
  "viewed": 2
}
```

### POST /api/users-jobs/recruiters 🔴 

Auth: Default authentication

Description: Post a new recruiter

Difficulty: Medium

Link to clickup: https://app.clickup.com/t/868avr57k

Data:

```json
{
  "userId": "uuid of the user"
  "name": "company name",
  "location": "company location",
  "profilePicture": "link"
}
```

### PATCH /api/users-jobs/recruiters/{recruiterId:guid}/about 🔴 

Auth: Recruiters

Description: Update recruiter description

Route Params:
  - recruiterId: The Id of the recruiter

Difficulty: Easy

Link to clickup: https://app.clickup.com/t/868aw6jyf

Data:

```json
{
  "about": "Markdown About of Recruiter"
}
```

## Developers

### GET /api/users-jobs/developers/{developerId:guid}/applications 🔴 

Auth: Developers

Description: Retrieve list of all Jobs applications of a developer with pagination

Route Params:
  - developerId: The Id of the developer

Difficulty: Very Hard

Link to Clickup: https://app.clickup.com/t/868aw6pc3

Query Params:
  - status: "Published" | "Accepted" | "Rejected" | "Viewed" // (Default null) Optional
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size

Response:

```jsonc
{
  "items": [
    {
      "id": "uuid of application",
      "status": "Application status", // `Published`,  `Viewed`, `Accepted`, `Rejected`
      "jobId": "uuid of job",
      "jobTitle": "Title of the job",
      "recruiterId": "uuid of the recruiter of the job",
      "recruiterName": "Recruiter name",
      "recruiterProfileUrl": "link url of the profile picture of the recruiter",
      "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
      "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
    },
  ],
  "page": "selected page",
  "pageSize": "size of the selected page",
  "totalCount": "total number of jobs",
  "hasNextPage": true, // (boolean) | if there are a next page
  "hasPreviousPage": true // (boolean) | if there are a previous page
}
```

### GET /api/users-jobs/developers/{developerId:guid}/applications/stats 🔴 

Auth: Developers

Description: Stats of a developer by Id

Route params:
  - The Id of the develoepr

Difficulty: Medium

Link to Clickup: https://app.clickup.com/t/868aw6tcy

Response:

```json
{
  "total": 45,
  "pending": 20,
  "accepted": 15,
  "rejected": 8,
  "viewed": 2
}
```

### POST /api/users-jobs/developers 🔴 

Auth: Default authentication

Description: Post a new developer

Difficulty: Very Hard

Link to Clickup: https://app.clickup.com/t/868accurv

Data:

```jsonc
{
  "userId": "uuid of user",
  "firstName": "firstName",
  "lastName": "LastName",
  "modality": "Developer modality preferred", // `Remote`, `Hybrid`, `On Site`, 
  "yearsOfExperience": 5, // max 20
  "salaryExpected": 10.50, // (double) `salary expected per hour
  "location": "location of developer",
  "profilePicture": "developer profile picture url" // (Opcional) possible null
  "portfolioUrl": "developer portfolio url", // (Opcional) possible null
  "specializationId": "uuid specialization",
  "skills": [
    "uuid skills",
    "uuid skills",
  ],
  "spokenLanguages": [
    "uuid of language",
    "uuid of language"
  ]
}
```

### PATCH /api/users-jobs/developers/{developerId:guid}/description 🔴 

Auth: Developers

Description: Update developer description

Route Params:
  - developerId: The id of the developer

Difficulty: Medium
Link to clickup: https://app.clickup.com/t/868aw6xkd

Data:

```json
{
  "description": "Markdown CV of Developer"
}
```

## Jobs

### GET /api/users-jobs/jobs 🟢 

Auth: Open

Description: Retrieve list of all Jobs with pagination

Query Params:
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size

Difficulty: Hard

Link to Clickup: https://app.clickup.com/t/868aw7q30

Response:

```jsonc
{
  "items": [
    {
       "id": "job uuid",
       "title": "job title",
       "salaryPerHour": 0.00, // (double) | job salary per hour
       "schedule": "job schedule", //  `Full Time` | `Part Time`
       "modality": "job modality", // `Remote` | `On Site`
       "status": "job status", // `Open` | `In Progress` | `For Review` | `Done`
       "description": "job description", // string? | possible null
       "location": "job location", // string? | posible null
       "recruiterId": "job recruiter uuid",
       "recruiterLogo": "job recruiter url logo", // string? | posible null
       "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
       "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
    },
  ],
  "page": "selected page",
  "pageSize": "size of the selected page",
  "totalCount": "total number of jobs",
  "hasNextPage": true, // (boolean) | if there are a next page
  "hasPreviousPage": true // (boolean) | if there are a previous page
}
```

### GET /api/users-jobs/jobs/{jobId:guid} 🟢 

Auth: Open

Description: Retrieve a Job with Id

Route Params:
  - jobId: The id of the Job

Difficulty: Medium

Link to Clickup: https://app.clickup.com/t/868aw7qcn

Response:

```jsonc
{
  "id": "job uuid",
  "title": "job title",
  "salaryPerHour": 0.00, // (double) | job salary per hour
  "schedule": "job schedule", //  `Full Time` | `Part Time`
  "modality": "job modality", // `Remote` | `On Site`
  "status": "job status", // `Open` | `In Progress` | `For Review` | `Done`
  "description": "job description", // string? | possible null
  "location": "job location", // string? | posible null
  "recruiterId": "job recruiter uuid",
  "recruiterLogo": "job recruiter url logo", // string? | posible null
  "createdAt": "2012-04-21T18:25:43-05:00", // Created at DateTime
  "updatedAt": "2012-04-21T18:25:43-05:00" // Updated at DateTime
}
```

### POST /api/users-jobs/jobs 🔴 

Auth: Recruiter

Description: Post a new job

Difficulty: Hard

Link to Clickup: https://app.clickup.com/t/868aw7hjn

Data:

```jsonc
{
  "title": "job title",
  "salaryPerHour": 75.0, // (double),
  "schedule": "job schedule", // `Full Time` | `Part Time`
  "modality": "job modality", // `Remote` | `On Site`
  "location": "job location here", // Optional possible null,
  "description": "job description here", // Min 50 characters,
  "skills": [
    "uuid skill",
    "uuid skill"
  ],
  "languages": ["uuid language", "uuid language"],
  "recruiterId": "Recruiter Id Job",
  "specializationId": "Specialication Id Job"
}
```

### POST /api/users-jobs/jobs/{jobId}/apply 🔴 

Auth: Developer

Description: Apply to a existent job

Route Params:
  - jobId: The id of the Job

Difficulty: Normal

Link to Clickup: https://app.clickup.com/t/868aw7j4f

Data:

```json
{
    "developerId": "uuid of developer"
}
```

## Languages

### GET /api/users-jobs/languages 🔴 

Auth: Open

Description: Retrieve list of all languages

Difficulty: Easy

Link to Clickup: https://app.clickup.com/t/868aw7kya

Response:

```json
  [
    {
      "id": "uuid language",
      "name": "language name",
    }
  ]
```

## Skills

### GET /api/users-jobs/skills 🔴 

Auth: Open

Description: Retrieve list of all skills

Difficulty: Easy

Link to Clickup: https://app.clickup.com/t/868aw7m8b

Response:

```json
[
    {
      "id": "uuid skill",
      "name": "skill name"
    }
]
```

## Specializations

### GET /api/users-jobs/specializations 🔴 

Auth: Open

Description: Retrieve list of all specilizations

Difficulty: Easy

Link to Clickup: https://app.clickup.com/t/868aw7mk2

Response:

```json
[
    {
      "id": "uuid specialization",
      "name": "speclization name"
    }
]
```