# Creating a shorter markdown version for Iteration 2 Plan and saving it as a file.

iteration_2_plan = """
# Iteration 2 Plan

## Goal
Enhance KU Polls with new features such as improved model attributes, navigation, encapsulated logic, and configuration management.

## Milestones

| Milestone                         | Description                                                                |
|-----------------------------------|----------------------------------------------------------------------------|
| **Add `end_date` Attribute**      | Add `end_date` to `Question` model to control voting end time.              |
| **Set Default `pub_date`**        | Use callable for `pub_date` default to current date and time.               |
| **Encapsulate Business Logic**    | Add `is_published` and `can_vote` methods for better encapsulation.         |
| **Improve Navigation**            | Add links to navigate between pages; remove "Vote again" link.              |
| **Externalize Configuration**     | Use `python-decouple` for sensitive settings management in `.env` file.     |
| **Enhance Results Appearance**    | Improve layout of voting results page with CSS and tables.                  |

## Features to Implement

1. Add `end_date` and default `pub_date` to `Question` model.
2. Add `is_published` and `can_vote` methods.
3. Improve navigation between pages.
4. Use `python-decouple` to manage settings.
5. Enhance the voting results page.

## Acceptance Criteria

- **`end_date` Attribute**: Voting allowed until `end_date` if set.
- **Default `pub_date`**: Defaults to current date if not specified.
- **Encapsulated Methods**: `is_published` and `can_vote` work correctly.
- **Improved Navigation**: Easy navigation between index, detail, and results pages.
- **Externalized Configuration**: Sensitive settings managed via `.env`.

## Unit Tests

- **`is_published` Tests**:
  - Future `pub_date` should return `False`.
  - Current `pub_date` should return `True`.
  - Past `pub_date` should return `True`.

- **`can_vote` Tests**:
  - Voting disallowed after `end_date`.
  - Voting allowed between `pub_date` and `end_date`.
  - Voting allowed if `end_date` is `null` and after `pub_date`.

## Other Enhancements

1. Use Messages Framework for error handling.
2. Create `.env` for configuration and provide a `sample.env`.
