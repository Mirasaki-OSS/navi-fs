# Contributing to NaviFS

Thanks for taking the time to contribute. Bug reports, documentation
improvements, tests, and focused code changes are all welcome.

## Before you start

- Search existing issues and pull requests to avoid duplicating work.
- For a substantial or behavior-changing proposal, open an issue first so the
  approach can be discussed before implementation.
- For security vulnerabilities, do not open a public issue. Follow
  [SECURITY.md](./SECURITY.md).
- Please follow the [Code of Conduct](./CODE_OF_CONDUCT.md).

## Development setup

1. Install a supported Node.js LTS release and npm.
2. Clone your fork and install the locked dependencies:

   ```sh
   npm ci
   ```

3. Create a local configuration file if you need to run the application:

   ```sh
   cp config.example.yaml config.yaml
   ```

   Edit it for your environment. Keep API keys, credentials, and other private
   configuration out of commits.

## Make and verify your changes

- Create a focused branch from `main`.
- Follow the existing TypeScript patterns and keep changes scoped to the issue.
- Add or update tests when changing behavior.
- Run the checks before opening a pull request:

  ```sh
  npx biome lint
  npm run typecheck
  npm test
  ```

`npm test` builds the project before running the test suite. If a check cannot
run in your environment, mention that and include the reason in your pull
request.

## Pull requests

- Describe the problem and the change, and link any related issue.
- Include steps to reproduce or verify behavior when useful.
- Call out configuration changes, compatibility considerations, and security
  implications.
- Keep each pull request focused; avoid unrelated formatting or refactoring.
- Be responsive to review feedback and explain trade-offs where appropriate.

By submitting a contribution, you confirm that you have the right to submit it
under the project's license.
