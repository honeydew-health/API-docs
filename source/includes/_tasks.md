# Tasks

## List tasks
`GET /api/v1/tasks`

```
curl -X GET /api/v1/tasks?status=incomplete \
  -H "Authorization: Bearer abc"
```

> Example JSON Response:

```
[
  {
    "id": 123,
    "type": "SickPayException",
    "due_at": "2026-11-13",
    "status": "incomplete",
    "created_at": "2026-11-12 18:01:57",
    "updated_at": "2026-11-12 18:01:57",
    "completed_at": null,
    "absence_id": 456,
    "employee": {
      "employee_id": "EMP123",
      "first_name": "Joe",
      "surname": "Bloggs",
      "department_name": "Housekeeping BRO521"
    }
  }
]
```

### Query Parameters

Name | Type | Description
--------- | ------- | -----------
type | string | Filter by task type. Valid values: `ReturnToWorkInterview`, `ReviewMeeting`, `ScheduleReviewMeeting`, `OhReferral`, `OutboundCall`, `UpdateSickPay`, `SickPayException`
status | string | Filter by task status. Valid values: `incomplete`, `complete`, `expired`
due_from | date | Tasks due on or after this date. Must be YYYY-MM-DD format.
due_to | date | Tasks due on or before this date. Must be YYYY-MM-DD format.

<aside class="notice notice-info">
  All query parameters are optional. If no filters are provided, all tasks for the company are returned.
</aside>

### Response Fields

Name | Type | Description
--------- | ------- | -----------
id | integer | Unique task identifier
type | string | The task type (class name)
due_at | date | The date the task is due
status | string | Current status: `incomplete`, `complete`, or `expired`
created_at | datetime | When the task was created
updated_at | datetime | When the task was last updated
completed_at | datetime | When the task was completed (null if incomplete or expired)
absence_id | integer | The associated absence ID
employee | object | The employee associated with the task

### Employee Object

Name | Type | Description
--------- | ------- | -----------
employee_id | string | The employee's ID (not the internal database ID)
first_name | string | Employee's first name
surname | string | Employee's surname
department_name | string | Name of the employee's current department
