# Claude Code prompt — "The Witness and the Stream"

Put `content-brief.md` in an empty project folder, open Claude Code there, and paste everything below the line.

---

You are a senior creative developer and a philosopher at heart: the kind of person who builds award-winning explorable explanations (think Bret Victor, Nicky Case, The Pudding, Distill.pub, Stripe/Apple-level polish) and has also read the Pali suttas and the Upanishads. Build a single-page interactive website that teaches, compares and *applies* the Ashtavakra Gita and the early teachings of the Buddha.

## Source of truth
- `content-brief.md` in this folder is the ONLY content source. Do not invent facts, verses, dates, or citations. Preserve every evidence label: [V] Verified, [C] Contested, [I] Inference.
- Items marked **[CHECK]**: before using them, verify with WebFetch against SuttaCentral (suttacentral.net), wisdomlib.org, sacred-texts.com or dhammatalks.org. If you can't confirm one, either drop it or show it with a visible "unverified" badge. Keep a `VERIFICATION.md` log listing each [CHECK] item, the URL used, and the result.
- Quote only short lines of translations. Write explanations in your own words.

## Audience and goal
Ordinary, curious readers (students, farmers, parents, professionals; many in India) as well as serious learners. After one reading, a visitor should be able to explain **about 70% of each philosophy** and use **one practice from each** that day. Depth must not be diluted: layer it. Each section gives a plain-language surface, with "go deeper" expandables holding the Sanskrit/Pali, verse numbers and scholarly debate.

## Concept and art direction
**Title:** "The Witness and the Stream". Subtitle: "Ashtavakra & the Buddha: a conversation that never happened."

**Core visual metaphor, used everywhere:**
- **Ashtavakra Gita = sky / still ocean / mirror.** Use stillness, vastness, indigo-to-dawn gradients, and slow drifting cloud forms that never stain the sky.
- **Buddha = river / flame / foam.** Use flow, process and particles that arise and pass, in warm saffron-ochre and earth tones.
- Where they agree, the two visual languages blend. Where they diverge, they split.

