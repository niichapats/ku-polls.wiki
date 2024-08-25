# Iteration 1 Plan

## Goal
To implement the initial features of the KU Polls application using Django. This iteration will focus on displaying polls, allowing users to vote, and viewing results, following the Django Tutorial closely.

## Milestones
- **Polls List Page:** 
  - **Indicator:** A page that displays a list of all poll questions with their associated choices is functional and visually styled.

- **Voting System:**
  - **Indicator:** Users can select a choice for a poll and submit their vote. The submitted vote is added to the total for that choice, and this is reflected correctly in the results.

- **Vote Totals Display:**
  - **Indicator:** Each poll's results page shows the total number of votes for each choice accurately.

- **Poll Visibility Based on Publication Date:**
  - **Indicator:** Polls are only visible to users on or after their specified publication date.

- **Admin Interface Functionality:**
  - **Indicator:** Admin users can successfully add, modify, or delete poll questions and choices via the Django admin interface.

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

## GitHub Project Setup
1. **Create a GitHub Project:**
   - Name the project "KU Polls."

2. **Task Board:**
   - Create a Task Board named "Iteration 1."
   - Include at least three columns: "Backlog" (or "Todo"), "In Progress," and "Done."

3. **Backlog Tasks:**
   - Add tasks to the "Backlog" section as outlined in your task list.

4. **Convert Tasks to Issues:**
   - Convert development tasks into issues for tracking in the Issue Tracker. Non-development tasks can remain as tasks.

## Project Setup
- **Create Django Project:**
  - Directly create the Django project in the cloned `ku-polls` repository from GitHub.
