# CONTRIBUTING

Guidelines for contributing to this project:
- [Submitting a Pull Request (PR)](#submitting-a-pull-request-pr)
- [Commit Message Guidelines](#commit-message-guidelines)
- [Git Flow](#git-flow)

## Submitting a Pull Request (PR)

1. First fetch latest changes from `develop` branch:
```shell
git fetch origin develop
```
2. Create your branch from `develop` using a Git Flow branch name with the ticket ID:
```shell
git checkout -b feature/LEV-123-short-description origin/develop
```
3. Before making a PR, make sure your branch is up to date with `develop`:
```shell
git fetch origin develop
git rebase origin/develop
```
4. Push your branch to the remote repository:
```shell
git push -u origin feature/LEV-123-short-description
```
If you rebased an already pushed branch, use `git push --force-with-lease`.
5. Open a Pull Request into `develop`, verify that all CI checks pass, and address any review feedback before merging.

### PR Title & Merging
- **PR Title** follows the exact same rules as commit messages — see [Commit Message Guidelines](#commit-message-guidelines) (`<type>(<scope>): <subject> [TICKET-ID]`).
- Pull Requests are merged using **Squash and Merge**, so the PR title becomes the final commit message in `develop`.

## Commit Message Guidelines

This project uses Conventional Commits for commit messages. For full specification details, follow [Conventional Commits v1.0.0](https://www.conventionalcommits.org/en/v1.0.0/).

### Commit Message Format
```
<type>(<scope>): <subject> [TICKET-ID]

<body>

<footer>
```

**Mandatory:**
- `<type>` — commit type
- `<subject>` — short description of the change
- `[TICKET-ID]` — related ticket identifier (e.g. `[LEV-123]`)

**Optional:**
- `(<scope>)` — affected module or area
- `<body>` — detailed explanation of the change
- `<footer>` — breaking changes or issue references

Any line of the commit message cannot be longer than 100 characters! This allows the message to be easier to read on GitHub as well as in various git tools.

#### Type
Must be one of the following:

- **build**: Changes that affect the build system or external dependencies
- **chore**: Routine tasks, maintenance, or tooling changes that don't modify src or test files
- **ci**: Changes to our CI configuration files and scripts
- **docs**: Documentation only changes
- **feat**: A new feature
- **fix**: A bug fix
- **perf**: A code change that improves performance
- **refactor**: A code change that neither fixes a bug nor adds a feature
- **style**: Changes that do not affect the meaning of the code (white-space, formatting, missing semicolons, etc.)
- **test**: Adding missing tests or correcting existing tests

#### Scope
The scope should be the name of the package affected, the sphere (as perceived by the person reading the changelog generated from commit messages).

The following is the list of supported scopes:

**Features & Domains:**
- `auth`: authentication, registration, user profile (`userinfo`, `login`)
- `air-raid`: air raid alerts and notifications
- `weather`: weather forecast
- `complaints`: user complaints
- `surveys`: surveys and voting
- `events`: event system
- `chatbot`: mobile chatbot
- `home`: mobile home screen
- `settings`: user/app settings
- `dashboard`: admin web dashboard
- `storage`: file storage / S3

**Technical & Infrastructure:**
- `api`: API endpoints and integrations
- `core`: shared core logic, common utilities, exception handling
- `design`: UI components, styles, and design system
- `db`: database, migrations, and model validation
- `config`: project configuration and environment setup
- `compose`: Docker Compose
- `ci`: GitHub Actions, SonarQube, and linters
- `docs`: documentation and READMEs

> You may introduce a new scope only when genuinely necessary. Before adding one, check if an existing scope already fits your change to keep the list concise.

#### Subject
The subject contains a succinct description of the change:

- use the imperative, present tense: "change" not "changed" nor "changes"
- don't capitalize the first letter
- no dot (.) at the end

## Git Flow

This project follows the [Git Flow](https://www.atlassian.com/git/tutorials/comparing-workflows/gitflow-workflow) branching model.

### Main Branches
- **`main`**: Contains production-ready code. Direct commits are prohibited; changes are merged only from `release/*` or `hotfix/*` branches and tagged with a release version.
- **`develop`**: Contains the latest delivered development changes for the next release. Serves as the integration branch for features.

### Supporting Branches
- **`feature/<ticket-id>-<description>`**: Used for developing new features or non-urgent tasks (e.g. `feature/LEV-123-short-description`).
  - Branched from: `develop`
  - Merged back into: `develop` (via Pull Request)
- **`release/<version>`**: Used for preparing a new production release (finalizing metadata, minor bug fixes).
  - Branched from: `develop`
  - Merged back into: `main` (tagged with `<version>`) and `develop`
- **`hotfix/<name>`**: Used for urgent fixes to production.
  - Branched from: `main`
  - Merged back into: `main` (tagged with a patch version) and `develop`
