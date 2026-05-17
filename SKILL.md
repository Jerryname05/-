---
name: resume-portfolio-site
description: Generate a responsive personal internship/job-search portfolio website from a resume, candidate profile, target JD, photos, and contact assets. Use when the user wants to turn a resume into a deployable HTML/CSS/JS personal website, customize the bundled portfolio template, or prepare a GitHub Pages / Netlify-ready static site.
metadata:
  short-description: Build a resume-based portfolio website
---

# Resume Portfolio Site

Use this skill to create a polished static portfolio website from a candidate resume and optional target job description.

## Workflow

1. Read the candidate's resume, target roles, preferred tone, and supplied assets.
2. Create or update a profile JSON using `assets/example-profile.json` as the shape.
3. Run `scripts/generate_site.py` to copy the bundled template and apply replacements.
4. Edit the generated site directly when the resume needs richer layout changes than simple text replacement.
5. Verify the output in a browser at desktop and mobile widths.
6. Package or publish the output as a static site. GitHub Pages, Netlify, and Vercel all work.

## Generator

From the skill folder:

```bash
python3 scripts/generate_site.py \
  --profile assets/example-profile.json \
  --output ./dist
```

The generator:

- Copies `assets/site-template/` into the output folder.
- Applies literal text replacements across `.html`, `.css`, `.js`, `.json`, `.toml`, `.md`, and `.txt`.
- Copies replacement assets into the output folder, preserving template-relative paths.

## Profile JSON

Use `replacements` for text that already exists in the template:

```json
{
  "replacements": {
    "Jerry Huang": "Your Name",
    "黄嘉仪": "你的中文名",
    "新媒体运营": "产品运营"
  },
  "assets": {
    "personal-hero.jpg": "/absolute/path/to/hero.jpg",
    "assets/wechat-qr.jpg": "/absolute/path/to/wechat-qr.jpg"
  }
}
```

Keep replacements specific enough to avoid accidental changes. Prefer replacing full phrases rather than single words.

## Customization Priorities

- First viewport: candidate name, school/role, strongest proof metrics, one concise personal intro, and an optional JD matcher.
- About section: 3-4 identity cards, each with one crisp capability and evidence.
- Education/internship section: use compact cards with logos, dates, role names, and quantified bullets.
- Projects section: make the strongest project visually dominant, then add 2-3 secondary cards.
- Contact section: email, phone/WeChat, location, social link, and QR image if available.

## Responsive Requirements

Before delivery, check:

- Desktop around 1440-1920px wide.
- Narrow desktop around 900-1100px wide.
- Mobile around 390-430px wide.

Make sure navigation, visitor pill, theme toggle, music control, hero card, project cards, and contact cards do not overlap or overflow.

## Deployment

For GitHub Pages, ensure `index.html` is at the repository root or inside the configured Pages folder. For Netlify manual deploy, zip the generated output contents so `index.html` is at the zip root.
