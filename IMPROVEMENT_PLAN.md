# Completion plan

1. Establish upstream provenance before portfolio use. The Svelte project includes extensive Vercel brand artwork and a Vercel asset ZIP, so determine whether this is a copied example/brand exercise and document the exact personal contribution.
2. Define the actual product from `src` rather than the repository name. Inventory what `Card.svelte`, routes and supporting code really display; do not claim network diagnostics, precise geolocation or infrastructure tooling unless implemented.
3. Audit all Vercel/GitHub/Svelte artwork and the bundled `vercel-brand-assets.zip` for license/trademark/redistribution terms. Remove redundant packaged brand archives if they are not required at runtime.
4. Trace the source of every displayed network/request field. Clearly distinguish browser-visible data, platform-provided request metadata and static/demo values; provide graceful fallbacks outside Vercel or in local development.
5. Minimize exposure of request-derived metadata in the rendered page and logs. Only display fields necessary for the demo and document what, if anything, is stored or sent to third parties.
6. Improve user-facing semantics: label approximate/derived values accurately, add copy actions only where useful, handle unavailable values and avoid presenting provider headers as authoritative device/user identity.
7. Accessibility/responsive pass for cards/footer: semantic definition lists or tables for key/value data, keyboard-accessible copy controls, visible focus, contrast, text wrapping for long values and mobile layouts.
8. Reduce repository/runtime weight by removing duplicate PNG/WebP/AVIF/ZIP assets that are not consumed, while retaining source artwork only when licensing and maintenance value justify it.
9. Pin supported Node/pnpm/SvelteKit versions and add tests for data normalization/fallback rendering plus production build CI. Verify the app both with representative platform metadata and with no provider-specific fields.
10. Rewrite README as verified Svelte request/network-info demo documentation: provenance, exact displayed fields and sources, platform assumptions, data handling, brand-asset attribution, setup, screenshots and limitations.
