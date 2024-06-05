## Common Commit Message Structure

A well-structured commit message typically consists of three parts:

1. **Header**: A brief summary of the changes.
2. **Body** (optional): A detailed explanation of the changes.
3. **Footer** (optional): Additional information like breaking changes or issues closed.

## Commit Message Header

The header is a single line that includes a type, an optional scope, and a subject.

- **Types**:
  - **feat**: A new feature.
  - **fix**: A bug fix.
  - **docs**: Documentation changes.
  - **style**: Code style changes (formatting, missing semicolons, etc.).
  - **refactor**: Code changes that neither fix a bug nor add a feature.
  - **test**: Adding or updating tests.
  - **chore**: Changes to the build process or auxiliary tools.

- **Scope**: Optional and indicates the part of the codebase affected by the changes.

- **Subject**: A brief summary of the changes, written in the imperative mood.

### Examples:
```
- fix(auth): Handle invalid login attempts
- feat(components): Add new button component
- refactor(utils): Improve code readability in math.js
- docs(api): Update API documentation for new endpoint
- style(components): Fix button styling inconsistencies
- test(auth): Add unit tests for login functionality
```