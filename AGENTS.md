# Project Documentation

This file helps OpenCode understand your project structure and coding patterns.

## Project Overview

A new OpenCode project for software engineering tasks.

## Tech Stack

- Language: JavaScript
- Framework: React
- Package Manager: pnpm

## Code Style

- **Indentation**: 2 spaces
- **Line endings**: LF
- **Quotes**: single
- **Semicolons**: no

## Imports

- Use named imports for all modules and libraries.
- Avoid default imports unless the module exports a single default export.
- Group imports by module/library and sort them alphabetically within each group.
- Use relative imports for local files.

## Formatting

- Follow Prettier code formatting guidelines.
- Use consistent spacing and indentation.
- Limit line length to 80 characters where possible.

## Types

- Use TypeScript for type checking.
- Define types for all function parameters and return values.
- Use interfaces for complex types and extend them as needed.

## Naming Conventions

- Use camelCase for variables and functions.
- Use PascalCase for classes and components.
- Use UPPER_SNAKE_CASE for constants.
- Use kebab-case for file names.

## Error Handling

- Use try/catch blocks for synchronous code.
- Use async/await with try/catch for asynchronous code.
- Handle errors gracefully and provide meaningful error messages.

## File Conventions

- **Source files**: `./src`
- **Tests**: `./tests` or `./src/__tests__`
- **Config files**: `./config` or root level
- **Documentation**: `./docs`

## Commands

- **Install dependencies**: `pnpm install`
- **Run development server**: `pnpm run dev`
- **Run tests**: `pnpm test`
- **Run a single test**: `pnpm test <test-name>`
- **Build for production**: `pnpm run build`
- **Lint**: `pnpm run lint`
- **Typecheck**: `pnpm run typecheck`

## Coding Patterns

- Follow the React best practices for component structure and state management.
- Use hooks for managing side effects and state in functional components.
- Prefer functional components over class components.
- Use context for global state management.

## Notes

- Ensure all code is tested and passes the lint and typecheck commands before committing.
- Use descriptive commit messages and follow the conventional commits guidelines.
- Keep the codebase modular and maintainable.

## Cursor Rules

- No Cursor rules found.

## Copilot Rules

- No Copilot rules found.
