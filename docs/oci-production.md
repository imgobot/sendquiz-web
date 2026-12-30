# jihyuk-main deployment

Push to `main` or dispatch the production workflow on `main`. GitHub Actions uses the variable `MAIN_OCI_HOST` and secrets `MAIN_DEPLOY_KEY` and `MAIN_KNOWN_HOSTS`. The key can only invoke the release command for `/opt/services/sendquiz`. The server owns Compose, runtime configuration and Cloudflare Tunnel routing. No host port is published.

Actions publishes an ARM64 image to GHCR. The server pulls its digest, runs migrations on the managed MySQL database with the service environment, updates the web container and checks HTTPS. A failed rollout restores the previous image. Database migrations must remain backwards compatible.
