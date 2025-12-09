# CLAUDE.md - AI Assistant Guide

**Last Updated**: 2025-12-09
**Repository**: feifei-first-cluade-code
**Status**: New Repository

## Table of Contents

1. [Overview](#overview)
2. [Repository Structure](#repository-structure)
3. [Development Workflows](#development-workflows)
4. [Coding Conventions](#coding-conventions)
5. [AI Assistant Guidelines](#ai-assistant-guidelines)
6. [Common Tasks](#common-tasks)
7. [Testing Strategy](#testing-strategy)
8. [Deployment](#deployment)
9. [Troubleshooting](#troubleshooting)

---

## Overview

### Project Status
This is a new repository currently being initialized. As code is added, this document will be updated to reflect the actual structure, patterns, and conventions used.

### Purpose
This file serves as a comprehensive guide for AI assistants (like Claude) working with this codebase. It documents:
- Codebase architecture and organization
- Development workflows and best practices
- Key conventions and patterns to follow
- Common tasks and how to execute them

### How to Use This File
- **Before making changes**: Read relevant sections to understand conventions
- **When adding features**: Follow the patterns documented here
- **After major changes**: Update this document to reflect new patterns or structure

---

## Repository Structure

### Current Structure
```
feifei-first-cluade-code/
├── .git/                    # Git version control
└── CLAUDE.md               # This file
```

### Planned Structure (Update as project evolves)
```
feifei-first-cluade-code/
├── src/                    # Source code
├── tests/                  # Test files
├── docs/                   # Documentation
├── config/                 # Configuration files
├── scripts/                # Build and utility scripts
├── .gitignore             # Git ignore patterns
├── README.md              # Project readme
├── CLAUDE.md              # AI assistant guide (this file)
└── package.json           # Project dependencies (if Node.js)
```

**Note**: Update this section as the actual structure is established.

---

## Development Workflows

### Branch Strategy

**Current Branch**: `claude/claude-md-mixzmbaqecj0er26-013xeKxpsiECjMnyC1wcukpS`

#### Branch Naming Conventions
- `main` / `master`: Production-ready code
- `develop`: Integration branch for features
- `feature/*`: New features
- `bugfix/*`: Bug fixes
- `hotfix/*`: Urgent production fixes
- `claude/*`: AI assistant working branches (must include session ID)

#### Workflow
1. Create feature branch from appropriate base branch
2. Make changes with clear, atomic commits
3. Test changes thoroughly
4. Push to remote branch
5. Create pull request for review

### Commit Message Format

Follow conventional commits specification:

```
<type>(<scope>): <subject>

<body>

<footer>
```

**Types**:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation changes
- `style`: Code style changes (formatting, etc.)
- `refactor`: Code refactoring
- `test`: Adding or updating tests
- `chore`: Maintenance tasks

**Examples**:
```
feat(auth): add user authentication module

fix(api): resolve null pointer exception in user service

docs(readme): update installation instructions
```

### Git Operations Best Practices

**Pushing Changes**:
- Always use: `git push -u origin <branch-name>`
- Branch names must start with `claude/` and include session ID for AI assistants
- Retry on network failures: up to 4 times with exponential backoff (2s, 4s, 8s, 16s)

**Fetching/Pulling**:
- Prefer specific branches: `git fetch origin <branch-name>`
- Use: `git pull origin <branch-name>`
- Retry on network failures with same backoff strategy

---

## Coding Conventions

### General Principles

1. **Keep It Simple**: Avoid over-engineering
2. **Don't Repeat Yourself (DRY)**: But prefer duplication over wrong abstraction
3. **Single Responsibility**: Each function/class should do one thing well
4. **Meaningful Names**: Use descriptive names for variables, functions, and classes
5. **Comments**: Only when logic isn't self-evident

### Code Style (Update based on actual language/framework)

**To be established when code is added. Common elements:**

#### Naming Conventions
- Variables: `camelCase` or `snake_case` (specify based on language)
- Constants: `UPPER_SNAKE_CASE`
- Functions: `camelCase` or `snake_case`
- Classes: `PascalCase`
- Files: `kebab-case` or `snake_case`

#### File Organization
- One primary class/component per file
- Group related functionality
- Keep files focused and reasonably sized (< 300 lines ideal)

#### Error Handling
- Validate at system boundaries (user input, external APIs)
- Trust internal code and framework guarantees
- Don't add error handling for scenarios that can't happen
- Use appropriate error types/exceptions

#### Security Considerations
- Never commit secrets, API keys, or credentials
- Validate and sanitize user input
- Protect against common vulnerabilities (XSS, SQL injection, CSRF, etc.)
- Use parameterized queries for database access
- Implement proper authentication and authorization

---

## AI Assistant Guidelines

### Core Principles for AI Assistants

1. **Read Before Writing**
   - Always read files before modifying them
   - Understand existing patterns before suggesting changes
   - Never propose changes to code you haven't read

2. **Minimal Changes**
   - Only make requested changes
   - Don't add unrequested features or refactoring
   - Don't add comments/docstrings to unchanged code
   - Avoid backwards-compatibility hacks for unused code

3. **Security First**
   - Watch for command injection, XSS, SQL injection
   - Validate inputs at boundaries
   - Never store or commit secrets
   - Fix security issues immediately

4. **Testing**
   - Run existing tests before and after changes
   - Add tests for new functionality
   - Don't commit broken tests

5. **Communication**
   - Use clear, concise language
   - Reference code with `file_path:line_number` format
   - Report what was changed and why
   - Ask for clarification when requirements are ambiguous

### Task Management

AI assistants should:
- Use TodoWrite tool for multi-step tasks
- Mark tasks in_progress before starting
- Complete tasks immediately when done
- Only one task in_progress at a time
- Break complex tasks into smaller steps

### File Operations

**Prefer**:
- `Read` tool for reading files (not `cat`)
- `Edit` tool for modifying files (not `sed`)
- `Write` tool for new files (not `echo >`)
- `Grep` for searching content (not `grep` command)
- `Glob` for finding files (not `find`)

**Bash tool only for**:
- Git operations
- Package manager commands (npm, pip, etc.)
- Build tools and compilers
- System commands that require shell execution

### Code Reference Format

When referencing code, use: `file_path:line_number`

**Example**: "The authentication logic is in `src/auth/login.js:45`"

---

## Common Tasks

### Setting Up Development Environment

**To be documented once project structure is established**

Typical steps might include:
```bash
# Clone repository
git clone <repository-url>
cd feifei-first-cluade-code

# Install dependencies
# (npm install, pip install -r requirements.txt, etc.)

# Set up environment variables
# Copy .env.example to .env and configure

# Run initial build/setup
# (npm run build, make setup, etc.)
```

### Running Tests

**To be documented once testing framework is established**

```bash
# Run all tests
# (npm test, pytest, cargo test, etc.)

# Run specific test file
# (npm test -- path/to/test, pytest path/to/test.py, etc.)

# Run with coverage
# (npm run test:coverage, pytest --cov, etc.)
```

### Building the Project

**To be documented once build process is established**

```bash
# Development build
# (npm run dev, make dev, etc.)

# Production build
# (npm run build, make build, etc.)

# Watch mode
# (npm run watch, etc.)
```

### Debugging

**To be documented based on project type**

Common approaches:
- Logging/print statements
- Debugger tools
- Stack traces
- Unit tests for isolation

---

## Testing Strategy

### Testing Philosophy

**To be established. Recommended approach:**

1. **Unit Tests**: Test individual functions/methods in isolation
2. **Integration Tests**: Test component interactions
3. **End-to-End Tests**: Test complete user workflows
4. **Test Coverage**: Aim for meaningful coverage, not just high percentages

### Test Organization

**To be established based on framework**

Typical structure:
```
tests/
├── unit/           # Unit tests
├── integration/    # Integration tests
├── e2e/           # End-to-end tests
└── fixtures/      # Test data and mocks
```

### Running Tests Before Commits

- Always run tests before committing
- Fix failing tests before pushing
- Don't commit with broken tests
- Add tests for bug fixes to prevent regression

---

## Deployment

### Deployment Process

**To be documented once deployment strategy is established**

Typical considerations:
- Deployment environment (cloud, on-premise, etc.)
- CI/CD pipeline
- Environment variables and secrets management
- Database migrations
- Rollback procedures

---

## Troubleshooting

### Common Issues

**This section will be populated as issues are encountered and resolved**

Format for entries:
```
### Issue: [Brief Description]

**Symptoms**: What you observe
**Cause**: Why it happens
**Solution**: How to fix it
**Prevention**: How to avoid it
```

### Debug Checklist

When something goes wrong:
1. Check error messages and logs
2. Verify environment variables are set
3. Confirm dependencies are installed
4. Check for recent changes that might have caused issues
5. Review relevant documentation
6. Search for similar issues in project history

---

## Maintenance Notes

### Updating This Document

This document should be updated when:
- Project structure changes significantly
- New conventions or patterns are established
- Development workflow changes
- Common issues are discovered and resolved
- New tools or frameworks are added

**Who should update**:
- Developers when establishing new patterns
- AI assistants when documenting discovered conventions
- Project leads when changing standards

### Version History

| Date | Author | Changes |
|------|--------|---------|
| 2025-12-09 | Claude AI | Initial creation of CLAUDE.md template |

---

## Additional Resources

### Documentation
- [README.md](README.md) - Project overview (when created)
- Repository wiki (if applicable)
- External documentation links

### Tools and Services
- Version Control: Git
- Issue Tracking: GitHub Issues (if applicable)
- CI/CD: (To be specified)

### Contacts
- Project Owner: (To be specified)
- Maintainers: (To be specified)

---

## Notes for Future Updates

As this project develops, make sure to:

1. **Document the tech stack**: Language, framework, libraries
2. **Add API documentation**: If building an API
3. **Document database schema**: If using databases
4. **Add architecture diagrams**: For complex systems
5. **Document environment setup**: Detailed setup instructions
6. **List dependencies**: With version requirements
7. **Add contribution guidelines**: How others can contribute
8. **Document deployment process**: Step-by-step deployment
9. **Add troubleshooting entries**: As issues are discovered
10. **Keep examples current**: Update examples to match actual code

---

**Remember**: This is a living document. Keep it updated as the project evolves!
