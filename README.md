# LightUp Interior — Project Handover & Assistant Instructions

## Production and source
- Production: https://lightupinterior.vercel.app
- GitHub: https://github.com/Nafi555/lightup-interior
- Repository: `Nafi555/lightup-interior`, default branch `main`
- Vercel project: `lightup-interior` (project ID: `prj_ClfSiwMkUDsOQtmMhwiKTIld6n9t`)
- Website language: English only.
- Brand colours: **black and orange only**, supported by white/neutral grey backgrounds. Do not introduce purple, magenta, maroon, gold, blue or other accent colours.
- Logo: the existing approved `/lightup-logo.svg`. User explicitly said the logo is correct and must not be redesigned or replaced.

## User-confirmed business details
- Office: **Plant S.R, Kandirpar, Cumilla, Bangladesh**
- Phone / WhatsApp: **01793935032**
- WhatsApp URL format: `https://wa.me/8801793935032`
- Use these details consistently in header CTA, contact section, footer, floating WhatsApp action, forms and project enquiries.

## Reference direction and originality
- User supplied https://interiorstudiobd.com/ as a partner/reference website.
- Follow its broad information architecture and interaction patterns: premium interior-design home page, clear navigation, services, portfolio/project listing, individual project details, process, about/brand information, enquiry/contact flow, FAQs and strong consultation CTAs.
- Do not copy their proprietary text verbatim, their logo/branding, testimonials, client identities, portfolio media or claim their projects/awards/metrics as LightUp's. Create original LightUp copy and use clearly-labelled demo/concept projects until the user supplies real project assets and details.
- The reference site's public page structure informed the current redesign: homepage, service categories, portfolio cards, project detail interaction, working process, about, contact, FAQs and WhatsApp enquiry.

## Current implementation (2026-12-22)
- `index.html`: single-page responsive static website with sections for hero, about, service cards, project portfolio, process, values, consultation CTA, contact, FAQ and footer.
- Existing logo is used from `/lightup-logo.svg`; do not change the logo asset during unrelated edits.
- Six illustrative demo projects are included in separate cards: residential, commercial, office and 3D concept categories. They are explicitly labelled as demo/concept examples; do not present them as completed client projects.
- Portfolio category filters: All Projects, Residential, Commercial, Office and 3D Concept.
- Clicking a project opens a detail modal with image, category, location, size and concept description. Modal closes by close button, backdrop click or Escape key.
- Mobile navigation toggles open/closed and closes after a nav selection.
- Contact form collects name, phone, service and message in the browser, then opens a prefilled WhatsApp message to the business number. It does not store submissions in a database.
- Floating WhatsApp CTA and all phone/contact links use 01793935032.
- Images are remote Unsplash URLs; internet connection is required to load them. Replace demo images with the user's actual project photos when provided.
- No admin dashboard, CMS, login, backend, database, online payment, persistent enquiry storage or editable project management is implemented. Do not claim these exist.

## Assistant safe-update procedure — read before every change
1. Read this README and fetch the latest `main` branch source before editing. GitHub is the source of truth; never rely on stale chat excerpts.
2. Inspect the current file structure and all referenced assets. Preserve the existing logo file and its exact path unless the user explicitly asks to change it.
3. Make only the requested changes. Preserve the black/orange identity, English-only copy, working responsive navigation, project filters, project modal, FAQ, WhatsApp links and contact-form behavior.
4. For any logo/header adjustment, inspect the actual `.logo` and `.logo img` CSS rules and mobile overrides. Keep the SVG aspect ratio and verify desktop/mobile display. Never replace the SVG with a raster screenshot or placeholder.
5. For new portfolio items, create a separate card and matching detail data. Use a distinct relevant image, meaningful category/location/size/description, and clearly mark fictional entries as demo/concept. Do not invent completed client work, client testimonials, awards, certifications, project counts or guarantees.
6. Keep all user-facing website content in English. Keep brand colours strictly black and orange; neutral white/grey surfaces are acceptable.
7. Test HTML/CSS/JavaScript syntax and verify mobile/desktop layouts, nav, each portfolio filter, modal open/close, FAQ, phone links and WhatsApp prefilled enquiry. Ensure form fields are URL-encoded safely.
8. Commit the reviewed source to GitHub `main`, then fetch it back to verify the saved content. Keep the README updated whenever confirmed requirements, source structure, assets, behavior, or deployment procedure changes.
9. Deploy the complete static site to the existing Vercel project. Include `index.html` and `lightup-logo.svg` (plus every other referenced local asset). Never deploy only the HTML if local assets are required.
10. Wait for deployment state READY and verify the production URL, logo, images, contact details and interactions before telling the user it is live. GitHub-to-Vercel auto-deployment has not been verified; do not assume a push publishes the site.

