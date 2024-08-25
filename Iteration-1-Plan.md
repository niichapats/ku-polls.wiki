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
1. **Display Poll Questions:**
   - List poll questions with their choices.
2. **Voting Functionality:**
   - Allow visitors to vote and update vote counts.
3. **View Vote Totals:**
   - Display total votes for each choice in a poll.
4. **Poll Visibility:**
   - Ensure polls are visible only from their publication date onward.
5. **Admin Management:**
   - Use the Django admin interface for managing polls and choices.

### Features Not Implemented in This Iteration
- User authentication to track who has voted.
- Ability to change a previously submitted vote (only new votes allowed).

## Acceptance Criteria
- **Polls List Page:** Displays all available polls and their choices.
- **Voting System:** Votes are recorded and updated accurately.
- **Vote Counts:** Total votes for each choice are visible and correct.
- **Publication Date:** Polls are visible based on their publication date.
- **Admin Interface:** Admins can add and modify polls and choices.

