DIVA AI v1.0 — Upload-ready starter

WHAT THIS PACKAGE DOES
- Full-screen, face-to-face style interface using your supplied avatar image.
- Text chat UI.
- Browser speech recognition when supported by the browser.
- Browser text-to-speech.
- Cloudflare Worker backend wired to Workers AI using an AI binding.
- Chat history is held in page memory only; it is not saved permanently.

IMPORTANT LIMITATIONS
- This is an independent starter inspired by a live-avatar interaction pattern, not a copy of Nuance Labs' proprietary app, model, assets, or code.
- The supplied portrait is a still image. It does NOT animate, lip-sync, blink, or track the camera.
- Camera understanding and real-time full-duplex conversation are NOT implemented in this starter.
- Workers AI is available on Free and Paid Cloudflare plans, but inference is usage-metered. Check the current free allowance and pricing in your own dashboard before use; do not assume unlimited free use.
- Browser speech recognition support varies. iPad Safari may not expose the same speech recognition API as Chrome desktop. Text chat remains available.
- No API keys or secrets are included.

FILES
- public/index.html
- public/diva-avatar.jpeg
- src/worker.js
- wrangler.jsonc

DEPLOYMENT NOTE
This package uses a Cloudflare Worker with Static Assets and a Workers AI binding.
The simplest reliable deployment is through Wrangler (command line) or a Git-connected Worker build.
A static Pages drag-and-drop upload alone will publish only the frontend and will NOT run src/worker.js or connect AI.
If you only upload the public folder as static assets, the visual interface loads but /api/chat will not be connected.

DASHBOARD CONFIGURATION
If using Cloudflare dashboard to create a Worker:
1. Create a Worker named diva-ai.
2. Add a Workers AI binding named AI in Settings > Bindings.
3. Add static assets from the public folder using the Worker's Assets configuration.
4. Deploy src/worker.js as the Worker entrypoint.
5. Verify /api/health returns {"ok":true,"ai":true,"app":"DIVA AI"}.

The AI model ID in this build is @cf/meta/llama-3.1-8b-instruct-fp8-fast. Check the current Workers AI model catalog if Cloudflare changes availability.
