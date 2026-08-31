## Admin
Admins have access to the Admin Dashboard. The dashoard has student and teacher activity statistics, activity over the last 7 days and over the last 6 months. Admins also have the ability to view all problemsets, where they have full visibility into all task lists created by any teacher, including all associated data.

## Teacher Registration Tokens
Admins manage teacher registration through tokens. In the admin view, a token can be created either by entering a custom value or generating one automatically. The token is only displayed once and must be saved immediately, as it cannot be retrieved later. Once created, the token is immediately active and can be used to register new accounts.
All active tokens are listed in the admin page by their ID and can be deleted at any time.

> Note: All tokens create standard (non-admin) accounts. There is no way to register an admin account directly through this flow.

## All task sets
Admins have access to all task sets created on the website. They get full access to all data the owning teacher has, all students and their submittions. 

## All users
Admins have access to all users on the page. They have the right to delete any student or teacher account, but not admin accounts or their own. 

## Promoting a teacher to admin
Admins can promote any standard teacher account to have full administrator privileges. This action is irreversable. Promoted teacher accounts can also no longer be deleted.

## Reset user password
Admins can reset the password for students and teachers. Resetting a password immediately invalidates the user's current password and generates a secure random temporary password (15 characters). The temporary password is displayed once in a popup with a quick-copu button. The users email is also copiable, so the admin can easily send the temporary password via email to the user. Admins cannot reset other admins passwords. There is no way to reset a admins password.

## Deleting a student
Deleting a student fully deletes all data related to the students. This includes but is not limited to: username, email, password, activity timestamps, enrollments, task submitions, move history, time spent on tasks. This also removes all their attempt data from global statistics.

## Deleting a teacher
Deleting a teacher deletes all private data of the teacher. This includes but is not limited to: username, email, passoword, activity timestamps and private tasks. All public tasks and task sets change ownership to a user made for deleted accounts. Public tasks stay fully accessibe for everybody, their creator ID just changes. Task sets are automatically closed and their URL is deleted. Private tasks in task sets are removed. All other task set data is kept. This allows admins to look at any students and submition in the task set. This also allows the global statistics to not be affected by deleted teacher users. 