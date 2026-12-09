# Architecture

Vista is a browser client for a personal media system. This document describes Vista's own responsibilities; the external APIs are contracts rather than Vista-owned services.

> **Status:** the architecture is design intent. The repository does not yet contain an application or validated integration tests.

## System boundary

```mermaid
flowchart LR
  U[User] --> V[Vista web app]
  V --> A[Catalog and search interface]
  V --> M[Authorized media interface]
  V --> E[Version and preferred-media interface]
  Auth[Authentication interface] -. protects requests .-> V
```

Vista owns presentation, navigation and browser-side interaction state. It treats the APIs as authoritative for catalog identity, search results, media access and available versions.

## Responsibilities

| Area | Vista responsibility | Outside Vista |
|---|---|---|
| Browsing | Timeline, album, tag and person views | Catalog storage and mutation |
| Search | Query forms, result presentation and filters | Structured and semantic search execution |
| Viewer | Photo and video controls, zoom, comparison and loading states | Media rendering, transcoding and delivery |
| Logical media | Present related originals and preferred edits as one item | Determine relationships and preferred version |
| Versions | List and compare returned versions | Create, revise and publish edits |
| Session | Follow the configured authentication flow | Credential validation and authorization |

## Client data flow

1. Establish an authenticated session.
2. Request bounded, paginated catalog or search results.
3. Render a list using server-provided stable media identifiers.
4. Request authorized thumbnails or preview media only for visible items.
5. Request media details and versions when the user opens an item.
6. Handle loading, empty, unauthorized, unavailable and retryable states explicitly.

Vista must not infer a file location from an identifier, a title or metadata. It receives an authorized media reference from the media interface.

## Logical media presentation

The UI should present related assets without flattening their differences:

- RAW and camera JPEG files may be shown as one logical item.
- A Live Photo needs explicit still/video pairing; the media identifier alone is not proof of a pair.
- A preferred edited image is displayed when supplied, while original and alternative versions remain inspectable.
- Published derivatives must not create duplicate gallery items unless the API explicitly presents them as separate media.

The exact relationship model is an API question and must not be reconstructed from filenames in the browser.

## Client constraints

- Use TypeScript models for API responses and reject invalid data at the boundary.
- Keep requests bounded and paginate or lazy-load large collections.
- Render on desktop and mobile and provide keyboard-accessible controls.
- Never request direct database or filesystem access.
- Never put private media, tokens or personal metadata into client logs.
- Keep backend secrets out of build-time and runtime browser configuration.

## Open questions

- Whether one base URL serves all interfaces or each interface has an independent origin.
- The stable identifier and relationship schema for logical media.
- Which image sizes, video codecs and byte-range behavior the browser can assume.
- How Live Photos, preferred versions and unavailable source files are represented.
- The retry, cache, offline and stale-data policies.
- Whether rendered comparison assets are precomputed or requested on demand.
