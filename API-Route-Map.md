## "Jobs"

**GET /api/users-jobs/jobs** - Retrieve list of Jobs

Query Params:
  - page: (Default 1) actual pagination page
  - pageSize: (Default 10) actual pagination page size






## **Languages**

**GET /api/users-jobs/languages** - Retrieve list of all languages

Response:

```json
  [
    {
      "id": "uuid language",
      "name": "language name",
    }
  ]
```

## **Skills**

**GET /api/users-jobs/skills** - Retrieve list of all skills

Response:

```json
[
    {
      "id": "uuid skill",
      "name": "skill name"
    }
 ]
```