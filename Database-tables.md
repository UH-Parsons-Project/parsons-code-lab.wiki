# Database tables used in this project

This document gives a quick overview of the main database tables.

## teachers
Stores teacher accounts used for authentication and ownership of created content.

- One row per teacher user.
- Contains login data (`username`, `password_hash`, `email`) and account status (`is_active`, `is_admin_teacher`).
- Referenced by `parsons.created_by_teacher_id`, `task_sets.teacher_id`, `task_set_viewers.teacher_id`, `registration_tokens.created_by_admin_id`, and `model_answers.created_by_teacher_id`.

## parsons
Stores Parsons tasks/exercises.

- One row per task.
- Includes task metadata (`title`, `description`, `task_instructions`, `task_type`).
- Stores task structure and solution data in JSON (`code_blocks`, `correct_solution`).
- Linked to the teacher who created it (`created_by_teacher_id`).
- Referenced by `task_set_items.task_id`, `student_task_enrollments.task_id`, `task_attempts.task_id`, and `model_answers.parsons_id`.

## task_sets
Stores teacher-created collections of tasks that can be shared with students.

- One row per task set.
- Contains set title and shareable code (`unique_link_code`).
- Belongs to a teacher (`teacher_id`).
- Optional expiry time (`expires_at`).
- Referenced by `task_set_items.task_set_id`, `task_set_viewers.task_set_id`, `student_task_set_enrollments.task_set_id`, and `student_task_enrollments.task_set_id`.

## task_set_viewers
Stores additional teacher accounts that can view a task set.

- One row per teacher-task set permission.
- Links a teacher (`teacher_id`) to a task set (`task_set_id`).
- Unique constraint on (`task_set_id`, `teacher_id`).

## task_set_items
Join table between task sets and tasks.

- One row links one `task_set` to one `parsons` task.
- Enables many tasks in one set and reuse of a task in multiple sets.

## student
Stores student accounts.

- One row per student user.
- Contains login data (`username`, `password_hash`, `email`) and account status (`is_active`).
- Includes activity timestamps (`started_at`, `last_activity_at`) and account timestamps (`student_created_at`, `student_updated_at`).

## student_task_set_enrollments
Tracks which students have joined which task sets.

- One row per student-task set enrollment.
- Links student (`student_id`) and task set (`task_set_id`).
- Unique constraint on (`student_id`, `task_set_id`).

## student_task_enrollments
Tracks student enrollment for individual tasks within a task set.

- One row per student-task-task set combination.
- Links student (`student_id`), task (`task_id`), and task set (`task_set_id`).
- Unique constraint on (`student_id`, `task_id`, `task_set_id`).

## task_sessions
Tracks one visit to a task page.

- One row per task page session.
- Linked to student task enrollment (`student_task_enrollment_id`).
- Records `entered_at`, optional `exited_at`, and optional `exit_reason`.

## task_attempts
Stores each student attempt for a specific task.

- One row per attempt.
- Linked to student (`student_id`), task (`task_id`), student task enrollment (`student_task_enrollment_id`), and optionally a task session (`task_session_id`).
- Tracks completion/result (`completed_at`, `success`).
- Stores submitted answer data in JSON (`submitted_order`, `submitted_inputs`).

## move_events
Stores interaction events during an attempt.

- One row per recorded move/event.
- Linked to a task attempt (`attempt_id`).
- Stores source/target container and index/indent information for each block movement.
- Used for lightweight event-level analytics/timing (`event_time`).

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

## model_answers
Stores optional teacher-provided model answers for Parsons tasks.

- One row per task that has a model answer.
- Linked to a task (`parsons_id`, unique) and the teacher who provided it (`created_by_teacher_id`).
- Stores answer source code (`answer_code`) and timestamps (`created_at`, `updated_at`).
