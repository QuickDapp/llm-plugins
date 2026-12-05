---
name: write-code
description: Write code that adheres to QuickDapp project conventions and best practices.
---

When writing or modifying code in a QuickDapp project, follow these steps:

## 1. Load project conventions

- Read the project's `CLAUDE.md` file to understand project-specific conventions and guidelines.
- Read the project's `package.json` to determine the QuickDapp version.

## 2. Fetch version-specific documentation

- Attempt to fetch documentation from `https://quickdapp.hiddentao.com/docs-versions/{version}/llms.txt`, where `{version}` is the QuickDapp version from `package.json`.
- If the version-specific URL fails (404 or other error), fall back to `https://quickdapp.hiddentao.com/llms.txt`.
- Use the fetched documentation as additional context for conventions and API usage.

## 3. Detect variant

- Check `package.json` for `@quickdapp/web3` or similar Web3-related dependencies to determine if this is a Web3 variant.
- If Web3 variant is detected, apply the additional Web3 conventions below.

## 4. Core conventions

Always adhere to these conventions when writing code:

- **TypeScript**: All code must be written in TypeScript with strict mode enabled.
- **DrizzleORM**: Use DrizzleORM for all database access. Define schemas in the `src/db/schema/` directory. Use relational queries where appropriate.
- **GraphQL schema-first**: GraphQL types are defined in `.graphql` schema files. Resolvers implement the schema, not the other way around.
- **React components**: Use named exports for all React components (no default exports). Place components in `src/components/`.
- **Configuration**:
  - Server-side config: import from `serverConfig` (defined in `src/config/server.ts`)
  - Client-side config: import from `clientConfig` (defined in `src/config/client.ts`)
  - Never import `serverConfig` in client-side code.
- **Styling**: Use Tailwind CSS for styling. Follow the existing theme/design token patterns.
- **Error handling**: Use the project's error handling patterns. Check `CLAUDE.md` for specific error handling conventions.
- **Testing**: Write tests using the project's test framework. Follow existing test patterns and file naming conventions.

## 5. Web3-specific conventions (if Web3 variant detected)

- **Wallet connection**: Use the project's existing wallet connection hooks and providers.
- **Contract interactions**: Use the established patterns for reading from and writing to smart contracts.
- **Chain configuration**: Use the project's chain config rather than hardcoding chain IDs or RPC URLs.
- **Transaction handling**: Follow the project's transaction lifecycle patterns (pending, confirmed, failed states).

## 6. Validate before proceeding

Before writing code, check for potential convention violations:

- If the planned code would deviate from any convention listed above or in `CLAUDE.md`, flag the violation to the user.
- Explain what the convention requires and what the proposed code would do differently.
- Ask the user for explicit confirmation before proceeding with code that violates conventions.
- If the user confirms the deviation, proceed but add a brief inline comment noting the intentional deviation.
