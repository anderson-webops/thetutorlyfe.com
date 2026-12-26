# Coding Standard for The Tutor Lyfe

This project adapts the shared Sites coding standard to its Nuxt and Express code. Its existing ESLint, TypeScript, test and deployment checks are authoritative for formatting and correctness. Apply these guidelines to new and substantially edited code without reformatting unrelated files.

## Names and organization

- Use descriptive `camelCase` for JavaScript and TypeScript functions and variables, `PascalCase` for Vue components and types, and `UPPER_SNAKE_CASE` for fixed module constants where the surrounding code uses that convention.
- Name routes for their URLs and group related logic with its feature. Keep UI in `front-end/src`, the Express API in `back-end/src`, and shared build and deployment utilities in their existing directories.
- Prefer small, focused modules with explicit imports and exports. Keep browser and server code separate. Preserve the same-origin `/api` boundary and existing production adapters.
- Use named values for business rules, prices, time windows and limits. Keep them near their source of truth. Avoid duplicating values across frontend and backend.

## Readability

- Explain intent, security boundaries and nonobvious calculations in comments. Keep comments accurate. Clear names and straightforward control flow need no repeated commentary.
- Keep functions and sections focused. Break up a large file along real feature boundaries when the change can be tested without altering behavior.
- Use `const` for bindings that do not change. Treat unexpected states explicitly, including a meaningful `default` in switches where appropriate.
- Do not leave debugging output in shipped code. Use the project's established logger and error handling.

## WebStorm and repository formatting

- The local WebStorm defaults use tabs, smart tabs, a 140-column visual guide, semicolons for JavaScript and TypeScript, and trailing commas in multiline declarations. Keep those preferences where they agree with a file's existing style.
- This repository's ESLint and formatters determine the committed result. Follow existing Nuxt/Vitesse formatting in frontend files and the shared monorepo configuration at the root and in the API. Preserve current indentation in a file rather than creating style-only diffs.
- WebStorm's project inspection profile enables ESLint. Run `npm run validate` for application changes. Formatting alone is not a substitute for the type, test, build and deployment-output checks.

## Compatibility

Preserve public routes, request and response shapes, accessibility semantics, deployed configuration and release gates when refactoring. Compare behavior before and after moving code. Keep implementation comments out of visitor-facing copy.
