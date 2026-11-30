# FORENSIC SPEC — Andy Reff, “A Portfolio You Can Play” → Playframe Photography

Reference (verified 2026-11-30, curl 200 both):
- Awwwards nominee page: https://www.awwwards.com/sites/andy-reff-a-portfolio-you-can-play
  — “Andy Reff - A Portfolio You Can Play”, Nominee – Nov 30, 2026, by andrew-reff.
  — Blurb: “Andy Reff’s portfolio as a golf course: nine case studies, nine holes, and one
    ball that is yours. Pull back, let go, and play your way to the work, or put the club
    down and just read.”
  — Awwwards tags: Games & Entertainment, Web & Interactive, Animation, Portfolio,
    Typography, Unusual Navigation, Storytelling, Gestures / Interaction, WebGL, GSAP,
    Canvas API.
  — Highlight elements (Awwwards “Elements” list): Scorecard Intro · Pull Back, Let Go ·
    Water Hazard · Live Visitor Strokes · Scorecard Wipe · Front Nine Gallery ·
    Card to Case Transition · Course Menu · The 19th Hole · Out of Bounds.
- Live site: https://andrewreff.com/ (75,478 bytes HTML, curl 200)
  — Title: “Andy Reff — Lead Product Designer · AI UX, Agentic Commerce, Design Systems”.
  — FWA summary (corroborates): nine case studies = nine holes of one golf course,
    drawn live in the browser on a canvas with two small shaders; each visitor plays
    their own ball, sees other visitors’ strokes arrive as chalk lines, can put the
    club down and just read.

## The play mechanic (the point of the site — not just layout)
- The hero is a playable golf hole on a live-drawn canvas (“The first tee”, Par 4).
  Drag back from the ball and let go to swing; further pull = harder swing; a ring
  round the ball shows power. Keyboard: Tab to the ball, ←/→ aim, ↑/↓ set distance
  (10 yds a press), Enter swings, hold Space to fill the power ring, let go to swing.
  ⌘/ opens the guide from anywhere; Esc closes it.
- Physics/rules: ball flies shorter out of rough, shorter again out of sand; on the
  green you putt. Water costs a stroke; a ball hit off the map costs a stroke too;
  either way it returns to where you hit it from. Par is 4. The ball persists —
  “Your ball stays where you leave it. Come back later and it is still yours.”
  (localStorage; 10 localStorage hits in the main bundle.)
- HUD: “It’s your shot. Par 4.” · Stroke n · Wind 9 SW · distance to flag (303 yds) ·
  Lie (Fairway) · scale bar “0–50–100 yds — the bar is 100 yards on your screen” ·
  “Played before you — 612 strokes played on this hole”.