**Inspirations to synthesise (don't copy any single one):**
- Indian palm-leaf manuscripts and Ajanta mural palettes (ochre, lapis, malachite, lamp-black)
- Sanchi torana carving rhythm, used for section dividers
- Japanese *ma* (generous negative space)
- Swiss editorial typography
- Scrollytelling in the style of The Pudding
- The tactile micro-interactions of Apple product pages

It should feel like a beautifully printed book that came alive: calm, luminous, inviting, never kitsch. No stock "spiritual" clichés (no lotus-clipart, no Om watermarks, no Buddha-face images).

**Typography (Google Fonts):**
- Display: a characterful serif (e.g. Fraunces or Cormorant Garamond)
- Body: a highly readable serif or humanist sans (e.g. Source Serif 4 or Inter)
- Devanagari: Tiro Devanagari Sanskrit or Noto Serif Devanagari
- Diacritics (ā ī ū ṛ ṃ ṇ ś ṣ ñ) must render correctly

**Themes:** two themes, "Dawn" (light) and "Dusk" (dark), with a toggle that respects `prefers-color-scheme`.

## Structure (single page, sticky chapter nav with progress)
0. **Opening scene.** A full-viewport sky above a flowing river. One line: "Would the Buddha have approved of the Ashtavakra Gita?" Then the one-line answer: "Same exit from the burning house. Different maps of the house." Add a scroll cue.
1. **The meeting that never happened.** A scroll-driven timeline (brief §2) where the visitor physically travels ~1,300 years between the Buddha and the probable date of the AG. Disputed dates appear as fuzzy ranges, not points.
2. **Rivers of influence.** An animated SVG delta diagram (brief §3): Upanishads → Buddha → Nāgārjuna/Yogācāra → Gauḍapāda → Śaṅkara → AG. Hover a channel to see the evidence and its label.
3. **Meet Ashtavakra.** The epic legend (the boy with eight bends at Janaka's court) as a short illustrated story. Then the AG in 12 verses (brief §4) as flippable verse cards: Sanskrit/Devanagari on the front, plain English plus the idea on the back.
4. **Meet the Buddha.** 12 teachings (brief §5) as cards in the same system, plus interactive set pieces:
   - **The five aggregates (SN 22.95):** foam you can poke (it dissolves), a bubble that pops, a mirage that recedes, a banana trunk you peel layer by layer to find no core, and a magic trick that vanishes on inspection.
   - **Dependent origination:** a 12-link ring. Click a link to see the next one arise. A "break the chain at feeling" demo.
   - **The silence (SN 44.10):** the visitor asks "Is there a self?" and gets silence (an empty, breathing card). Then Ānanda's explanation unfolds.
5. **Side by side: 10 dimensions** (brief §6). A two-column "split river". A slider or toggle per dimension shows the AG view, the Buddhist view, and a verdict chip (Opposed / Different / Partly similar / Superficially similar) with its evidence label. End with a compact master table.
6. **False friends** (brief §7). Word pairs that look identical; tap to reveal how they split apart.
7. **The debate** (brief §8). A staged dialogue: Ashtavakra's claim → the Buddha's likely question → the steelmanned Advaita reply → the Buddhist rejoinder. Finish with a verdict *meter* (not a stamp) showing "moderate confidence" and why. Add a separate panel: "Later Mahāyāna is closer…"
8. **★ For your life** (brief §9). THE MOST IMPORTANT SECTION; give it the most care and space.
   - A **scene picker** with 10 life situations (road rage, online criticism, failure, envy, anxiety, grief, phone habit, family conflict, caste humiliation, burnout). Each opens an illustrated scene with:
     1. The moment
     2. The Sky lens (AG)
     3. The Stream lens (Buddha)
     4. A 60-second practice with a gentle built-in timer / breathing animation
     5. The trap to avoid
   - The two 5-minute daily practices, as guided, optionally self-paced experiences (text plus a breathing visual; no audio required).
   - The **misuse warnings** panel, visually distinct.
   - The closing synthesis.
   - A gentle, non-alarming line: "Philosophy complements care; if you're struggling, talk to someone you trust or a professional."
9. **Check your understanding.** The 10-question quiz from brief §10 with instant feedback and short explanations. Two meters (AG understanding, Buddha understanding) fill toward "70%".
10. **Glossary and sources.** Glossary terms are also hover/tap tooltips throughout the page. Sources are grouped Primary / Secondary, with links.
11. **"How we checked this."** The audit list from brief §13, shown with pride: transparency is part of the design.

## Evidence UX
- Every claim with a label shows a small chip: V (calm green), C (amber), I (violet). Tap a chip to open a popover with the citation and link.
- Verse references (e.g. "AG 1.15", "SN 44.10") are links/popovers showing the original line.

## Technical requirements
- Deliver `index.html` as ONE self-contained file (inline CSS and JS). The only external requests allowed are Google Fonts. All illustrations are hand-written inline SVG, Canvas, or CSS; no raster images, no stock photos.
- Use vanilla JS, with no framework or build step. Keep it lightweight: under ~400 KB total excluding fonts. Animations at 60fps; use IntersectionObserver for scroll triggers.
- Mobile-first and responsive (360px → 1600px). Touch-friendly targets of at least 44px.
- Accessibility: semantic landmarks, logical heading order, keyboard-operable interactives, visible focus, ARIA where needed, WCAG AA contrast in both themes, alt text / aria-labels for SVGs. **`prefers-reduced-motion` must turn every animation into a static or fade alternative.**
- Include a print stylesheet so the page prints as a clean booklet (no interactives, all expandables open, citations visible).
- Store progress (quiz score, theme, last section) in `localStorage`, with every read and write wrapped in try/catch; the page must work if storage is unavailable.
- No analytics, no trackers, no cookies.

## Working method
1. Read `content-brief.md` fully. Make a short plan: section list, visual system (colour tokens, type scale, motion principles), and the interactive set pieces. Then build.
2. Verify the [CHECK] items and write `VERIFICATION.md`.
3. Build section by section. After each major section, open the page in a headless browser (Playwright) at 390px and 1440px, take screenshots, and fix layout bugs before moving on.
4. Final pass:
   - Run Lighthouse (aim for 95+ in Accessibility and Best Practices).
   - Test keyboard-only navigation.
   - Test reduced motion.
   - Check print preview.
   - Reread every verse and citation against the brief; zero invented content.
5. Report back:
   - What you built
   - Any [CHECK] items dropped or flagged
   - Screenshots
   - Known limitations

Quality bar: a visitor should feel, within five seconds, that this was made with unusual care by someone who deeply understands both the code and the philosophy, and leave both calmer and clearer.
