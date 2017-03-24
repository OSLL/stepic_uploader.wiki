# Overview
This wiki describes POST parameters to work with stepic REST API.

## Adding module:
POST to https://stepik.org/api/sections
```
{
  "section": {
    "begin_date": null,
    "begin_date_source": null,
    "end_date": null,
    "end_date_source": null,
    "grading_policy": null,
    "grading_policy_source": null,
    "hard_deadline": null,
    "hard_deadline_source": null,
    "soft_deadline": null,
    "soft_deadline_source": null,
    "has_progress": false,
    "progress_id": null,
    "discounting_policy": "no_discount",
    "position": 1,
    "required_percent": 100,
    "slug": null,
    "title": null,
    "description": null,
    "is_exam": false,
    "has_proctor_session": false,
    "is_requirement_satisfied": false,
    "exam_duration_minutes": 120,
    "progress": null,
    "course": null,
    "proctor_session": null,
    "required_section": null,
    "exam_session": null
  }
}
```
Date is in iso 8601 format

## Adding lesson:
POST to https://stepik.org/api/lessons
```
{
  "lesson": {
    "has_progress": false,
    "progress_id": null,
    "abuse_count": null,
    "epic_count": null,
    "cover_url": null,
    "create_date": null,
    "dependencies_ids": [],
    "followers_ids": [],
    "is_comments_enabled": true,
    "is_featured": false,
    "is_public": false,
    "language": "en",
    "passed_by": null,
    "position": null,
    "reply_count": null,
    "slug": null,
    "time_to_complete": null,
    "title": "dsad",
    "update_date": null,
    "viewed_by": null,
    "progress": null,
    "vote": null,
    "subscriptions": [],
    "dependencies": [],
    "followers": [],
    "owner": null,
    "playlists": [],
    "tags": [],
    "required_tags": []
  }
}
```
POST to https://stepik.org/api/step-sources
```
{
  "stepSource": {
    "reason_of_failure": null,
    "instruction_id": null,
    "has_instruction": false,
    "cost": 0,
    "is_solutions_unlocked": false,
    "solutions_unlocked_attempts": 3,
    "max_submissions_count": 3,
    "has_submissions_restrictions": false,
    "block": {
      "text": "Урок сгенерирован роботом ;)",
      "name": "text",
      "video": null,
      "animation": null,
      "options": null,
      "source": null
    },
    "instruction_type": null,
    "lesson_id": null,
    "position": 1,
    "status": "ready",
    "instruction": null,
    "lesson": "43463"
  }
}
```
POST to https://stepik.org/api/units
```
{
  "unit": {
    "begin_date": null,
    "begin_date_source": null,
    "end_date": null,
    "end_date_source": null,
    "grading_policy": null,
    "grading_policy_source": null,
    "hard_deadline": null,
    "hard_deadline_source": null,
    "soft_deadline": null,
    "soft_deadline_source": null,
    "has_progress": false,
    "progress_id": null,
    "is_active": false,
    "lesson_id": null,
    "position": 1,
    "progress": null,
    "lesson": "43464",
    "section": "4925"
  }
}
```