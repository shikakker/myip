# myip — Modernization Roadmap

This is a Svelte/Vite network utility with a dedicated `src/`, static assets and pnpm lockfile.

## 10 tasks

1. Trace the exact source of IP/network data and document it.
2. Handle IPv4, IPv6, localhost, missing and malformed values.
3. Document proxy/CDN assumptions and avoid trusting arbitrary forwarded headers.
4. Minimize logging or persistence of network identifiers.
5. Add unavailable/error states rather than synthetic values.
6. Add tests for parsing and presentation edge cases.
7. Add CI for formatting, lint/type checks, tests and production build.
8. Review Svelte/Vite dependencies and upgrade from a reproducible baseline.
9. Improve responsive presentation, copyability and keyboard/screen-reader behavior.
10. Present it as a focused network utility with explicit privacy and accuracy boundaries.

## Portfolio value

Good as a small cross-framework artifact showing Svelte/Vite experience and disciplined handling of network-derived data.