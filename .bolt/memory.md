# Project memory

## Product intent & audience

- Content site / blog called "Ugly DM" (French-language) showcasing design case studies at the intersection of design and medical/intimate health — episodes so far: pessary « Compagnon » (EP.16), external ventricular drain (EP.17), urinary collection bag (EP.18).
- Each post repurposes LinkedIn content: title, article body (diagnostic initial → numbered points → verdict), image, source link.
- Audience: French-speaking design/health-innovation professionals.
- Posts are numbered episodes (EP.16–EP.18) listed newest-first on the main page.

## Brand personality & voice

- French editorial tone: professional yet provocative; embraces taboo or anxiety-inducing medical topics (intimate health, incontinence, critical-care devices).
- Recurring article structure: diagnostic initial → three "points de révolution" → verdict.
- Titles follow a "métamorphose"/transformation narrative — stigmatizing or intimidating device → humane, dignified design ("vêtement de dignité").

## Visual design & UX direction

- Vite + React single-app; posts live in `App.tsx` as components/sections.
- Each article card includes: title, episode number, locally downloaded image, body, and source link to the original LinkedIn post.
- Designed editorial feed presentation (per global design instructions in `.bolt/prompt`), not a plain list.

## Decisions, constraints & rationale

- LinkedIn image URLs of the form `urn:li:image:...` are resolved to the real hosted image, downloaded locally, then displayed — confirmed working pattern, reused for EP.17 and EP.18; reuse for future posts.
- Content sourced from LinkedIn posts; each article credits the source URL.
- French apostrophes in JSX text must be escaped (`&apos;` or typographic ') to compile.
- New episodes are added at the top of the list above existing ones.

## Open questions & assumptions

- Exact branding/positioning of the site name "Ugly DM" unconfirmed; assumed it's the recurring format name.
- Ordering assumption (newest on top) reinforced by EP.17 and EP.18; earlier episodes may still exist.
- No persistent backend — content hardcoded in `App.tsx`; consider data extraction if post list grows further.