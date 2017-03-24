# Overview
This wiki describes POST parameters to work with stepic REST API.

## Adding module:
### POST to https://stepik.org/api/sections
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
### POST to https://stepik.org/api/lessons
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
After that request we will get response
```
{
  "meta": {
    "page": 1,
    "has_next": false,
    "has_previous": false
  },
  "lessons": [
    {
      "id": 43464,
      "steps": [],
      "actions": {
        "clone_lesson": "/lesson/xdsads%D1%8B%D0%B2%D1%8B%D0%B2%D1%84-43464/clone/",
        "edit_permissions": "/lesson/xdsads%D1%8B%D0%B2%D1%8B%D0%B2%D1%84-43464/permissions/",
        "attachments": "/lesson/xdsads%D1%8B%D0%B2%D1%8B%D0%B2%D1%84-43464/attachments/",
        "delete_lesson": "#",
        "view_all_submissions": "#",
        "edit_lesson": "#",
        "view_statistics": "/lesson/xdsads%D1%8B%D0%B2%D1%8B%D0%B2%D1%84-43464/stats/"
      },
      "tags": [],
      "required_tags": [],
      "playlists": [],
      "is_prime": false,
      "progress": "76-43464",
      "subscriptions": [
        "31-76-43464",
        "30-76-43464"
      ],
      "viewed_by": 0,
      "passed_by": 0,
      "dependencies": [],
      "followers": [],
      "time_to_complete": 0,
      "cover_url": null,
      "is_comments_enabled": true,
      "owner": 169909,
      "language": "ru",
      "is_featured": false,
      "is_public": false,
      "title": "xdsads\u044b\u0432\u044b\u0432\u0444",
      "slug": "xdsads\u044b\u0432\u044b\u0432\u0444-43464",
      "create_date": "2017-03-24T14:30:52.877Z",
      "update_date": "2017-03-24T14:30:52.877Z",
      "learners_group": 180840,
      "testers_group": 180841,
      "moderators_group": 180842,
      "teachers_group": 180839,
      "admins_group": 180843,
      "discussions_count": 0,
      "discussion_proxy": "76-43464-1",
      "discussion_threads": [
        "76-43464-1"
      ],
      "epic_count": 0,
      "abuse_count": 0,
      "vote": "76-43464",
      "lti_consumer_key": "",
      "lti_secret_key": ""
    }
  ]
}
```
From this response we will get lesson number that will be used in next requests
### POST to https://stepik.org/api/step-sources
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
### POST to https://stepik.org/api/units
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