# Website deployment overview — devina.id

The public site is an Astro static website deployed from the `main` branch. The build uses `npm ci` and `npm run build`; the output directory is `dist/`.

The public repository contains the website source and public-facing technical documentation. Operational migration notes, deployment inventories, rollback procedures, and access details are maintained separately in a private workspace.

See [Security and Public Repository Boundary](../SECURITY.md) for the publication policy. Never include credentials or production access details in public files, issues, pull requests, commits, or logs.
