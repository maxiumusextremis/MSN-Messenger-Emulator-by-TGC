# MSN Messenger Emulator by TGC

Standalone Windows Live Messenger 8.1 / 8.5 (2006–2008) local web emulator and `.xml` / `.ple` chat log viewer in a single autonomous HTML file ([`MSN Messenger Emulator by TGC.html`](./MSN%20Messenger%20Emulator%20by%20TGC.html)).

## Deployment on Cloudflare Pages

1. Connect this GitHub repository in **Cloudflare Dashboard → Workers & Pages → Create → Pages → Connect to Git**.
2. Use the following build settings:
   - **Framework preset:** `None`
   - **Build command:** *(leave empty)*
   - **Build output directory:** `/`
3. Deploy — `index.html` automatically opens `MSN Messenger Emulator by TGC.html`.

## Local Usage (macOS / Windows / Linux)

Open `MSN Messenger Emulator by TGC.html` directly in any modern browser and drag & drop your `.xml` (Windows Live Messenger) or `.ple` (Messenger Plus! Live) log folders onto the window.
