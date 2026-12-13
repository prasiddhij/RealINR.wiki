
## GitHub Pages Deployment

REALINR publishes its static frontend from the `docs/` directory.

The deployment workflow is:

`.github/workflows/deploy-pages.yml`

### Deployment Steps

1. Open repository Settings.
2. Navigate to Pages.
3. Select GitHub Actions as the deployment source.
4. Push the relevant changes to the configured branch.
5. Verify the GitHub Actions deployment workflow.
6. Visit the published application.

Live application:

https://prasiddhij.github.io/RealINR/

## Cloudflare Worker Deployment

The Cloudflare application is deployed independently.

Local deployment commands:

\`\`\`bash
npx wrangler login
uv sync
uv run pywrangler deploy
\`\`\`

The deployment workflow requires appropriate Cloudflare credentials stored securely as repository Actions secrets.

## Monitoring

REALINR includes a scheduled monitoring workflow.

The monitoring process checks:

- GitHub Pages availability.
- Frankfurter API availability.
- HTTP response status.
- Response latency.
- Basic content and response-schema checks.
- Returned exchange-rate date.

These checks are operational smoke tests, not service-level guarantees or validation of provider pricing.

## Maintenance

Recommended maintenance activities include:

- Reviewing dependency updates.
- Monitoring GitHub Actions.
- Checking deployment status.
- Reviewing provider evidence.
- Maintaining regression tests.
- Updating technical documentation.
- Reviewing security reports.
