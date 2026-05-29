# duoedjxApp

## CI/CD Pipeline

This project uses GitHub Actions for continuous integration and deployment.

### CI Workflow (`.github/workflows/ci.yml`)

Triggered on every push to `main` and on pull requests targeting `main`.

| Job   | Description                                      |
| ----- | ------------------------------------------------ |
| Lint  | Runs `npm run lint` to check code quality        |
| Build | Installs dependencies and builds the project     |
| Test  | Runs `npm test` across Node.js 18, 20, and 22   |

### CD Workflow (`.github/workflows/cd.yml`)

Triggered on pushes to `main` and manually via `workflow_dispatch`.

| Job        | Description                                                  |
| ---------- | ------------------------------------------------------------ |
| Staging    | Deploys to the staging environment (auto on merge to main)   |
| Production | Deploys to production after staging succeeds (requires approval) |

### Setup

1. **Environments** -- Create `staging` and `production` environments in your GitHub repo settings. Add required reviewers on `production` for manual approval before deploying.

2. **Secrets** -- Add deployment secrets (e.g. `VERCEL_TOKEN`, AWS credentials, Docker registry credentials) under each environment in **Settings > Environments**.

3. **Deployment commands** -- Update the placeholder `run` steps in `cd.yml` with your actual deployment commands (Vercel, AWS, Docker, Kubernetes, etc.).

### Customization

- **Node.js version**: Change the `node-version` fields in the workflow files.
- **Test matrix**: Edit the `strategy.matrix.node-version` array in `ci.yml`.
- **Branch triggers**: Modify the `on.push.branches` and `on.pull_request.branches` arrays.
- **Caching**: The workflows use `actions/setup-node`'s built-in npm cache.
