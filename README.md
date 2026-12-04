# Soni Singh — HR Operations Portfolio

A small, static portfolio for Soni Singh’s HR operations work: onboarding, PF/ESI compliance, engagement, and MSP/vendor management.

**Live site:** <https://singhsoni845-hr.github.io/portfolio/>

No frameworks, no build step. Plain HTML, CSS, and a small amount of JavaScript. Hosted on GitHub Pages.

---

## Pages

```
index.html                      Home
about.html                      About
experience.html                 Detailed roles and responsibilities
services.html                   Services and pricing
showcase.html                   Work samples: lifecycle, pipeline, escalation, payroll
notes.html                      Notes index
notes/onboarding-checklist.html Onboarding note
notes/pf-esi-calendar.html      PF/ESI note
notes/msp-vendor-scorecard.html MSP vendor scorecard note
work/onboarding-system.html     Case study 1
work/hr-ops-audit.html          Case study 2
work/msp-governance.html        Case study 3
404.html                        Not-found page
assets/css/styles.css           All styling
assets/js/main.js               Mobile menu, header state, year
assets/img/                     Favicon and social image
assets/Soni-Singh-HR-Operations-CV.pdf
```

## Before sharing widely

### 1. Replace the draft testimonials

The three cards in `index.html` under `#recommendations` are **layout placeholders**. They use draft excerpts and role-only attributions. They are marked “Draft” on the page.

Replace them with real, approved recommendations:

- Get written permission for name, role, company, photo, and publication.
- Keep the person’s voice; fix only punctuation and obvious typos.
- If you paraphrase, label it “Summarised from feedback.”
- Add the LinkedIn recommendation link if it is public.
- Remove the “Draft” badge and the `testimonial-note` paragraph once the quotes are real.

Request template:

> Hi [Name] — I’m putting together a short portfolio for my HR operations work and would love a two-line recommendation. Could you answer three quick questions?
>
> 1. What was the situation or problem when we started working together?
> 2. What did I do that made a difference?
> 3. What changed as a result — in your words?
>
> I’d like to publish it with your name, role, company, and a link to your LinkedIn. I’ll send you a draft to edit before anything goes live. No pressure if you’d rather not.

### 2. Add your LinkedIn URL

The site currently links to email and the CV. Add your LinkedIn profile in:

- `index.html` — footer “Contact” section (look for the comment `Add your LinkedIn URL here`)
- `services.html` — footer
- `about.html` — footer
- all three case study pages — footer

### 3. Update the CV

Replace `assets/Soni-Singh-HR-Operations-CV.pdf` with an updated PDF. Keep the same filename so the download links keep working.

### 4. Check the metrics

The site uses these figures from the resume:

- 6–7 new joiners onboarded monthly
- 20% reduction in time-to-hire
- ~75% engagement score
- 4+ years of experience

Make sure each one is defensible before sharing the site with clients or employers.

---

## Source material

The detailed role responsibilities on `experience.html` are based on the candidate’s internal
context notes. Those raw notes (`context.md`) and the working portfolio plan are excluded from the
public repository.

## Local preview

From this folder:

```bash
python3 -m http.server 8000
```

Then open <http://localhost:8000>.

---

## Deploy

The site is served directly from the `main` branch root via GitHub Pages.

To update:

```bash
git add .
git commit -m "Update portfolio"
git push
```

GitHub Pages will rebuild automatically. No Actions or build step required.

### Custom domain (optional)

1. Buy a domain, e.g. `sonisingh.hr`.
2. In the repository: **Settings → Pages → Custom domain**.
3. Add the domain and enable HTTPS.
4. Create a `CNAME` file in the repo root containing only the domain, e.g.:

```
sonisingh.hr
```

5. Update the canonical URLs, `sitemap.xml`, `robots.txt`, and Open Graph URLs if you move to a custom domain.

---

## Design notes

- Palette: paper `#f7f4ee`, ink `#141414`, deep pine `#1f4d3a`.
- Type: Fraunces for display, Inter for body (Google Fonts).
- No stock photography. The About section uses a typographic monogram instead of a portrait.
- No carousels, chat widgets, or scroll effects.
- Mobile menu and header state are progressive enhancements; the site works without JavaScript.

## Credits

Content and structure based on the project’s portfolio plan. Built as a static site for GitHub Pages.
