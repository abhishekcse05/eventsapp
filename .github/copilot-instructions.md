# Events App Project Instructions

## Project overview

This repository is a small, three-tier Node.js events application:

- `events-api/` is an Express REST API backed by MariaDB. It also returns in-memory mock data when the database is unavailable.
- `events-website/` is an Express/Handlebars web application that calls the API over HTTP.
- `database-initializer/` creates the `events_db` database and seed tables/data.
- `kubeconfigs/` contains Kubernetes deployment and service manifests.
- `terraform/` contains an EKS configuration and a Terraform module that deploys the application.

Keep changes aligned with the existing CommonJS, callback/Promise, Express, Mocha, Chai, Sinon, and Supertest patterns. Do not introduce a framework or rewrite multiple components unless the task requires it.

## Working directories and commands

There is no root `package.json`. Run npm commands from the component directory being changed.

```bash
cd events-api && npm install
cd events-api && npm start
cd events-api && npm test

cd events-website && npm install
cd events-website && npm start
cd events-website && npm test

cd database-initializer && npm install
cd database-initializer && npm start
```

- The API listens on `SERVICE_PORT` or port `8082`.
- The website listens on `SERVICE_PORT` or port `8080`, and uses `SERVER` for the API base URL. Its default is `http://localhost:8082`.
- Start the API and website on separate ports when running both locally.
- Nock in the website tests assumes `SERVER=http://localhost:8082`; use the package scripts rather than ad hoc test commands.
- Stop local services on ports `8080` and `8082` before running tests if test startup reports `EADDRINUSE`.

## Architecture and data flow

- Keep HTTP routing in `events-api/server.js`.
- Keep SQL and mock-data behavior in `events-api/repository.js`.
- Preserve the API's fallback behavior: database connection failures and query failures should fall back to mock events rather than crashing the process.
- Keep web routes in `events-website/server.js` and rendered HTML in `events-website/views/`.
- The website should call the API with Axios; do not query MariaDB directly.
- Preserve the existing API contract: event objects include `id`, `title`, `event_time`, `description`, `location`, `likes`, and `datetime_added`; event detail objects include `comments`.
- Use `SERVER` for cross-service configuration and `DBHOST`, `DBUSER`, `DBPASSWORD`, and `DBDATABASE` for database configuration. Do not hard-code deployment service names or credentials in application code.

## Editing conventions

- Follow the style already present in the file being changed. Existing source uses `'use strict'`, 4-space indentation in API/repository code, CommonJS `require` imports, semicolons, and `var`/`const`/`async` as already used.
- Use parameterized SQL values. Do not interpolate request values into SQL strings.
- Preserve HTTP route names and form field names used by the Handlebars templates unless the task explicitly changes the contract.
- Use the layouts and partial structure under `events-website/views/`. Update `views/layouts/default.hbs` for shared layout changes and individual `.hbs` files for page-specific markup.
- Do not add secrets to Terraform variables, Kubernetes manifests, source files, or tests. Kubernetes credentials should continue to come from Kubernetes Secrets.

## Tests

- Add or update the nearest existing Mocha test for behavior changes.
- API route tests belong in `events-api/test/test-server.js` and repository behavior tests in `events-api/test/test-repository.js`.
- Website route/template tests belong in `events-website/test/test-server.js`; mock the API with Nock.
- Use Supertest for Express routes, Sinon for stubbing and spying, Chai for assertions, and Nock for website API calls.
- Test both success and failure paths when changing routes or database fallback behavior.
- Run the smallest relevant component test suite after an edit:

```bash
cd events-api && npm test
cd events-website && npm test
```

- Do not treat coverage output or stale dependency warnings as failures unless the test command also fails.
- Many server modules listen when imported. Be careful not to create duplicate listeners in tests or to export changes that break Supertest imports.

## Infrastructure

- Keep `kubeconfigs/` and `terraform/terraform-modules/events-app/` changes consistent. A Kubernetes manifest change may need a matching Terraform module change.
- Use port `8082` for the API service and port `8080` for the website container.
- Preserve the Kubernetes service names used for discovery:
  - API: `events-api-service`
  - Website: `events-web-svc`
  - MariaDB: `database-server-mariadb`
- Keep Terraform resource names, selectors, and container environment variable names aligned with the application code.
- Run `terraform fmt -check` and `terraform validate` in the relevant Terraform directory when Terraform files change.

## Change discipline

- Inspect the affected component and its tests before editing.
- Make surgical changes; do not commit `node_modules/`, `tmp/`, coverage output, `.env` files, or generated artifacts.
- Validate cross-component contracts after changing API routes or payload shapes.
- Preserve existing behavior unless the request explicitly defines a behavior change.
