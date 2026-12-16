# Vista

Vista is a responsive web UI for browsing and searching a personal media catalog on desktop and mobile.

> **Status:** design and documentation only. The application has not been scaffolded, its framework and implementation language have not been selected, and no runtime behavior has been validated.

## Planned scope

- Browse media by timeline, album, tag and person.
- Run structured and semantic searches.
- View photos, videos, logical RAW/JPEG pairs and Live Photos.
- Show a preferred edited image plus available virtual versions for comparison.
- Use paginated, lazy-loaded results and accessible controls.

These are design goals, not implemented or tested features.

## Project boundaries

Vista presents data and coordinates user actions through authenticated REST interfaces. It does not:

- read catalog databases or files directly;
- implement photo editing, analysis or search indexing;
- own the authoritative media catalog;
- expose raw filesystem paths;
- embed backend credentials or private tokens in browser code.

## Documentation

- [Architecture](docs/ARCHITECTURE.md) — responsibilities, data flow and client boundaries.
- [Browser API contract](docs/API.md) — the interfaces Vista expects from external APIs.
- [Deployment](docs/DEPLOYMENT.md) — hosting, configuration and security constraints.

## Open implementation questions

- Exact REST routes, payloads, pagination, errors and OpenAPI version.
- Authentication and session lifecycle.
- Media delivery, range requests, transcoding and Live Photo playback.
- Whether native thumbnails can be reused safely; otherwise Vista needs a derived-thumbnail interface.
- How logical media grouping and stable identity are represented in the API.

There is no development, build or test command yet. This README must be updated when the application scaffold exists.
