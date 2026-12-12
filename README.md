# Civic Bridge

[myposition.us](https://myposition.us/) helps people write a message once and route it to their U.S. House member and both U.S. senators.

## What the receipt means

Each office has its own contact process. The service looks up the district, identifies the offices and selects a route for each one. A route can require the writer to finish on the office’s own site. A prepared message and a confirmed submission are different states, and the receipt keeps them separate.

The production service uses Python and FastAPI. The implementation and office-specific routing rules are private.

## Verify the public service

These read-only checks don’t contact a congressional office.

- [Health check](https://myposition.us/healthz) reports the service status.
- [Sitemap](https://myposition.us/sitemap.xml) lists the public pages.
- [Crawl policy](https://myposition.us/robots.txt) points to the sitemap and excludes API routes.
- [Privacy policy](https://myposition.us/privacy) explains how the service handles information.

See the [MIT license](LICENSE) for this case study.
