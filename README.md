# GitHub Repositories Explorer

A small React + TypeScript app to search GitHub users and browse their repositories, built on the **GitHub GraphQL API**.

## Features
- Search GitHub users and pick one from the results
- List the selected user's repositories
- Typed GraphQL queries and hooks, generated from the GitHub schema

## Tech
- **React + TypeScript** (Create React App)
- **Apollo Client + GraphQL**, with **GraphQL Code Generator** for typed hooks
- **MUI** and styled-components for the UI
- **Testing:** Jest + React Testing Library (unit/integration), **Cypress** (end-to-end)
- **Quality:** ESLint, Prettier, Husky + lint-staged pre-commit hooks
- **CI:** GitHub Actions runs lint, unit tests and Cypress on every push and pull request
- Deployed on Vercel

## Run locally
```bash
npm install
# create .env.local with REACT_APP_GITHUB_ACCESS_TOKEN=<your GitHub token>
npm start
```
Tests: `npm test` · End-to-end: `npm run cypress:run:headless`
