## Overview 
This document outlines the required coding standards and version control procedures for all projects developed by the development team. Adherence to these standards is mandatory for all code contributions.

> [!Important]
> The core philosophy behind these standards is:<br>
> - **Readability**: Code should be easy to read and understand (time is mostly spent reading rather than writing code).<br>
> - **Maintainability**: Code changes should be safe, predictable, and simple to implement.<br>
> - **Consistency**: A consistent style simplifies collaboration and reduces mental overhead. <br>
> - **Performance**: Code should be efficient, though not at the expense of clarity.

*This document is evolving*

## Table of Contents
- [Naming Conventions](#naming-conventions)
- [Formatting and Layout](#formatting-and-layout)
- [Comments and Documentation](#comments-and-documentation)
- [Architecture and Design Principles](#architecture-and-design-principles)
- [Error Handling](#error-handling)
- [Testing](#testing)
- [Security](#security)
- [Directory Structure/Layout](#directory-structurelayout)
- [Git Workflow and Version Control](#git-workflow-and-version-control)
  - [Branching Model](#branching-model)
  - [Feature Development](#feature-development)
  - [Release Management](#release-management)
  - [Hotfixes](#hotfixes)
- [Commit History and Hygiene](#commit-history-and-hygiene)
  - [Pull Request Requirements](#pull-request-requirements)
  - [Commit Messages (Conventional Commits)](#commit-messages-conventional-commits)
  - [Merge Strategy](#merge-strategy)
- [Automated Tools and Enforcement](#automated-tools-and-enforcement)
- [Best Practices](#best-practices)
  - [Backend](#backend)
  - [Frontend](#frontend)
  - [Unit/Integration Test](#unitintegration-test)

---
## General Coding Rules

### Naming Conventions
- **Variables and Functions:** Use `camelCase` names (e.g., `let myVariable`, `function calculateTotal`) and names should be description.
- **Constants:** Use `UPPER_CASE` for global, unchangeable constants (e.g., `const MAX_SIZE = 100`).
- **Classes and Constructors:** Use `PascalCase` for class names (e.g., `class MyClass {}`).
- **Booleans**: Names may start with can, is, has, or should (e.g., isValidUser).
- **Files:** Use `kebab-case` for file names (e.g., `my-component.js`).

### Formatting and Layout
- **Indentation:** Use 4 spaces for indentation.
- **Line Length**: Favour short length methods (_if it is long, consider refactoring or extracting methods from it_)
- **Semicolons:** Use semicolons at the end of statements.
- **Quotes (Frontend):** Use single quotes for strings.
- **Spacing**: Use spaces around binary operators (+, =, ==). No spaces between a function name and its parentheses (myFunction()).

### Comments and Documentation
- **Focus**: Comments should explain why a piece of code exists or the intent of a complex algorithm does, not simply restate the what.
- Avoid obvious comments.
- **API Documentation**: All public classes, functions, and complex modules must have docstrings/comments describing purpose, arguments (type, description), and return value

### Architecture and Design Principles
- [**SOLID**](https://en.wikipedia.org/wiki/SOLID "External: Read more about SOLID principles in wikipedia"): Keep SOLID principles in mind so as to create maintainable, scalable, and flexible code.
- If a file exceeds 500 lines, consider refactoring it into smaller, more focused modules

### Error Handling
- Use `try...catch` blocks for handling exceptions.
- Use custom, descriptive exceptions/errors instead of generic ones (e.g., UserNotFoundException).
- Always log exceptions at the point of catching, including a stack trace and relevant context.
- Log errors to a logging service.
- Avoid "swallowing" errors (catching an exception and doing nothing).
- Provide user-friendly error messages.

### Testing
- Write unit/integration tests for all new features.
- Aim for 80% code coverage.
- Use a testing framework like Jest or Mocha for frontend, NUnit for C# projects.

### Security
- Sanitize all user input.
- Use parameterized queries to prevent SQL injection.
- Store passwords securely using a hashing algorithm.
- Store application variables in key vault

### Directory Structure/Layout
- **Feature-Based:** Organize files by feature rather than by type (e.g., `src/features/auth/` instead of `src/components/auth/`, `src/pages/auth/`).
- **Clear Naming:** Use descriptive names for folders and files that clearly indicate their purpose.
- **Flat Structure (when appropriate):** Avoid deep nesting of directories. A flatter structure can improve readability and navigation.
- **Separate Concerns:** Keep related files together and separate unrelated ones. For example, place tests alongside the code they test.
- **Configuration Files:** Keep project-level configuration files (e.g., `package.json`, `tsconfig.json`, `vite.config.ts`) at the root of the project.
- **Public Assets:** Store static assets (images, fonts) in a designated `public` or `assets` directory.
- **Documentation:** Maintain a `docs` directory for project documentation, including API documentation, setup guides, and architectural decisions.

---

## Git Workflow and Version Control
Effective use of Git is critical for team collaboration and project stability. All projects must adhere to the following workflow rules, based on the Git Flow branching model.

### Branching Model
| Branch | Purpose | Source Branch | Merges Allowed |
| :--- | :--- | :--- | :--- |
| _master_ | Prod-Ready (Deployment Target) | N/A | release, hotfix (via [PR](# "Pull Request")) |
| _main_ | Latest Integrated Code | N/A | _<feature_branch>_, hotfix (via [PR](# "Pull Request")) |
| _<feature_branch>_ | New feature branch | _main | hotfix, _main_ , tagged commit on _master_ (via rebase strategy) |

### Feature Development
- Branch Creation: Branch off _main_.
- Naming Convention: Use <developer_name>/feature/<short-description> or feat/<WORKITEM-ID>-<description> (e.g., feature/user-profile-update).
- Completion: Merge back into _main_ via a Pull Request (PR).

### Release Management
- Release Branches: Used for final testing and minor fixes before a production deployment.
- Creation: Branch off _main_.
- Naming: release/<version-number> (e.g., release/1.0.0).
- Process: Merge into _master_ (with a version tag) and then immediately merge into _main_.

### Hotfixes
- Hotfix Branches: Used to quickly patch critical bugs in the main (production) branch.
- Creation: Branch off _master_.
- Naming: hotfix/<version-number> (e.g., hotfix/1.0.1).
- Process: Merge into _master_ (with a version tag) and then immediately merge into _main_.

---

## Commit History and Hygiene

### Pull Request Requirements
- All merges into _main_ or _master_ must use a [PR](# "Pull Request").
- A minimum of one (1) reviewer approval is mandatory before merging.

### Commit Messages (Conventional Commits)
Commit messages must be clear, descriptive, and follow this structure: type(scope): subject
| Type | Description |
| :--- | :--- |
| _feat_ | A new feature |
| _fix_ | Bug fix |
| _refactor_ | A code change that is neither a feature nor a fix. |
| _docs_ | Documentation only changes. |
| _chore_ | Routine maintenance, build updates, or dependency bumps. |

- Subject: Max 50 characters. Must be in the imperative mood (e.g., "Add user profile endpoint," not "_Added_ user profile endpoint").
- Body (_**Optional**_): Use to explain why the change was made.

### Merge Strategy
- **Squash Merging** is the preferred strategy when merging feature branches into _main_. This keeps the _main_ history clean and feature-focused.

---

## Automated Tools and Enforcement
> [!Important]
> Compliance with these standards will be enforced using automated tools integrated into the development environment and the CI/CD pipeline<br>

| Tool | Purpose | Status |
| :--- | :--- | :--- |
| Linter (e.g., ESLint, Pylint) | Enforces style, structure, and catches common errors. | _**Required**_ |
| Formatter (e.g., Prettier, Black) | Automatically standardises code style (spacing, line breaks, etc.). | _**Required**_ |
| Git Hooks (e.g., Husky) | Runs Linter/Formatter pre-commit to prevent non-compliant code from being committed. | _**Strongly Recommended**_ |

---

## Best Practices

### Backend
- **API Design:** Follow RESTful principles for API design. Use consistent naming conventions for endpoints.
- **Relational Database:** Use an Object-Relational Mapper (ORM) to interact with the database. Use database migrations to manage schema changes.
- **NoSQL Database:**
    - **Data Modeling:** Design your data models based on the access patterns of your application. Denormalization is common and often encouraged.
    - **Indexing:** Use indexes to improve query performance. Avoid indexing fields with low cardinality.
    - **Querying:** Use the appropriate query language for your database. Avoid full-text searches on large datasets without proper indexing.
    - **Scalability:** Choose a NoSQL database that can scale horizontally. Use sharding to distribute data across multiple servers.
- **Performance:** Use caching to improve performance. Use asynchronous operations for long-running tasks.
- **Scalability:** Design stateless services that can be easily scaled horizontally.
- **Configuration:** Store configuration in environment variables or key vault. Do not hardcode configuration values in the code.
- **Logging:** Use structured logging to make logs easier to search and analyze.

### Frontend
- **Component-Based Architecture:** Design UI using reusable components. Each component should have a single responsibility.
- **State Management:** Use a predictable state management library (e.g., Redux toolkit, Zustand, React Context API) for complex applications.
- **Performance Optimization:**
    - Lazy load components and routes.
    - Optimize images and other assets.
    - Use virtualization for long lists.
- **Accessibility (A11y):** Ensure your application is accessible to all users, including those with disabilities. Use semantic HTML and ARIA attributes.
- **Responsive Design:** Design for various screen sizes and devices using CSS media queries or responsive frameworks.

### Considerations when developing in React.js with TypeScript<br>
- **Typing Props:** Always define types for component props using TypeScript interfaces.

  ```typescript
  interface MyComponentProps {
    name: string;
    age?: number;
  }

  const MyComponent: React.FC<MyComponentProps> = ({ name, age }) => {
    // ...
  };
  ```

- **Custom Hooks:** Encapsulate reusable logic in custom hooks.

  ```typescript
  import { useState, useEffect } from 'react';

  function useFetchData<T>(url: string): T | null {
    const [data, setData] = useState<T | null>(null);

    useEffect(() => {
      fetch(url)
        .then(res => res.json())
        .then(data => setData(data));
    }, [url]);

    return data;
  }
  ```

- **Memoization:** Use `React.memo`, `useMemo`, and `useCallback` to prevent unnecessary re-renders.

  ```typescript
  const MemoizedComponent = React.memo(({ prop1, prop2 }) => {
    // ...
  });

  const memoizedValue = useMemo(() => computeExpensiveValue(a, b), [a, b]);
  const handleClick = useCallback(() => {
    // ...
  }, [dependency]);
  ```

- **Strict Mode:** Use React's `StrictMode` during development to highlight potential problems.

  ```typescript
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <React.StrictMode>
      <App />
    </React.StrictMode>
  );
  ```

### Unit/Integration Test
> [!Tip]
> Tests are part of the system not an overhead.

- They should be treated with the same care as the rest of the code. Refactor tests to improve them the same way as you would the rest of the code.
- Unit/integration tests should be subject to peer review the same as the rest of the code.
- Unit/integration test names should clearly describe what the test is seeking to do and should use words such as Will or Can.<br> 
> e.g. CanAddTwoNumbers rather than Should or Shall <br>e.g. ShouldAddTwoNumbers. <br>The former suggests a stronger intent to the reader.

- Each test must be atomic.  A test harness tests one thing and one thing only and must not be dependent on other tests.
- Structure the test so that the act, arrange and assert sections are self-explanatory without adding comments that say “Act”, “Arrange” and “Assert”. The test should flow naturally from setup to assertion so that another developer can read the test.
- Testing asynchronous code is possible but ask yourself - _"Is asynchronous code a part of the domain of the application or an external concern?"_
- Keep tests small. In most tests, this is usually unachievable. It is however, desirable. Tests with complex setup can have the setup code moved to functions to keep the body of the test to a minimum.
- Use mocks, fakes and stubs to impersonate external dependencies where necessary.<br>Avoid having a mock return a mock, it can lead to messy, hard to understand code.
- If you really must return a mock from a mock, hide the implementation in a method to avoid cognitive load on the reader.

---

[Home](.) &nbsp;[⬆️](#overview) 