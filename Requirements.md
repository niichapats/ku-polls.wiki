## Functional Requirements

1. Each poll question should have its own specific start and end date (the polling period). If not specified, the poll remains open indefinitely.
2. Authenticated users should be able to submit a response to any poll question during the polling period.
3. Users should revisit a poll page to view their responses and change them during the polling period.
4. No responses or changes to a response should be allowed after a poll's end date.
5. Poll questions should not be visible before the poll's start date.
6. Anyone should be able to view the results of a poll question at any time after the starting date, but only authorized users should be allowed to vote.
7. Voting may be restricted to users with a KU login.

## Nonfunctional Requirements

1. The application should be written in Python.
2. It should use the Django web framework.
3. The application should be portable, with the ability to be installed and run on Windows, Linux, or macOS.
4. The installation procedure should be simple.