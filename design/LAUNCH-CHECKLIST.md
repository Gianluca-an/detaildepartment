# Detail Department — Launch Checklist

Working tracker for taking the site from mockup → live. We work through these one by one.
Last updated: 2026-11-27.

---

## A. Content to collect (from client)

| # | Item | Decision / Status | Owner |
|---|------|-------------------|-------|
| 1 | **Photos** | IN PROGRESS. ✅ **Works page done** — 14 real photos (incl. a jet for SKY) extracted from client's CapCut video, graded + placed in the 3D orbit gallery. Raw stills saved in `design/photos/raw/`, graded in `design/photos/works/`. **Still needed:** studio/process page photos, founder portrait, landing-page filmstrip photos, true before/after pairs (none in batch 1). | Client → us |
| 1b | **Service video clips** — one looping clip per process on the Process page's left preview panel | ✅ **DONE.** All 4 processes now carry a muted, looping **portrait reel** (9:16): Interior (steam-clean), Exterior (foam wash), Restoration (taped polisher), Correction + Ceramic (DA polisher). Vertical phone clips compressed to 540×960 H.264, audio stripped, poster frames embedded. Preview panel rebuilt as a reel frame. Raw + compressed clips in `design/photos/` workflow via CapCut Drive links. Dev `.tag` markers also removed from all pages. | ✅ |
| 2 | **Hero video** — short 10–20s treated clip for homepage top | Client will send later. | Client |
| 3 | **Studio / Founder** — photo of **Luis + the crew** for the Estúdio page (plus first name, 3–4 sentence story, optional signature) | ✅ **Launch-safe version live.** Estúdio + home about-teaser reframed around the studio (nameless headline, branded logo panels instead of empty portrait boxes, real IG link) — no placeholders. **Still want (non-blocking):** Luis + crew photo + founder name to restore the personal version. | Client → us |
| 4 | **Prices** | **DECISION: NO prices displayed.** Premium/luxury positioning — pricing is quote-on-assessment, shown through the site's feel, not numbers. *(This reverses the earlier "a partir de €…" spec.)* | ✅ Decided |
| 5 | **Contacts** | Mostly DONE & wired into site. ✅ WhatsApp +351 916 729 101 · ✅ Call +351 966 196 616 · ✅ Email mrcaploures@gmail.com · ✅ Address R. São Tomé 25, 2685-373 Prior Velho · ✅ Instagram @mrcaploures · ✅ Facebook /mrcaploures. **Still needed:** NIF + company name (footer), opening hours, confirm pick-up/drop-off offered. | Client → us |

### Notes on the pricing decision
- Site currently shows **no prices anywhere** — already aligned, nothing to remove.
- Keep the FAQ line about giving an *estimate after seeing the car in person* — it reinforces the premium, bespoke positioning without quoting numbers.
- Services page uses tap-to-explain descriptions (what each service does), **not** price tiers. Good as-is.

---

## B. Functional work (us — mostly ready to build)
- [x] **Working contact form** — ✅ DONE. Replaced the dummy form with **two GoHighLevel forms** (PT `vBOAexk0WKhJIqEKf0UV` + EN `S3azWnO9JhpbOjK2N2Nl`), styled in charcoal/gold, embedded in the contact card. The page's language toggle shows the matching-language form; enquiries route into the GHL pipeline. **Note:** the GHL iframe loads on the live site + bundle, but NOT in the Claude artifact preview (its sandbox blocks third-party embeds) — test the form on the GitHub Pages URL. Confirmation message is set in GHL per form (Settings → On Submit).
- [ ] **WhatsApp + call buttons** — wire "Marcar avaliação" and add a floating WhatsApp button. *(Needs the WhatsApp number from item 5.)*
- [ ] **Google Maps embed** on the Contact page (replace the decorative dotted map). *(Needs the address.)*

## C. Legal (Portugal / RGPD)
- [x] **Cookie consent banner** — ✅ bilingual (PT/EN) banner on every page, Accept/Reject, stores choice in `dd_cookie_consent`, links to the Cookies page. *(Informative/notice style; it does not hard-block the GHL form, which is treated as functional. Can be upgraded to consent-gated if needed.)*
- [x] **Privacidade + Cookies pages** — ✅ built (`privacidade.html`, `cookies.html`), bilingual, charcoal/gold, linked from footers + banner. Cover the GHL form, hosting, Google Fonts; state no analytics/ads cookies. **Template — not legal advice.**
- [x] **NIF + legal company name** — ✅ DONE. **Frotapower Unipessoal Lda · NIF 507 724 593** filled into the privacy page and every footer. *(If analytics/pixel added later, update both legal pages + banner.)*
- [x] Livro de Reclamações link — already present.

## D. SEO & sharing (us — ready to build)
- [ ] Real page titles + meta descriptions (PT/EN), targeting "detalhe automóvel Lisboa" etc.
- [ ] Social/Open Graph share image (for WhatsApp/Instagram link previews).
- [ ] Favicon, sitemap.xml, robots.txt.
- [ ] Google Business Profile (client action — biggest local-visibility win).

## E. Performance / mobile (us — before public launch)
- [ ] Lighter fallback for the WebGL molten hero on phones (reduce lag/battery drain).
- [ ] Image optimization + lazy-load once real photos arrive.

## F. Production build & hosting
- [x] **Hosting:** GitHub Pages serving the charcoal site at the `docs/` root (free).
- [x] **Domain:** `detaildepartment.pt` active. DNS moved to **Cloudflare** (NS `kianchau`/`monroe.ns.cloudflare.com`) after Domínios.pt's panel wouldn't save records. Apex A → GitHub IPs, `www` → `gianluca-an.github.io`, all **DNS-only (grey cloud)**. `docs/CNAME` = `detaildepartment.pt`.
- [~] **SSL:** GitHub auto-provisioning the Let's Encrypt cert (15 min–1 h after CNAME). Once issued, in **GitHub → Settings → Pages**, tick **Enforce HTTPS** (manual, one-time).
- [ ] Decide later: keep polished static HTML, or do the Next.js production build (editable content).
- [x] Chosen theme published: **Charcoal** (black + gold). Grey variants kept as reference at `/colours.html`.

---

## Current live preview
- GitHub Pages (free): `https://gianluca-an.github.io/detaildepartment/` (colour chooser + 6 versions).
- Charcoal deploy package ready: `detaildepartment-charcoal-LIVE.zip`.
