## Goal
Enhance the KU Polls app by refining features, automating tests, improving documentation, and preparing a release candidate.

## Milestones

| Milestone                             | Description                                                                                     |
|----------------------------------------|-------------------------------------------------------------------------------------------------|
| **Display All Polls**                  | List all published polls sorted by date, from newest to oldest.                                 |
| **Automate Testing**                   | Set up GitHub Actions to run unit tests using Python 3.11.                                       |
| **Externalize Env Variables**          | Provide testing values for environment variables (DEBUG, SECRET_KEY, etc.).                      |
| **Add Status Badge**                   | Include a GitHub Actions status badge in `README.md`.                                            |
| **Review Poll Content**                | Ensure questions and choices are clear, sufficient, and well-written.                            |
| **Improve Documentation**              | Revise `README.md` for app description, installation, running, and demo users.                   |
| **Create Installation Guide**          | Write `Installation.md` with steps for installing and configuring the app.                       |
| **Create Data Fixtures**               | Generate data files for questions, choices, votes, and users for setup.                          |
| **Prepare Release Candidate**          | Tag “v1.0.0-rc1” on GitHub and request peer review.                                              |
| **Conduct Peer Review**                | Review a peer’s KU Polls app, report issues, and provide feedback.                               |
| **Resolve Issues**                     | Address feedback from peer review and close issues with explanations.                            |
| **Create Final Release (v1.0.0)**      | After resolving issues, tag the final release on GitHub with a description.                      |

## Features to Implement

1. Display all published polls, sorted by date.
2. Set up GitHub Actions to automate tests.
3. Provide environment variable values for testing.
4. Add a status badge to `README.md`.
5. Review and revise poll content.
6. Improve `README.md` structure and clarity.
7. Create `Installation.md` for setup instructions.
8. Generate data fixtures for polls and users.
9. Tag a release candidate and request peer review.
10. Conduct peer review and resolve issues.
11. Create the final release after review.

## Acceptance Criteria

- **Display Polls**: All published polls are shown, sorted by date.
- **Automated Testing**: Tests run via GitHub Actions with Python 3.11.
- **Env Variables**: Correctly set up for testing.
- **Status Badge**: `README.md` shows build status.
- **Clear Content**: Questions and choices are well-written and sufficient.
- **Good Documentation**: Clear `README.md` and `Installation.md`.
- **Data Fixtures**: Correct data files for easy setup.
- **Release Candidate**: Tag created and peer review requested.
- **Review Feedback**: All issues from peer review resolved.
- **Final Release**: Tag `v1.0.0` created with release description.