- Other visitors: “The last 36 strokes played on this hole, in chalk.” Own strokes in
  yellow; wet balls shown as a ring where a ball went in the water. Live presence via
  Cloudflare Worker websocket (wss://andrewreff-presence.andrewreff.workers.dev).
- Caddie: an on-course assistant card (“Your caddie — Ask me anything”, “To flag
  303 yds”, “Lie Fairway”, tip line e.g. “The island is the clever shot. The left
  edge of the fairway is the right one.”) plus a chat sheet (“Ask the caddie”).
- Scorecard: arrival/loader card is a scorecard — name in huge display type, role,
  9 holes listed with par + strokes, “Local rules: Your ball. Play it where it lies.
  Or put the club down and just read.” Scorecard wipe transition into the course.
- Escape hatch everywhere: “Skip the hole. Go to the work.” / “Or put the club down
  and just read. Playing is optional. The work is one scroll down.”

## Stack / engine (read from real files, not guessed)
- HTML 75 KB, single-page app. Main bundle /assets/oneball-CI9yaLhr.js (122,939 B)
  + /assets/oneball-Basfl1hq.css (97,810 B). Chunks: react, preload-helper, water,
  consent, assets, gpu, kit, page (dynamic imports). No Lenis, no GSAP string in the
  main bundle (0 hits for “Lenis/lenis/gsap/GSAP/ScrollTrigger”) — motion is custom
  canvas + CSS + React; Awwwards still tags GSAP, so a GSAP chunk may exist elsewhere
  (unverified — could not confirm from the fetched bundle alone).
- Rendering: canvas + two WebGL shaders + Blender (stated in “How it’s built”:
  “Made with a canvas, two WebGL shaders and Blender”). Water is a separate chunk
  (water-*.js). Images served from Sanity CDN (cdn.sanity.io / *.apicdn.sanity.io);
  video from media.andrewreff.com; AI/caddie API at portfolio-ai-api-indol.vercel.app;
  ElevenLabs API referenced in CSP (voice, unverified in use).
- Fonts (self-hosted woff2 under /ob/fonts/): Big Shoulders Display (display),
  DM Mono Medium (mono). Body font is “Söhne” (commercial; falls back to
  “Helvetica Neue”, Helvetica, Arial).
- No backend forms; contact is the caddie chat + LinkedIn/Instagram links.

## Design tokens (exact, from oneball-*.css :root)
- --ground: #0F7B3F · --ground-stripe: #0C6B37 · --ground-deep: #06381F ·
  --ground-water: #0A4F2B · --line: #F4EFE1 (cream) · --line-quiet: rgba(244,239,225,.66)
  · --card: #F2EDDF · --card-line: rgba(38,36,31,.18) · --field: #FFFFFF ·
  --ink: #26241F · --ink-quiet: #66625A · --signal: #E4FF3A (acid yellow) ·
  --signal-ink: #1B2400 · darks #010A05 / #03170C / #0B2E19.
- Type: --font-display “Big Shoulders Display”, “Arial Narrow”, sans-serif;
  --font-text “Söhne”, “Helvetica Neue”, Helvetica, Arial; --font-mono “DM Mono”,
  ui-monospace, “SF Mono”, Menlo, monospace.
- Scale: --text-display clamp(64px,17vw,176px) · --text-headline clamp(40px,5.6vw,96px) ·
  --text-title clamp(34px,6vw,56px) · --text-lead clamp(18px,2.2vw,22px) ·
  --text-body 16px · --text-label 12px · --text-fine 11px · --text-note 10px ·
  --tracking-caps .14em (uppercase kickers, mono, letterspaced).
- Spacing: --gutter clamp(16px,4vw,32px) · --gap 12px · --radius 14px ·
  --control 48px · --ease cubic-bezier(.2,.8,.2,1) · --fast .18s · --slow .42s.
- Look: deep-green “turf” fields with mown stripes, cream text on green, cream
  “card” panels with near-black ink text, acid-yellow signal used sparingly
  (primary buttons, own strokes, highlights), thin cream rules (28% opacity),
  grain + radial vignette over the course, uppercase condensed display headlines,
  mono labels/numbers, generous 4vw gutters, 14px radii, 48px controls.

## Sections in order (from the live DOM text)
1. Loader / arrival scorecard card — giant name, role, 9-hole scorecard grid,
   local rules, “Loading the course 0%”.
2. The first tee — playable canvas hole + HUD (stroke, wind, lie, to-flag, scale
   bar) + caddie card + top bar (menu, “You are at: The first tee”) + skip link.
3. Intro — “Product design is course management. Play the right shot, not the
   clever one.” + lead paragraph + stats: Years 24 · Case studies 9 · Your round –.
4. The front nine — “Nine holes · nine case studies”, numbered list 1–9:
   1 Mylow (Lowe’s, Par 4, “Ask first. Shop second.”) · 2 HomeCare+ (Lowe’s, Par 4,
   “A visit becomes a relationship.”) · 3 Phoenix (Allegion, Par 3, “One language.
   Many products.”) · 4 Access Management (Allegion, Par 4, “The clever idea wasn’t
   the right one.”) · 5 DriveCentric (Par 5, “Every conversation. One customer.”) ·
   6 Overtur (Allegion, Par 4, “See the result as you build it.”) · 7 Loyalty
   (Lowe’s, Par 3, “Make the value hard to miss.”) · 8 Badges (Lowe’s, Par 3,
   “Small achievements. Lasting connections.”) · 9 Portfolio, 2025–26 (Archive,
   Par 4, “A portfolio that answered back.”). Each opens a full case sheet
   (problem / decision / what changed / what shipped / full story / “Ask the
   caddie about it”).
5. The pre-shot routine — “Four habits, every project”: Read the lie · Roll one
   first · Call the shot · Groove the swing (each with “See it played · <case>”).
6. Courses played — career timeline 2002→now, 5 roles (Lowe’s 2020–now; Encamp
   2019–20; Allegion 2018–19; DriveCentric 2013–18; Agencies/startups 2002–13).
7. The clubhouse — about: “Still curious. Always.” + “Also played with” + place
   (Charlotte, N.C.).
8. Honors board — “A nod to the work.” 2 items: Honorable Mention, previous
   portfolio, March 2026; Site of the Day, previous portfolio, April 2026.
9. The 19th hole — contact: “Have a question in mind? Ask the caddie” + “Back to
   the first tee” + round stats (Playing as / Your round / Low round / Strokes
   played here 612) + footer (© 2026, LinkedIn, Instagram, Privacy, How it’s built).
- Overlays: full menu (all sections + round stats), guide sheet (How to play /
  Controls / Lies / Plus one / Optional), leaders board (“Low rounds on the first
  tee, par 4”), settings sheet (Sound; “Hold the course still — stops the water,
  the flag, the trees and the leaves”), caddie chat sheet, case sheets.

## Routes / copy notes
- Single-page site; case studies open as sheets/dialogs, not separate routes in
  the fetched HTML (a /sitemap link exists; case URLs were not in the static HTML).
- Voice: dry, golf-fluent, second person (“It’s your shot”, “Play it where it
  lies”), short sentences, no fluff. Numbers everywhere (yards, pars, strokes).
- Motion: loader card → scorecard wipe; canvas ball flight with chalk trail;
  flag/water/trees/leaves idle animation (stoppable in Settings); scroll reveals
  are restrained — the game, not scroll-jacking, is the motion.

## What Playframe keeps / changes (adaptation)
- KEEP: palette, type scale, gutters, radius, ease, section order, scorecard
  loader, playable first-hole canvas with identical controls/physics/rules,
  HUD + assistant card, leaders, guide, settings, case sheets, 19th-hole contact.
- CHANGE (brand only): golf course → a photography “course”: 9 holes = 9 photo
  series (“frames”); the ball is your frame travelling to the flag (the decisive
  moment); caddie → studio assistant with light-meter tips; par = frames to the
  flag; lies Fairway/Rough/Sand/Green kept (they are the ground you shoot from);
  water hazard kept as the pond on the course. All brand facts invented for the
  imaginary Playframe Photography, Hyderabad — no real prices, addresses, phones
  or person names.
- ENGINE CHANGE (deliberate, noted): reference is custom canvas/React with no
  Lenis/GSAP in its main bundle; the rebuild uses vendored Lenis 1.1.18 + GSAP
  3.12.5 + ScrollTrigger for smooth scroll and scroll-scrubbed motion, and a
  hand-written 2D canvas game (no WebGL shaders, no live presence websocket —
  “other visitors’ strokes” are seeded chalk lines drawn locally; no network
  presence). This keeps the single-file static build robust on GitHub Pages.

## Unverified / could not verify
- GSAP’s exact role on the reference (Awwwards tags it; not found in main bundle).
- The two WebGL shaders’ source (bundled/minified; behaviour described from copy
  + FWA summary only). Water/flag/tree idle animation details beyond the copy.
- Case-study body copy beyond the list lines (case sheets load from Sanity at
  runtime; not in static HTML). Live presence data (websocket; not fetched).
- Exact mobile layout below 390px beyond the CSS breakpoints read (560px/520px
  rules exist; behaviour inferred, not screenshotted — no live-browser access).
- The reference’s real photos were not inspected pixel-by-pixel; only its system
  (tokens, type, sections, mechanic) was extracted. No reference assets were copied.
