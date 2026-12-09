# Deployment

Vista is intended to deploy as a browser application behind authenticated HTTPS. No application build or deployment pipeline exists yet.

## Deployment boundary

- The deployed client may call configured catalog, media and version API origins.
- The browser must never receive database files, raw filesystem paths or direct file-share access.
- Private catalog access must remain behind authenticated services; Vista cannot bypass those controls.
- Backend credentials, signing keys and service tokens must not be included in JavaScript, public environment files or build artifacts.
- Media is loaded only through an authorized API or other approved authorized delivery mechanism.

## Configuration

The application will need non-secret public configuration for:

- one or more API base URLs;
- the selected authentication client flow;
- allowed media origins, if they differ from the API origin;
- the application URL used for CORS and redirects.

The exact configuration mechanism, deployment host and environment promotion process are open.

## Network and security

- Serve the UI over HTTPS.
- Require authentication before exposing private catalog views or media.
- Configure CORS for the actual Vista origin rather than unrestricted access.
- Avoid logging private images, metadata, authorization headers or tokens.
- Keep request sizes and result counts bounded.
- Review third-party scripts, analytics and browser storage because they may process private library metadata.

Content Security Policy, cache behavior, redirects and session storage need an explicit deployment decision before production use.

## Release checks

Before a release, verify:

1. A production build contains no secrets.
2. The configured origin and redirects work with the selected authentication flow.
3. Expired sessions return to a usable authentication state.
4. Catalog and search pagination, loading and error states work on supported screen sizes.
5. Thumbnails, original/preview media and video playback use authorized references.
6. Basic keyboard navigation and accessible viewer controls work.
7. CORS, CSP and cache headers match the actual deployment.

These are required checks for a future implementation, not completed validation.

## Open operational questions

- Production hosting provider, domain and release mechanism.
- Public or private network reachability.
- Authentication provider and session duration.
- Media caching, CDN use and authorization strategy.
- Browser compatibility and supported codec matrix.
- Monitoring and error reporting that do not collect private content.
