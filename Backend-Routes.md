#API Backend Routes

## Users

### Get the Current User
Returns current users data.
>* GET /api/auth
### Log In a User
Loggs in an existing user with email and password credentials.
>* POST /api/auth/login
### Log User Out
Logs out of the account of the current user.
>* GET /api/auth/logout
### Sign Up a New User
Creates a new user with first name, email, and password credentials.
>* POST /api/auth/signup

## Personal Finances

 ### Get all user Finances
 Returns all existing Finances belonging to the current user.
>* GET /api/finances/
### Get all user Fincances
Returns all existing Finances for the current user.
>* GET /api/finances
### Create a new Finance item
Creates a new Finance item for the current user.
>* POST /api/finances/:finance_id
### Edit an existing Finance item
Edits an existing Finance item owned by the current user by finance_id.
>* PUT /api/finances/:finance_id
### Delete a Finance item
Deletes an existing Fincance item owned by the current user by finance_id.
>* DELETE /api/finances/:finance_id

## Goals

### Get all Goals
Returns all Goals owned by the current user.
>* GET /api/goals
### Get a specific Goal
Returns a Goal owned by the current user by goal id.
>* GET api/goals/:goal_id
### Create a Goal
Creates a new Goal for the current user.
>* POST /api/goals
### Edit a Goal
Edits an existing Goal owned by the current user by goal id.
>* PUT /api/goals/:goal_id
### Delete a Goal
Deletes a Goal owned by the current user by goal id.
>* DELETE /api/goals/:goal_id

## Budgets

### Get all Budgets
Returns a list of all Budets owned by the current user.
>* GET /api/budgets
### Get a specific Budget
Returns a single Budget owned by the current user by budget id.
>* GET /api/budgets/budget_id
### Create a Budget
Creates a new Budget for the current user.
>* POST /api/budgets
### Edit a Budget
Edits an existing Budget owned by the current user by budget id.
>* PUT /api/budgets/:budget_id
### Delete a Budet
Deletes an existing Budget ownded by the current user bu budget id.
>* DELETE /api/budgets/budget_id

## Reminders

### Get all Reminders
Returns a list of all Reminders owned by the current user.
>* GET /api/reminders
### Get a specific Reminder
Returns a single Reminder owned by the current user by Reminder id.
>* GET /api/reminders/:reminder_id
### Create a Reminder
Creates a new Reminder for the current user.
>* POST /api/reminders
### Edit a Reminder
Edits an existing Reminder owned by the current user by Reminder id.
>* PUT /api/remiders/reminder_id
### Delete a Reminder
Deletes a Reminder  owned by the current user by Reminder id.
>* DELETE /api/reminders/reminder_id

## Articles

### Get all Articles
Returns a list of all articles.
>* GET /api/articles
### Get a specific Article
Returns a single article by article_id.
>* GET /api/articles/:article_id

## Bookmarks

### Get all Bookmarks
Returns a list of all Articles the user has Bookmarked.
>* GET api/bookmarks
### Add a Bookmark
Creates a new Bookmarked item for the user.
>* POST api/bookmarks/articles/:article_id
### Delete Bookmark
Deletes an Article from the users Bookmarks by bookmark id.
>* DELETE api/bookmarks/articles/:article_id