## Future feature boundaries
- If user asks for real admin-managed projects, editable content, persistent contact submissions, login, CRM, payment or customer management, explain that a backend/database/CMS is required and agree on scope before implementing.
- Until real project data is supplied, keep the sample portfolio explicitly marked as demo/concept.
- Do not reuse Interior Studio's text, brand assets, team photos, reviews, project descriptions or third-party client logos as LightUp's own.

## Change log
- 2026-12-22: Rebuilt the static homepage structure and interactions using the user's reference direction, preserving the existing logo. Confirmed office and phone details updated to Plant S.R, Kandirpar, Cumilla, Bangladesh and 01793935032. Added six clearly-labelled demo projects, category filters, project detail modal, process, services, contact enquiry via WhatsApp and FAQ. Production deployment must be verified separately.


## Portfolio case-study upgrade (2026-12-22)
- The six portfolio entries now open a richer project-detail modal rather than a short one-image popup.
- Each detail view includes four image views, project overview, project size, design style, room/scope list, colour palette, material direction and a WhatsApp CTA.
- Portfolio labels use **Concept Study** / illustrative concept language. These are AI-assisted design concepts and must not be described as verified completed client projects or actual commissioned work.
- The room gallery is intended to read as a coherent project story. When replacing gallery images, use images of the same interior/project and assign each image to the correct room (living, dining, kitchen, bedroom, reception, meeting room, etc.). Avoid unrelated image combinations in one project.
- Keep project card order aligned with the `caseStudies` array in the main script: card index 0 maps to data item 0, and so on. If adding, removing or reordering cards, update the data array in exactly the same order.
- Gallery thumbnails switch the main image. Modal can be closed by its close button, backdrop click or Escape key.
- Future improvement: replace generic remote stock/demo images with curated AI-generated, stylistically consistent image sets or actual LightUp project photography. Prefer one generated set per project with matching materials, architecture, furniture and lighting across all room views.
- User feedback: current project cards looked too obviously like generic demos. The goal is a polished European-inspired interior portfolio with believable room-by-room storytelling and detailed case studies, while keeping all demo/concept disclosure transparent.


## Cost estimator and reference-inspired UX update (2026-12-22)
- Added a responsive **Interior Cost Estimator** section and navigation link.
- Visitor enters only the space area in square feet; the UI displays only the approximate total budget range in BDT. It intentionally does not disclose the internal per-SFT calculation rate anywhere in visible website copy.
- Current estimate is calculated internally as area × 2,000 to area × 2,500 BDT. Example: 1,000 SFT displays ৳20,00,000 – ৳25,00,000. This is a planning estimate only, not a binding quotation; scope, materials, finishes and site conditions can change the final cost.
- After calculation, visitor can open WhatsApp with the area and estimated total range prefilled.
- Reference-inspired information architecture includes clear navigation, service discovery, category-filtered portfolio, detailed project case studies, design process, brand values, testimonials/FAQ and consultation/contact actions. Keep the implementation original to LightUp; do not copy another studio's proprietary text, assets, reviews, clients or claims.


## Functional repair and visual redesign (2026-12-22)
- Repaired malformed literal newline escape in the inline script that could prevent all interactive functions from initializing.
- Reworked the homepage into an editorial, premium layout inspired by the reference's structure: split hero with layered imagery, portfolio immediately after hero, then about, services, process, values, cost estimator, consultation, contact and FAQ.
- Kept LightUp's own black/orange identity, approved logo, English copy and actual contact details. Do not copy reference-site proprietary content, logos, client list, testimonials or unverified claims.
- Retained project filters/detail galleries, mobile menu, WhatsApp enquiry form and the total-budget-only estimator. Validate script syntax and test the main interactions before deployment.


## Interaction repair (22 Dec 2026)
- Repaired the malformed literal newline in the inline JavaScript that prevented the browser from parsing the script. This blocked the navigation menu, project filters and detail gallery, estimator, and WhatsApp contact form from initializing.
- Validated the inline JavaScript syntax before committing. The site remains a static front-end; contact and estimate requests open WhatsApp and are not stored in a database.


## Reference-led visual update (22 Dec 2026)
- Updated the homepage to use a full-width photographic hero banner and a clearer portfolio-first hierarchy, closer to the supplied Interior Studio reference structure while retaining LightUp's black/orange identity and original copy.
- Expanded the main navigation with a Home link. No unverified client logos, testimonials, awards, or project claims were copied from the reference site.


## WhatsApp pre-filled enquiries (22 Dec 2026)
- Added distinct pre-filled WhatsApp messages to Let's Talk, estimate discussion (generic fallback before calculation), footer WhatsApp, floating WhatsApp, and project detail CTA links.
- Existing Free Consultation, calculated-estimate (includes area and estimated budget range), and contact-form (includes submitted form details) messages are preserved.
- All WhatsApp CTAs open the business number +8801793935032 with an enquiry relevant to the action.
