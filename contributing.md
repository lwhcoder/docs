---
title: Contributing Guide
description: Learn how to contribute to the project
order: 100
---

# Contributing Guide

Thank you for your interest in contributing! This guide will help you get started.

## Code of Conduct

By participating in this project, you agree to abide by our Code of Conduct:

- Be respectful and inclusive
- Accept constructive criticism gracefully
- Focus on what's best for the community
- Show empathy towards others

## How Can I Contribute?

### Reporting Bugs

Before creating a bug report:

1. Check if the bug has already been reported
2. Ensure you're using the latest version
3. Check the documentation to see if it's expected behavior

When reporting a bug, include:

- **Description** - Clear and concise description
- **Steps to Reproduce** - Detailed steps
- **Expected Behavior** - What should happen
- **Actual Behavior** - What actually happened
- **Environment** - OS, Node version, etc.
- **Screenshots** - If applicable

### Suggesting Features

Feature requests are welcome! Please:

1. Use a clear and descriptive title
2. Provide detailed description of the feature
3. Explain why this feature would be useful
4. Consider implementation details

### Pull Requests

1. **Fork the repository**
2. **Create a branch** - `git checkout -b feature/amazing-feature`
3. **Make your changes**
4. **Write tests** for new functionality
5. **Update documentation**
6. **Commit your changes** - `git commit -m 'Add amazing feature'`
7. **Push to the branch** - `git push origin feature/amazing-feature`
8. **Open a Pull Request**

## Development Setup

### Prerequisites

- Node.js 18+
- Git
- Your favorite code editor

### Setup Steps

```bash
# Clone your fork
git clone https://github.com/YOUR_USERNAME/project.git
cd project

# Add upstream remote
git remote add upstream https://github.com/original/project.git

# Install dependencies
npm install

# Run tests
npm test

# Start development server
npm run dev
```

## Coding Standards

### Style Guide

We follow standard JavaScript/TypeScript conventions:

```javascript
// Good
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}

// Bad
function calc(i) {
  let t = 0;
  for (let x of i) t += x.price;
  return t;
}
```

### Naming Conventions

- **Variables & Functions** - `camelCase`
- **Classes** - `PascalCase`
- **Constants** - `UPPER_SNAKE_CASE`
- **Files** - `kebab-case.js`

### Code Quality

- Write clear, self-documenting code
- Add comments for complex logic
- Keep functions small and focused
- Avoid deep nesting
- Use meaningful variable names

## Testing

### Writing Tests

```javascript
describe('User Service', () => {
  it('should create a new user', async () => {
    const user = await userService.create({
      name: 'Test User',
      email: 'test@example.com'
    });

    expect(user).toBeDefined();
    expect(user.name).toBe('Test User');
  });
});
```

### Running Tests

```bash
# Run all tests
npm test

# Run specific test file
npm test user.test.js

# Run with coverage
npm run test:coverage

# Watch mode
npm run test:watch
```

## Documentation

### Code Documentation

Use JSDoc for functions:

```javascript
/**
 * Calculate the total price of items
 * @param {Array<Item>} items - Array of items
 * @returns {number} Total price
 */
function calculateTotal(items) {
  return items.reduce((sum, item) => sum + item.price, 0);
}
```

### README Updates

Update the README.md when adding:
- New features
- Configuration options
- Breaking changes
- New dependencies

## Git Workflow

### Commit Messages

Follow conventional commits:

```
feat: add user authentication
fix: resolve memory leak in cache
docs: update API documentation
style: format code with prettier
refactor: simplify user service
test: add tests for auth module
chore: update dependencies
```

### Branch Naming

- `feature/` - New features
- `fix/` - Bug fixes
- `docs/` - Documentation
- `refactor/` - Code refactoring
- `test/` - Test additions

Examples:
- `feature/user-authentication`
- `fix/login-validation`
- `docs/api-reference`

## Pull Request Process

### Before Submitting

- [ ] Tests pass locally
- [ ] Code follows style guide
- [ ] Documentation updated
- [ ] CHANGELOG.md updated (if applicable)
- [ ] No console.log or debug code
- [ ] Commit messages follow convention

### PR Description Template

```markdown
## Description
Brief description of changes

## Type of Change
- [ ] Bug fix
- [ ] New feature
- [ ] Breaking change
- [ ] Documentation update

## Testing
How to test these changes

## Screenshots
If applicable

## Checklist
- [ ] Tests pass
- [ ] Documentation updated
- [ ] Code reviewed
```

## Review Process

1. **Automated Checks** - CI/CD runs tests
2. **Code Review** - Maintainers review code
3. **Changes Requested** - Address feedback
4. **Approval** - PR gets approved
5. **Merge** - Changes merged to main

## Getting Help

Need help?

- 💬 Join our Discord
- 📧 Email maintainers
- 📖 Read the docs
- 🐛 Open an issue

## Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md
- Mentioned in release notes
- Credited in documentation

Thank you for contributing! 🎉
