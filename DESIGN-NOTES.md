# Zotiak.Ai — design notes (deployed 2026-12-10)

Deployed page: the "work order" version — one self-contained `index.html`, no build step.

- **Subject:** Zotiak.Ai as Brent's work showcase *and* consulting front door. Visitor: a small
  business owner or ops lead with one expensive manual job; secondary reader: a hiring manager or
  peer checking that the work is real. One job of the page: send one email describing that job.
- **Signature:** the hero is a physical work order — paper ticket, punched edge, line items
  01–04 and a red rubber stamp "PAID ON DELIVERY". The pricing model (fixed initial fee, then
  payment on delivery per milestone) is the page's main idea, so it is an object, not a table.
- **Palette:** ground `#EAE9E2`, panel `#F7F6EF`, ink `#1B1E19`, muted `#545A51`, line `#C9C9BC`,
  accent `#A8341B` (stamp red; buttons, links, the stamp only).
- **Type:** Bricolage Grotesque (display), Public Sans (body), IBM Plex Mono (ticket numbers and
  data labels only). Google Fonts, system fallbacks.
- **Layout:** left-aligned, 1160 px max; hero two columns; hairline-ruled project rows; one
  inverted ink band for "Tell me the job". Breakpoints at 960 px and 680 px.
- **Motion:** one hero cascade plus the stamp landing; `prefers-reduced-motion` disables it.
- **Copy rules:** no employer claims, no invented clients or statistics; project stages stated
  honestly (working demo / canisters live / demo ready). Prices on the page are the starting
  numbers agreed with Brent and remain editable in the four ticket lines.
- Contact: `brent.zotiak@gmail.com`.

An earlier dark "systems register" design (six systems with LIVE/PILOT/SPECCED/CONCEPT markers)
was deployed before this version; it is preserved in history at commit `1e7d364` and can be
restored if preferred.

## Writing section (2026-12-11)
- `/writing/` added: index (post list), `feed.xml`, first post `what-i-tell-people-when-they-ask-which-ai-is-best.html`.
- Same palette and type as the landing page; 760 px single-column article, header links home, footer links the feed.
- Titles are deliberately clickbait (Brent's framing); the body stays measured and professional.
- Landing page nav and footer both link to /writing/.
