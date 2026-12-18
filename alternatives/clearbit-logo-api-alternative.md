# Clearbit Logo API alternative: BrandPulse

The Clearbit Logo API (`logo.clearbit.com`) has been shut down. BrandPulse is a one-line replacement.

## Change one URL

```
Before: https://logo.clearbit.com/stripe.com
After:  https://brands.axo.nz/api/public/logo/stripe.com
```

## What stays the same

- The company domain goes in the path and an image comes back.
- No key is needed for logo URLs; they work in `<img>` tags.
- `Access-Control-Allow-Origin: *` and a 24-hour cache header.

## What is different

- Domains BrandPulse has not seen are collected on demand, usually within a minute. The first request may return `202` with `retry_after`, so add an `onerror` fallback to the image.
- `size` and `greyscale` parameters are not supported; logos are served at original size, so scale them with CSS.
- More than a logo: brand colours and company basics (name, description, industry, headquarters) through the API and the MCP server.

## Cost

Logo URLs are free. JSON lookups with an API key: the first 5,000 each month are free, then prepaid credits at $0.005 a call or less.

## Links

- Migration guide: https://brands.axo.nz/clearbit-logo-api-alternative
- Try a domain without signing up: https://brands.axo.nz/logo-lookup
- MCP server for AI assistants: https://brands.axo.nz/docs/mcp
- Get a free API key: https://brands.axo.nz/auth
