# Issue ideas for StudyTrail

Create an issue for each line, solve it on a branch, and close it with `closes #N`.
**good first issue** = small and self-contained. Always add a test with your change.

## Security and accounts
- Password reset by email (a one-time token that expires) `security`
- Email verification after registration `security`
- Move the login rate limiter out of process memory (database table or Redis) so it works with several workers `security`
- Show active sessions and let the user log out other devices `security`
- Optional two-factor authentication (TOTP) `security`
- Reject passwords found in a list of common passwords `security` **good first issue**
- Audit log of logins and password changes shown on the settings page `security`
- Make `Secure` cookies the default when not in debug mode `security` **good first issue**
- Registration currently reveals whether an email exists (409). Decide and document the trade-off, or change it `security`

## Features
- Edit a session (minutes, date, note) `enhancement` **good first issue**
- Study timer: start and stop, then log the minutes automatically `enhancement`
- Per-subject weekly goals `enhancement`
- Monthly calendar heatmap `enhancement`
- Tags on sessions and filter by tag `enhancement`
- Import sessions from CSV `enhancement`
- Weekly summary email `enhancement`
- Share a read-only public progress link (opt-in) `enhancement`
- Study groups and a friends leaderboard `enhancement`
- Dark/light theme toggle that overrides the system setting `enhancement` **good first issue**
- Rename the "Last 7 days" card to a selectable range (7, 14, 30 days) `enhancement`
- Subject archive instead of delete `enhancement`

## Backend and quality
- Add a migrations system (Alembic or simple numbered SQL files) `backend`
- Pagination with `offset` and a total count on `/sessions` `backend` **good first issue**
- OpenAPI/Swagger documentation for the API `docs`
- Support PostgreSQL through an environment variable `backend`
- Structured logging with request ids `backend`
- Add `ruff` and a pre-commit config, run ruff in CI `chore` **good first issue**
- Report test coverage in CI and fail under 90% `testing`
- Browser end-to-end tests with Playwright `testing`
- Add type hints and run `mypy` `chore`
- Rate limit the other write endpoints too `security`

## Frontend
- Show a friendly empty state with a first-run guide `enhancement` **good first issue**
- Make the chart range selectable and show a goal line `enhancement`
- Keyboard shortcut to focus the "Log a session" form `accessibility`
- Installable PWA `enhancement`
- Translate the UI to Hindi and Punjabi `enhancement`
- Add screenshots and a live demo link to the README `docs` **good first issue**
