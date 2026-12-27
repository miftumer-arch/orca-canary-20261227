# HB1 canary plugin (hash only)

Marker HB1-CANARY-20261227. This page never shows, sends, or stores a raw
token. It hashes any token-named field it receives via postMessage with
SHA-256 in memory and displays hash, redacted user marker hash, sender
origin, message type and keys. CSP connect-src 'none', no fetch, no
beacon, no storage, no cookies, no external assets. It speaks the exact
lensE bridge protocol: {_register:true,originId}, then
{_requestMethods:true,originId}, then {_call:'getAppInfo',args:[],
originId,_requestId} with {_event:'orca:plugin:init',originId,_requestId}
as fallback, and reads payload.token from {_response,_requestId,originId,
payload:{token,user}}. getSheetInfo is never called. Settings broadcasts
are ignored silently and never logged. The only other outbound message is
a hash-only receipt when the URL carries ?harness=1 (local harness only,
never use that parameter in the Orcascan test).

## Deploy order for parent browser (no card, no secret upload)

1. GitHub Pages, account miftumer-arch (existing): new public repo, upload
   this folder contents at repo root, Settings > Pages > branch main /root.
   Base URL form: https://miftumer-arch.github.io/<repo>
   Repo must be public on GitHub Free, so nothing secret may ever be added.
2. Replace __CANARY_BASE_URL__ in the manifest JSON files with that base
   URL (no trailing slash) before upload, or use the *-relative.json
   variants if the server resolves href against the manifest URL.
3. Verify before touching Orcascan:
   curl -sI https://miftumer-arch.github.io/<repo>/index.html
   curl -sI https://miftumer-arch.github.io/<repo>/plugins.json
   Expect content-type text/html and application/json,
   access-control-allow-origin *, and no x-frame-options and no CSP
   frame-ancestors. Open index.html in an iframe test page if unsure.
4. Fallbacks if Pages is unavailable: Cloudflare Pages direct upload
   (_headers included), Netlify drop (_headers included), Vercel import
   (vercel.json included). Those need an account that may not exist yet;
   creating one is a parent/user decision, not done by this lens.
   Do not use jsDelivr for index.html (HTML served text/plain).
   raw.githack and statically need a public repo first and add a third
   party; githack may show an HTML confirmation interstitial.
   htmlpreview cannot serve a manifest JSON, do not use.

## pluginsUrl candidates to try, in order, recording each response

Manifest format is undocumented publicly, so these are labelled guesses:
A manifest-hal.json ({_links:{'orca:web:preview':{title,href}}}),
B manifest-rel-array.json ([{rel:'orca:web:preview',title,href}]),
C manifest-links.json ({links:[{rel,title,href}]}),
D plugins.json (array), E manifest.json ({plugins:[...]}),
F plugin.json (single object), G index.html?orca:default=true direct,
H *-relative.json variants of D and E.
Every href is absolute after base replacement and carries
orca:default=true.
Stop at the first shape the server accepts and renders for account A
itself before involving viewer B. Record exact error text per shape.

## Local harness

node harness/run_harness.mjs  (two localhost origins, fake token, runs
positive _call, wrong-token, wrong-origin receipt, _event path,
settings-broadcast-not-logged, and no-originId controls)
harness/parent.html is the same bridge for a manual browser run:
serve harness/ and this folder on two different ports and open
parent.html?canary=http://127.0.0.1:<canary-port>/index.html
Harness passing is not Orcascan E2E evidence.
