# Product

<!-- impeccable:product-schema 1 -->

## Platform

web

## Users

Primary, confirmed by Joe Care (Dec 2026):

- **Agency creatives.** Creative directors and art directors browsing for taste and a point of view. They are looking, not searching: the site has to reward looking.
- **Directors JOJX wants to sign.** Talent judging whether JOJX is the right home for their work, by how the company presents the directors it already has.

Agency producers and brand marketers also visit, but they are not who the site is designed around.

## Product Purpose

The website of JOJX, a commercial production company in Venice, Los Angeles. In its own words: "We represent award-winning directors and make films for brands."

The homepage's job is to show a big portfolio of featured work. The work leads; everything else stays out of its way. Success is a creative deciding JOJX has taste worth calling about, and a director deciding their work would look good here.

## Positioning

A roster of 15 directors and 34 featured films for brands including Apple, Mercedes-Benz, YSL, Netflix, Gatorade, Puma, The North Face, Google, Nike and Porsche. The proof is the films themselves, not claims about them.

## Operating Context

Visitors arrive from a link in an email, a treatment, or a rep's follow-up. They watch a few films, look at who directed them, and move to a director's page or get in touch. Reps in several territories handle sales; the site lists them.

## Capabilities and Constraints

- Content lives in Sanity (project `q198rjlt`): directors, their work order, featured work, the Info page, contact, team, representation.
- Film clips and reels are served from Vimeo.
- Pages today: home (featured work), director pages (bio, reel, work), Info (mission, team, representation, contact, office).
- The current site in `docs/` is a design preview. The production build is planned as Next.js on Vercel reading the same Sanity content.
- Undecided: phone layouts and inner pages for the redesign.

## Brand Commitments

- The JOJX wordmark: four monoline stroked letterforms (`docs/assets/jojx.svg`). Not to be redrawn or restyled.
- White background, black and white text. Color comes only from the films.
- Typefaces in use: Hanken Grotesk and EB Garamond.
- Minimal, elegant and functional, and it should feel like a next-generation website.
- Not wanted: film clichés. No slates, film strips, lenses, sprockets or other on-the-nose movie imagery.

## Evidence on Hand

- 34 featured-work stills, 30 more-work stills and 15 director reel stills in `docs/uploads/JOJX-stills/` (see its `INDEX.md` for credits).
- Director bios, work lists, titles and clip URLs in `docs/directors-data.js` (generated from Sanity and Vimeo).
- Team, representation, contact and office details in the Info panel of `docs/home.html`.
- No awards list, client testimonials or press on hand. Do not invent them.

## Product Principles

1. The work leads. Chrome recedes.
2. Show a lot of work, not one hero film.
3. Credit the director every time a film appears.
4. Black and white everywhere except the films.
5. Nothing borrowed from movie-prop imagery.
