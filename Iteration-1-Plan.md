# Iteration 1 Plan

## Goal
To implement the initial features of the KU Polls application using Django. This iteration will focus on displaying polls, allowing users to vote, and viewing results, following the Django Tutorial closely.

## Milestones

| Milestone                         | Description                                                                                  |
|-----------------------------------|---------------------------------------------------------------------------------------------|
| **Polls List Page**               | A page displays a list of all poll questions with their associated choices.                |
| **Voting System**                 | Users can vote for a choice, and the vote is included in the results.                       |
| **Vote Totals Display**           | Each poll’s results page shows the total number of votes for each choice accurately.        |
| **Poll Visibility Based on Date** | Polls are visible only on or after their specified publication date.                        |
| **Admin Interface Functionality** | Admins can add, modify, or delete poll questions and choices via the Django admin interface. |


## Features to Implement
1. **Display Poll Questions:** List poll questions with their choices.
2. **Voting Functionality:** Allow visitors to vote and update vote counts.
3. **View Vote Totals:** Display total votes for each choice in a poll.
4. **Poll Visibility:** Ensure polls are visible only from their publication date onward.
5. **Admin Management:** Use the Django admin interface for managing polls and choices.


## Acceptance Criteria

- **Polls List Page:**
  - **Given** the user is on the polls list page, **When** the user view it, **Then** the user should see a list of all poll questions with their associated choices.

- **Voting System:**
  - **Given** the user is on a viewing a poll, **When** the user can select a choice and submit a vote, **Then** the vote should be recorded and included in the poll results.

- **Vote Totals Display:**
  - **Given** the user on the results page for a poll, **When** the user looks at the results, **Then** the user should see the total number of votes for each choice accurately.

- **Poll Visibility Based on Date:**
  - **Given** a poll has a publication date, **When** the user access the poll page, **Then** the user should only see the poll if the current date is on or after the publication date.

- **Admin Interface Functionality:**
  - **Given** someone logged in as an admin, **When** he access the admin interface, **Then** he should be able to add, modify, or delete poll questions and choices.

