# Contributing

Thank you for your interest in contributing to this project! This document provides guidelines for contributing.

## Development Setup

1. Fork the repository
2. Clone your fork:
   ```bash
   git clone https://github.com/YOUR_USERNAME/personal-website.git
   ```
3. Install dependencies:
   ```bash
   npm install
   ```
4. Create a new branch:
   ```bash
   git checkout -b feature/your-feature-name
   ```

## Code Standards

### Formatting and Linting

- Code is automatically formatted with Prettier on commit
- ESLint enforces code quality rules
- Run `npm run lint:fix` to fix linting issues
- Run `npm run format` to format code

### TypeScript

- All code must be written in TypeScript
- Avoid using `any` type; use proper type definitions
- Run `npm run typecheck` before committing

### Commit Messages

Follow the [Conventional Commits](https://www.conventionalcommits.org/) specification:

```
<type>(<scope>): <description>

[optional body]

[optional footer(s)]
```

**Types:**

- `feat`: A new feature
- `fix`: A bug fix
- `docs`: Documentation only changes
- `style`: Changes that don't affect code meaning (formatting, etc.)
- `refactor`: Code change that neither fixes a bug nor adds a feature
- `test`: Adding or updating tests
- `chore`: Changes to build process or auxiliary tools

**Examples:**

```
feat(blog): add markdown rendering for posts
fix(auth): resolve session timeout issue
docs(readme): update installation instructions
```

## Pull Request Process

1. Ensure your branch is up to date with `develop`:

   ```bash
   git fetch origin
   git rebase origin/develop
   ```

2. Run all checks before pushing:

   ```bash
   npm run lint
   npm run typecheck
   npm run build
   ```

3. Push your branch and create a Pull Request to `develop`

4. Fill out the PR template completely

5. Wait for CI checks to pass

6. Address any review feedback

## Code Review Guidelines

- PRs should be focused and atomic (one feature/fix per PR)
- Keep PRs small when possible (under 400 lines)
- Write descriptive commit messages
- Add tests for new features
- Update documentation as needed

## Questions?

If you have questions, feel free to open an issue for discussion.
