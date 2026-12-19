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

- Architecture: plain HTML/CSS/JavaScript static site — no framework, no package.json; terminal "missing package.json" error is expected/harmless. Site runs by loading the HTML file directly.
- No unnecessary rewrites of existing files; preserve all working functionality and design.
- Contact section originally had no email/phone displayed; both were added as clickable links (`mailto:` for email, `tel:` for phone) styled with existing fonts and purple accent.
- Project card images (ToDo List, Maratona, Casa Bela) replaced with real photographs.
- Workspace is not directly connected to the GitHub repo; syncs happen via Bolt's GitHub sync/publish option in the header.
- Changes should be tested before being considered complete.

## Open questions & assumptions

- Email and phone are placeholders (`joaocarloslima.dev@gmail.com`, `+55 (11) 98765-4321`); awaiting real values from user to swap in. (No secrets should ever be stored here regardless.)
- Whether user will provide additional real project photographs for future projects.