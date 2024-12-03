# Endpoints

## Jobs

### GET /api/users-jobs/jobs/{jobId:guid}/developer/{developerId:guid} 🔴 

**Description:**

Get if the developer already apply or not to a job

**Data:**

jobId: The id of the Job
developerId: The id of the Developer

**Response:**

```json
{
  "apply": false
}
```

### PATCH /api/users-jobs/jobs/status/{jobId:guid}

**Data:**

```jsonc
{
  "developerId": "The uuid of the developer"
  "newStatus": "The new Job Status" // `Published` | `Viewed` | `Accepted` | `Rejected`
}
```

## Developer

### GET /api/users-jobs/developers/{developerId:guid} 🔴 

Get a developer by Id

**Data:**

developerId: THe id of the developer


**Response:**

```json
{

}
```

### GET /api/users-jobs/developers/

Get all developers with pagination

```json
{
  "items": [
    {
    }
  ],
  "page": "selected page",
  "pageSize": "size of the selected page",
  "totalCount": "total number of jobs",
  "hasNextPage": true,
  "hasPreviousPage": true
}
```

