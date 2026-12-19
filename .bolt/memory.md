# Project memory

## Product intent & audience

- Personal portfolio website for João Carlos Lima; visitors are potential clients/employers viewing projects and contact info.
- Imported from GitHub (originally built with v0); user wants to continue the existing project, not rebuild it.

## Brand personality & voice

- Professional, premium, technology-inspired personal brand.

## Visual design & UX direction

- Premium dark theme with a purple accent color.
- Existing features to preserve: navigation menu, price calculator, animations, responsive layout.
- Uses Font Awesome icons (loaded via existing stylesheet).
- Project cards use real on-topic photographs (proj1/proj2/proj3 files remain in `imagens/` but are no longer referenced).

## Decisions, constraints & rationale

- Originally a plain HTML/CSS/JavaScript static site with no framework; it runs from the same `index.html` as before.
- Minimal Vite setup was added solely so Bolt's preview panel can launch the site (it previously showed "No preview available" because there was no project manifest/preview command). Production build verified successful.
- Build shows one harmless warning about the existing script tag; script tag was cleaned up to keep the build clean.
- No unnecessary rewrites of existing files; preserve all working functionality and design.
- Contact section originally had no email/phone displayed; both were added as clickable links (`mailto:` / `tel:`) styled with existing fonts and purple accent.
- Project card images (ToDo List, Maratona, Casa Bela) replaced with real photographs.
- Workspace is not directly connected to the GitHub repo; syncs happen via Bolt's GitHub sync/publish option in the header.
- Changes should be tested before being considered complete.

## Open questions & assumptions

- Email and phone are placeholders; awaiting real values from user to swap in. (No secrets should ever be stored here regardless.)
- Whether user will provide additional real project photographs for future projects.