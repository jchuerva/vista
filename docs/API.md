# Browser API contract

This document defines Vista's expected REST interface. The routes below are proposed examples from the design, not existing or tested endpoints. Exact names and schemas remain open until an OpenAPI contract is agreed.

## Common requirements

- Requests use HTTPS and the configured API origin.
- Authentication is required for catalog, search, metadata and media requests.
- Responses provide stable media identifiers; raw filesystem paths are not valid references.
- List and search operations are bounded and paginated.
- Filters and sort fields use documented types and values.
- Errors distinguish invalid requests, unauthorized access, missing resources, conflicts and temporary failures.
- Long-running operations expose explicit job or status references when used by the UI.
- Browser requests and API CORS policy must allow the deployed Vista origin.

The authentication mechanism, token location, session renewal and authorization failure format are not selected.

## Proposed endpoint families

| Interface | Candidate read operations | UI use |
|---|---|---|
| Catalog | `GET /media`, `GET /media/{id}`, `GET /albums`, `GET /tags`, `GET /people` | Browse and detail views |
| Search | `POST /search/structured`, `POST /search/semantic`, `POST /search/hybrid`, `POST /search/similar` | Search and similarity results |
| Analysis metadata | `GET /media/{id}/analysis` | Optional enrichment details and index state |
| Media delivery | `GET /media/{id}/thumbnail` plus an authorized preview/original reference | Lists, viewer and video playback |
| Versions | `GET /media/{id}/versions`, `GET /media/{id}/preferred`, `GET /versions/{id}` | Preferred image and comparison |
| Status | `GET /analysis/status`, `GET /index/status` | Optional system status display |
| Version actions | `POST /versions/{id}/render`, `POST /versions/{id}/publish` | Possible future actions; not committed to the initial UI |

Do not treat candidate route names as a compatibility promise. Vista must consume the eventual OpenAPI document rather than creating its own schema.

## Response expectations

Vista needs enough information to:

- identify a stable logical item and, when relevant, its related originals;
- distinguish image, video and still/video pairs;
- obtain authorized thumbnail and viewer media references;
- render pagination, ordering and total-result state without requesting all records;
- show tags, people, albums and available analysis metadata;
- identify a preferred version and compare other returned versions;
- report an unavailable resource without leaking an internal path.

Exact JSON fields, error bodies, media URL lifetime and version metadata are intentionally unspecified until the API is implemented and validated.

## Validation still required

The integration must be tested with an isolated fixture catalog for:

1. expired or denied authentication;
2. empty, partial and multi-page responses;
3. structured and semantic searches with bounded filters;
4. missing, slow and invalid media;
5. logical RAW/JPEG and Live Photo relationships;
6. preferred and multiple version responses;
7. temporary failures and job/status transitions, if asynchronous actions enter the UI.

No endpoint or browser integration is currently implemented or tested.
