# Aye Map

Interactive map showing "Aye" usage across Irish counties, based on r/ireland data.

![aye map](./aye-map.svg)

## Quick Start

```bash
npx serve
```

Then open http://localhost:3000/aye_map.html


## Why a server?

The page fetches `ireland.svg` via JavaScript. Browsers block `fetch()` on `file://` URLs (CORS), so you need HTTP.
