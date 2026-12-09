# Project memory

## Product intent & audience

- Content site / blog called "Ugly DM" (French-language) showcasing design case studies — likely medical/intimate health design focus (e.g., "Le Pessaire « Compagnon »", EP.16).
- Each post repurposes LinkedIn content: title, article body (diagnostic, key points, verdict format), image, source link.
- Audience: French-speaking design/health-innovation professionals.
- Posts are numbered episodes (EP.16) and listed newest-first on the main page.

## Brand personality & voice

- French editorial tone: professional yet provocative; embraces taboo topics in medical/intimate design.
- Article structure is a recurring pattern: diagnostic initial → numbered points (e.g., "3 points de révolution") → verdict.
- Titles use editorial styling like « guillemets » and colons (e.g., "Du tabou à l'autonomie : repenser le pessaire par le design intime").

## Visual design & UX direction

- Vite + React single-app; posts live in `App.tsx` as components/sections.
- Each article card includes: title, episode number, image (downloaded locally), body, and source link to the original LinkedIn post.
- Tone of presentation suggests a designed, editorial feed rather than plain list (per global design instructions in `.bolt/prompt`).

## Decisions, constraints & rationale

- LinkedIn images are fetched by resolving the post's image URL to the real hosted image, then downloaded locally and displayed — this pattern works and should be reused for future posts.
- Apostrophes in French JSX text must be escaped (`&apos;` or typographic ') to compile.
- Content sourced from LinkedIn posts; each article credits the source URL.

## Open questions & assumptions

- Assumed "ugly DM" is the site's recurring post format name; exact branding/positioning of the site name unconfirmed.
- Assumed newest posts go on top (EP.16 added first); confirm ordering if earlier episodes exist.
- No persistent backend observed — content appears hardcoded in `App.tsx`; may need data extraction if the post list grows.