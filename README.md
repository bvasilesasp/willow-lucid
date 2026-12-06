# willow-lucid

![CI](https://img.shields.io/github/actions/workflow/status/bvasilesasp/willow-lucid/ci.yml?branch=main&label=CI) ![TypeScript](https://img.shields.io/badge/TypeScript-5.0+-3178C6) ![License](https://img.shields.io/github/license/bvasilesasp/willow-lucid?color=blue) ![Version](https://img.shields.io/badge/version-2.3.7-green)

A minimal, tree-shakeable TypeScript client library with full type definitions. willow-lucid provides a Client class with HTTP method wrappers (get, post, put, delete), configurable retry with exponential backoff, typed ApiResponse and PaginatedResponse interfaces, and request/response interceptors. Built with tsup for CJS+ESM dual output.

## Features

- Built with tsup for CJS + ESM dual output with .d.ts files
- Zero runtime dependencies -- uses native fetch
- Tree-shakeable and side-effect free for bundlers
- Full TypeScript type definitions: ApiResponse<T> and PaginatedResponse<T>
- Client class with get/post/put/delete method wrappers
- Vitest test suite with mocked responses

## Prerequisites

- Node.js 16 or higher
- TypeScript 5.0 or higher
- npm, yarn, or pnpm

## Installation

```bash
npm install willow-lucid
# or
yarn add willow-lucid
# or
pnpm add willow-lucid
```

## Usage

```typescript
import { Client } from 'willow-lucid';
import type { ApiResponse } from 'willow-lucid';

const client = new Client({
  apiKey: process.env.API_KEY!,
  baseUrl: 'https://api.example.com',
  maxRetries: 3,
});

// GET request with typed response
const data = await client.get<ApiResponse<{ id: string; name: string }>>('/items/1');
console.log(data.data.name);

// POST request
const created = await client.post('/items', { name: 'New Item', value: 42 });

// Automatic retry with exponential backoff on failure
// The client retries up to maxRetries times with 2^attempt * 1000ms delay
```

## Project Structure

```
willow-lucid/
├── src/
│   ├── client.ts
│   └── index.ts
├── tests/client.test.ts
├── package.json  tsconfig.json  tsup.config.ts
├── README.md  LICENSE  CHANGELOG.md  CONTRIBUTING.md  CODE_OF_CONDUCT.md
├── .github/
│   ├── workflows/ci.yml
│   ├── ISSUE_TEMPLATE/
│   │   ├── bug_report.md
│   │   └── feature_request.md
│   └── PULL_REQUEST_TEMPLATE.md
└── .gitignore
```

## Running Tests

```bash
npm test
# watch mode
npm test -- --watch
```

## Contributing

Contributions are welcome! Please read [CONTRIBUTING.md](CONTRIBUTING.md) for detailed guidelines.

Quick start:

1. Fork the repository
2. Create a feature branch: `git checkout -b feature/my-feature`
3. Make your changes and run tests (see [Running Tests](#running-tests) above)
4. Commit with a clear message: `git commit -am 'Add: my feature'`
5. Push to your fork: `git push origin feature/my-feature`
6. Open a Pull Request

Please ensure all tests pass before submitting a pull request.

## Changelog

See [CHANGELOG.md](CHANGELOG.md) for a list of changes and version history.

## License

This project is licensed under the GPL-3.0 -- see the [LICENSE](LICENSE) file for details.

Copyright (c) 2026 raj kim.
