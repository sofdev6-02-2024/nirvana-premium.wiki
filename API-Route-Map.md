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



## **Job Post Form**

**GET /api/users-jobs/jobs** - Post a new job

Interface:

```javascript
type Schedule = 'FullTime' | 'PartTime';
type Modality = 'Remote' | 'OnSite' | 'Hybrid';

interface JobFormData {
  title: string;
  specialization: string; // UUID
  salaryPerHour: number;
  schedule: Schedule;
  modality: Modality;
  location: string;
  description: string;
  skills: string[]; // Array of UUIDs
  languages: string[]; // Array of UUIDs
  attachments?: string[]; //array of string links
}
```