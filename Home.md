Welcome to the react-in-depth wiki!

# Getting Started

This repo contains lessons and learnings from the book, [React in Action](https://www.manning.com/books/react-in-action).

As well as a deep dive into Typescript patterns from the Udemy course, [Typescript: The Complete Developer's Guide](https://www.udemy.com/course/typescript-the-complete-developers-guide).

Prereqs:
- git and npm installed
- node.js version 12 or greater installed - https://nodejs.org/en/download
- IDE - suggest vscode - https://code.visualstudio.com

Source code:
- To get started, clone repo: `git clone https://github.com/React-in-Depth/react-in-depth.git`

Play in the browser:
- Book has a live view of lesson's source code at https://www.reactindepth.dev/browse

# React Stack

Five core layers of a common React stack:

1. Foundation layer (build tools, bundler, and so on) - Typescript, Next.js, Vite, Rollup
1. Data layer (data management and state flow) - Redux, React Context, Immer, XState
1. API layer (fetching libraries) - TanStack, Apollo, Relay, Axios, GraphQL
1. UI layer (UI libraries and CSS-in-JS libraries), Material UI, Emotion, Tailwind CSS, Storybook
1. Testing layer (unit, integration, and end-to-end testing) - React Testing Library, Jest, Mock Service Worker, Mocha, Cypress, Playwright, Puppeteer, Selenium

Optional layers include:

1. DX layer (info about developer experience tools) - ESLint, lint-staged, Prettier, React Developer Tools, Husky
1. Utility layer (various utility libraries) - Formik, React Aria, date-fns, React Virtualized

# Typescript

To use the latest versions of [axios](https://axios-http.com/docs/intro), we need to install the [@types/node](https://www.npmjs.com/package/@types/node) library: `npm install --save-dev @types/node`

Use npx tsx by running the following command: `npx tsx index.ts`

# Tools

- Diagrams: Use https://app.diagrams.net to open diagrams saved to file system.
- HTTP Client: Use Axios for a light-weight API client
- Fake Data: Use https://jsonplaceholder.typicode.com/guide
