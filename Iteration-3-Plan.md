## Goal
Enhance KU Polls by adding user authentication, improved UI/UX, vote tracking, logging important events, better template management, and enhanced CSS styling.

## Milestones

| Milestone                               | Description                                                                                       |
|------------------------------------------|---------------------------------------------------------------------------------------------------|
| **Implement User Authentication**        | Use Django's built-in authentication for login/logout and user management.                        |
| **Restrict Voting to Authenticated Users**| Only logged-in users can vote or change their votes on polls.                                      |
| **Track User Votes**                     | Show previously selected choices when revisiting a poll. Allow users to change their vote within the voting period. |
| **Improve UI with Common Base Template** | Create a base template for consistent header, footer, and navigation links (Login/Logout) across all pages.|
| **Display Confirmation Messages**        | Use Django Messages Middleware to confirm actions such as vote submissions.                       |
| **Log Important Events**                 | Log user actions like login, logout, failed login, and vote submissions, including relevant details.|
| **Add Demo Users**                       | Create demo users for testing with predefined usernames and passwords.                             |
| **Create Data Fixtures**                 | Generate data files for poll questions and users for easy setup.                                   |
| **Improve CSS Styling**                  | Enhance the CSS for all pages |

## Features to Implement

1. Add user authentication with login and logout functionality.
2. Restrict voting and vote changing to authenticated users only.
3. Show a user's previous vote when they revisit a poll and allow them to change it during the voting period.
4. Use a common base template for consistent design across pages.
5. Display confirmation messages using Django Messages Middleware.
6. Log significant events (login, logout, failed login, and vote submission) with necessary details.
7. Add demo users to the database for testing purposes.
8. Create data fixtures for poll questions and users.
9. Improve CSS styling for better UI/UX.

## Acceptance Criteria

- **User Authentication**: Only authenticated users can vote or change their votes.
- **Vote Tracking**: Display the user's previous vote and allow changes within the voting period.
- **Consistent UI**: All pages have a consistent layout with navigation links in the same place.
- **Confirmation Messages**: Visual confirmation of actions such as vote submission.
- **Event Logging**: Important events are logged with details like IP addresses for logins and specific user actions for votes.
- **Demo Users**: Demo users can log in and test functionalities.
- **Data Fixtures**: Data files for easy database setup are created and functional.
- **Improved CSS Styling**: The interface is visually appealing with consistent colors, fonts, spacing, and responsive design.