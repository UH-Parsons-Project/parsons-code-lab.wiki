# Database tables used in this project

This document gives a quick overview of the main database tables defined in the application's models ([models.py](file:///home/boris/Documents/Yliopisto/ohjelmistotuotanto/parsons-code-lab/backend/models.py)).

## teachers
Stores teacher accounts used for authentication and ownership of created content.

- One row per teacher user.
- Contains login data (`username`, `password_hash`, `email`), account timestamps (`created_at`, `updated_at`), and account status (`is_active`, `is_admin_teacher`).
- Referenced by:
  - `parsons.created_by_teacher_id`
  - `task_sets.teacher_id`
  - `task_set_viewers.teacher_id`
  - `teacher_favorite_tasks.teacher_id`
  - `registration_tokens.created_by_admin_id`
  - `model_answers.created_by_teacher_id`

## parsons
Stores Parsons tasks/exercises.

- One row per task.
- Includes task metadata (`title`, `description`, `task_instructions`, `task_type`).
- Stores task structure and solution data in JSON (`code_blocks`, `correct_solution`).
- Tracks task mode with `faded` (boolean indicating if the exercise has fill-in-the-blank fields).
- Tracks visibility status with `is_public`.
- Linked to the teacher who created it (`created_by_teacher_id`).
- Referenced by:
  - `task_set_items.task_id`
  - `teacher_favorite_tasks.task_id`
  - `student_task_enrollments.task_id`
  - `task_attempts.task_id`
  - `model_answers.parsons_id`

## task_sets
Stores teacher-created collections of tasks that can be shared with students.

- One row per task set.
- Contains set title, shareable code (`unique_link_code`), and descriptions (`student_description`, `teacher_description`).
- Belongs to a teacher (`teacher_id`).
- Supports scheduled access windows via optional start and end timestamps (`opens_at`, `expires_at`).
- Referenced by:
  - `task_set_items.task_set_id`
  - `task_set_viewers.task_set_id`
  - `student_task_set_enrollments.task_set_id`
  - `student_task_enrollments.task_set_id`

## task_set_viewers
Stores additional teacher accounts that can view a task set.

- One row per teacher-task set permission.
- Links a teacher (`teacher_id`) to a task set (`task_set_id`).
- Unique constraint on (`task_set_id`, `teacher_id`).

## task_set_items
Join table between task sets and tasks.

- One row links one `task_set` to one `parsons` task.
- Enables many tasks in one set and reuse of a task in multiple sets.
- Includes `is_hidden` to allow hiding a task from students within a specific task set.

## teacher_favorite_tasks
Stores tasks that teachers have favorited.

- One row per favorited task.
- Links a teacher (`teacher_id`) to a task (`task_id`).
- Unique constraint on (`teacher_id`, `task_id`).

## student
Stores student accounts.

- One row per student user.
- Contains login data (`username`, `password_hash`, `email`) and account status (`is_active`).
- Contains a nullable `session_token` used to track student session cookies.
- Includes activity timestamps (`started_at`, `last_activity_at`) and account timestamps (`student_created_at`, `student_updated_at`).
- Referenced by:
  - `student_task_set_enrollments.student_id`
  - `student_task_enrollments.student_id`
  - `task_attempts.student_id`

## student_task_set_enrollments
Tracks which students have joined which task sets.

- One row per student-task set enrollment.
- Links student (`student_id`) and task set (`task_set_id`).
- Tracks enrollment time with `enrolled_at`.
- Unique constraint on (`student_id`, `task_set_id`).

## student_task_enrollments
Tracks student enrollment for individual tasks within a task set.

- One row per student-task-task set combination.
- Links student (`student_id`), task (`task_id`), and task set (`task_set_id`).
- Tracks when the student started the task (`started_at`).
- Referenced by `task_sessions.student_task_enrollment_id` and `task_attempts.student_task_enrollment_id`.
- Unique constraint on (`student_id`, `task_id`, `task_set_id`).

## task_sessions
Tracks one visit to a task page.

- One row per task page session.
- Linked to student task enrollment (`student_task_enrollment_id`).
- Records `entered_at`, optional `exited_at`, and optional `exit_reason`.
- Referenced by `task_attempts.task_session_id`.

## task_attempts
Stores each student attempt for a specific task.

- One row per attempt.
- Linked to student (`student_id`), task (`task_id`), student task enrollment (`student_task_enrollment_id`), and optionally a task session (`task_session_id`).
- Tracks completion/result (`completed_at`, `success`).
- Stores submitted answer data in JSON (`submitted_order`, `submitted_inputs`).
- Referenced by `move_events.attempt_id` and `edit_events.attempt_id`.

## move_events
Stores interaction events during an attempt.

- One row per recorded move/event.
- Linked to a task attempt (`attempt_id`).
- Stores move source/target container (`from_container`, `to_container`), block (`block_id`), index/indent information (`from_index`, `to_index`, `from_indent`, `to_indent`), and timestamp (`event_time`).

## edit_events
Stores blank-field edit events during an attempt.

- One row per blank-field edit.
- Linked to a task attempt (`attempt_id`).
- Stores edited block (`block_id`), blank position (`blank_index`), entered value (`value`), and timestamp (`event_time`).

## registration_tokens
Stores hashed registration tokens for teacher account creation.

- One row per issued token.
- Stores only token hash (`token_hash`), not the plaintext token.
- Linked to the admin teacher that created the token (`created_by_admin_id`).
- Contains `expires_at` and `created_at` timestamps.

## model_answers
Stores optional teacher-provided model answers for Parsons tasks.

- One row per task that has a model answer.
- Linked to a task (`parsons_id`, unique) and the teacher who provided it (`created_by_teacher_id`).
- Stores answer source code (`answer_code`) and timestamps (`created_at`, `updated_at`).
