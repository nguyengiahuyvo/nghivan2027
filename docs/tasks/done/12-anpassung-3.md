# 12 – Anpassung 3

Source: `docs/Anpassungen3.pdf` (slides 39–45). The PDF contains the new site password and is
therefore **git-ignored** — the GitHub repository is public.

## Requirements → implementation

| Slide | Requirement | Implementation |
|---|---|---|
| 39 | New password | Set `SITE_PASSWORD` on Vercel (see open items). Not stored anywhere in the repo. |
| 39 | New start-page photo (Drive folder "Startseite") | Still drop-in: put the photo into `src/assets/hero/` (see open items). |
| 40 | Banner text „NGHIVAN“ → „Nghivan“, same script font | Marquee on the start page now reads „Nghivan“ (Pinyon Script unchanged). |
| 40 | Caption „Sie hat Ja gesagt – Griechenland, 2025“ smaller, on one line | `.welcome__photo figcaption`: `clamp(13px, 1.25vw, 16px)` + `white-space: nowrap`. |
| 41 | Dresscode: remove colour circles | Swatches and their keys (`infos.dc.10–13`) and CSS removed. |
| 41 | Box „Die Farben“ → „Eine Inspiration“, moved to the end, new text | Order now: Der Vibe · Das Wichtigste · Eine Inspiration. Text `infos.dc.6/7` in all five languages. |
| 42 | FAQ 4 (Geschenke): delete last sentence | Honeymoon sentence removed from `infos.faq.a4` in all languages. |
| 43 | FAQ 6 (Fotos während der Trauung) becomes question 2 | Reordered in `index.html`, numbers 01–08 updated (keys unchanged). |
| 44 | Anreise › Mit dem Auto: small heading „So fahren wir“ above „Route in Google Maps“ | New key `travel.auto.34`, `.route-head__label` above the button. |
| 45 | NGHIVAN page, Croatian: „tango“ explanation → „ring“ | `story.11–15` in `hr.json` with the exact wording from the slide: ring → ringi → ~~ri~~Nghi. DE/EN („Singen“/„singer“) unchanged. |

## Open items

1. **Password:** set `SITE_PASSWORD` in Vercel (Settings → Environment Variables) to the value from slide 39, then redeploy.
2. **New start-page photo:** the Drive folder needs a Google login. Download the photo from „Startseite“ and put it into
   `src/assets/hero/` (JPG/WebP, ~1200 px wide, GPS data removed) — no code change needed.
3. New texts in EN/FR/HR/VI („Eine Inspiration“, „So fahren wir“) were translated by AI — worth a quick check by a native speaker.
