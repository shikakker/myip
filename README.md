# What Is My IP — Historical SvelteKit / Vercel Edge Example

Small historical SvelteKit experiment that displays the visitor's request IP address and Vercel-provided city metadata from an edge-rendered page.

The project is best treated as an **adapted / historical Vercel edge example**, not as a standalone geolocation platform or current production architecture.

## What the code does

The old SvelteKit request handler reads:

```text
event.clientAddress
x-vercel-ip-city
```

and returns them to the page as:

```text
ip
city
```

Conceptually:

```text
browser request
      |
      v
Vercel Edge / SvelteKit request handler
      |
      +-- clientAddress
      `-- x-vercel-ip-city
              |
              v
      rendered IP / city UI
```

There is no third-party geo-IP database, GPS lookup, browser geolocation permission, account system, database, or persistent visitor tracking implemented by the repository itself.

## Important: historical SvelteKit API

The source uses an older SvelteKit route style:

```js
export function get(event) {
  ...
}
```

with a comment referring to:

```text
RequestHandler
```

The package also uses historical / prerelease dependencies such as:

```text
@sveltejs/kit: next
@sveltejs/adapter-vercel: ^1.0.0-next.48
svelte: ^3.44.0
vite: ^2.9.14
```

Modern SvelteKit routing, request events, adapters, and Vercel integration have changed substantially since this code was written.

If the project is revived, migrate it to the current SvelteKit server-load / route-handler conventions instead of assuming this old handler will run unchanged.

## Historical Vercel build flag

The original README instructs developers to set:

```text
ENABLE_VC_BUILD=1
```

because the Vercel Build Output API was still beta at the time.

That is historical deployment guidance. Do not assume the flag is still required or meaningful in current Vercel / SvelteKit deployments.

## IP and city accuracy boundary

The displayed IP comes from the server request context and the city comes from a hosting-provider header.

That means:

- proxies / VPNs can change the apparent IP;
- city resolution is IP-based and approximate;
- corporate / mobile networks can resolve to a different location;
- missing provider headers can produce unavailable data;
- the result is not GPS location.

The application should not imply precise physical location from these fields.

## Privacy boundary

IP address and location metadata can be personal data depending on jurisdiction and usage.

The current sample simply renders request data and does not establish a database / tracking system. A production product that logs or profiles visitors should separately define:

- purpose;
- retention;
- access controls;
- analytics behavior;
- consent / notice where required;
- deletion policy.

## Tech stack

- Svelte 3
- historical SvelteKit prerelease stack
- Vite 2
- `@sveltejs/adapter-vercel`
- Vercel Edge Functions / provider request metadata

## Local development

```bash
git clone https://github.com/shikakker/myip.git
cd myip
npm install
npm run dev
```

Local development may not provide the same production request IP / `x-vercel-ip-city` metadata that Vercel injects at the edge.

Build:

```bash
npm run build
```

The old repository instructions also mention prebuilt Vercel deployment and `ENABLE_VC_BUILD`; verify all current platform commands before using them today.

## Upstream / example boundary

The project structure and original README are characteristic of the early Vercel SvelteKit Edge Functions example period.

For portfolio use, present it as a **small edge-computing / request-metadata experiment**, not as an original large geolocation product.

Preserve the upstream framework / example license and notices where applicable.

## Current status

**Historical SvelteKit edge geolocation example.** Request IP and provider city metadata are the core functionality. The code uses old prerelease SvelteKit / Vercel conventions and should be migrated before current production use.

## License

Verify the repository and upstream example licenses for the exact historical source version before redistribution.