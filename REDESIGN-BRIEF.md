# JOJX site: ground-up redesign (v2)

Read this whole file before doing anything. Then start at "How to run this job."

## The job

Design and build a new version of the JOJX site from a blank page. JOJX is a Los Angeles commercial production company that represents directors and makes films for brands. The people who visit are agency producers and creatives deciding whether a director is right for a job. They want to see work fast and they've seen every production company site there is.

Joe Care (partner, EP) is the client. He has said plainly that he's not impressed with the design so far and wants the new one to feel futuristic. Treat the existing design as evidence of what didn't land, not as a base to polish.

## What you keep: all of the content

Months of work went into importing this. None of it gets rebuilt, re-entered, renamed or deleted.

- **Sanity is the source of truth.** Project `q198rjlt`, dataset `production`. Types: `director` (15), `project`, `directorsPage` (roster order), `homepage` (34 featured spots, slider), `infoPage`, `contact`, `siteSettings`. Schemas are in `studio/schemaTypes/`. Read `studio/README.md`.
- **Clips live on Vimeo.** Each video field holds a `vimeo.com/<id>` link. The front end resolves a playable file with the Vimeo API. `docs/build-data.mjs` shows exactly how, including which rendition goes where (720p tiles, 1080p reels).
- **Stills** are in `docs/uploads/JOJX-stills/` (15 director, 34 featured, 30 more work) with credits in `INDEX.md`. The same images are in Sanity's asset store. Use the Sanity ones in the build.
- **A snapshot** of all director and work data is in `docs/directors-data.js`, and the original export is `studio/data/jojx-content-export.json`. Use these to design against real names, real brands and real aspect ratios before any tokens are set up.
- **Logos** are in `docs/assets/`. The wordmark is the drawn SVG, never typed text.

Rules for the content:

1. Read only. No writes to Sanity, no schema changes, no re-running `studio/scripts/*`. If the design needs a field that doesn't exist, stop and ask Joe.
2. Nothing hardcoded. Every director, spot, credit and line of copy on the new site comes from Sanity, so the team keeps editing in the studio they already have.
3. Never commit a token. You need a Sanity read token and `VIMEO_ACCESS_TOKEN`. Ask Joe for them and put them in `.env.local` and in Vercel.

## What you leave alone: the last version

`docs/` is the current design preview, live at https://c0jare.github.io/jojx-web/. It stays exactly as it is so Joe can compare old against new. Do not edit, move or "clean up" anything in `docs/` or `studio/`.

## Where the new version goes

- Work on the branch `redesign-v2`. Do not commit to `main`.
- Put the new site in a new top-level folder, `web/`.
- Next.js (App Router) reading Sanity, deployed to Vercel as its own project so it has its own preview URL. This is the real site, not another preview.
- One responsive codebase. The last version was a fixed 1440x900 artboard scaled to fit, plus a separate `mobile.html`. That is a big part of why it felt flat. Don't repeat it.

## What Joe has told us about taste

Use this as the brief for direction. These are his words and reactions, not guesses.

- Wants it to feel **futuristic**. He has not defined that further. Your directions should each take a clear position on what it means for a film company, and none of them should be neon, glass panels or sci-fi HUD dressing.
- Black and white. Typeface is Plantin MT Pro (Light, Light Italic, Regular, Regular Italic), self-hosted. The font files are not in this repo, ask Joe for them. The last preview used EB Garamond and Hanken Grotesk as stand-ins.
- Wants the Work display to be "special and unique." He found grid, list and filmstrip layouts generic.
- What he liked: a **stripboard** treatment of the work, and a **3D perspective card stack** (a row of frames receding in depth, tilting with the mouse, one coming forward on hover), which he asked for as the lead Work idea.
- What he rejected as "too nerdy": scrubbing a reel, a reshaping frame, focus pull, knockout type, gate wipe. Clever mechanics about film equipment don't land with him. Artistic does.
- Info page: he likes the structure of styleframe.de/studio (statement headline over a photo collage, two-column copy, services and selected clients, a full-bleed photo, staggered team grid) but not its colors.
- Voice: minimal and conversational, like a Berlin design studio. Not selly. His line: "We represent award winning directors and make films for brands. Small by choice. We like being close to the work."

Black and white and Plantin are the starting position. One of your three directions may break one of them if you can argue why it serves "futuristic" better. Say clearly which direction does that so Joe can choose with his eyes open.

## Pages

Home, Directors (roster), Director (bio, reel, that director's work in order), Spot player (full film, brand, title, credit, prev and next), Info, Contact. Studio and Influencers sections from the old WordPress site are dropped.

## How to run this job

The design skills are installed in `.claude/skills/`. Use them in this order. Don't skip to code.

1. **Impeccable `init`.** Capture PRODUCT.md from this brief and the repo. Mode for this site is Experience: the work leads and the chrome recedes.
2. **References before design.** Pull five or six real sites that do "futuristic" with restraint for film, fashion or architecture. Name them and say what each one contributes. No designing from memory.
3. **Impeccable `shape`, then three directions.** Three different visual worlds, each shown as a real rendered homepage and director page using actual JOJX stills, names and brands. Joe picks one on the decision page before any site code is written. This step is the one that was missing last time.
4. **`prototype` for the Work display.** Once a direction is picked, build several working versions of the Work piece behind a picker: the 3D card stack, the stripboard, and at least two of your own that fit the chosen direction. Joe flips through and picks.
5. **Build in `web/`.** Sanity queries first, then layout and type (`typeset`, `layout`), then motion.
6. **Motion.** `emil-design-eng` decides whether a thing should move at all. `choreograph` for anything with several parts moving together (page entrance, the Work piece, opening a spot). GSAP skills for the implementation: `gsap-react`, `gsap-timeline`, `gsap-scrolltrigger`. Motion should feel like a cut, not a UI transition.
7. **Three.js only where it carries the idea.** Likely the Work piece and nothing else. Use `threejs-react-three-fiber`, `threejs-performance`. It must have a flat fallback that still looks designed, for reduced motion and for weak devices.
8. **Phone pass.** `mobile-native` and `gestures`. Test at real phone sizes, not a narrowed desktop window.
9. **Before Joe sees a build:** `improve-animations`, then Impeccable `critique`, `audit`, `polish`. Fix what they find. Look at the rendered pages yourself at shipped sizes.

## Hard requirements

- Video never blocks the page. Stills first, clips load when needed, nothing autoplays with sound.
- Honors reduced motion everywhere.
- Home is usable in under two seconds on a normal connection. 60fps on a three-year-old laptop.
- Keyboard works. Every film is reachable without a mouse.
- A new director or spot added in Sanity shows up without a code change, and the layout holds at 10 directors or 30.

## Stop and ask Joe

- To pick the direction (step 3) and the Work display (step 4).
- For tokens and the Plantin font files.
- Before anything that would change Sanity, `docs/`, `studio/` or `main`.
- Before buying or adding any paid service.

## Done means

A Vercel preview URL of the new site on `redesign-v2`, every page above built from live Sanity content, the old preview at c0jare.github.io/jojx-web untouched, and a short note listing what's finished, what isn't, and what you'd change next.
