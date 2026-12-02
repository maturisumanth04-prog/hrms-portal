# HRMS & ERP Portal — 77-screen interactive prototype

An end-to-end, high-fidelity prototype of a multi-tenant **HRMS & ERP employee portal** — 77 connected screens covering the full employee lifecycle, from first sign-in through attendance, leave, onboarding, records and tenant administration.

Built as a single self-contained HTML file with its own lightweight template/rendering engine, a shared design-token system, full **light + dark theming**, and a **responsive layout** that reflows from desktop down to a mobile app shell.

> **Live demo:** enable GitHub Pages for this repo (Settings → Pages → deploy from `main` / root) and open `index.html`.
> **PDF walkthroughs:** [`exports/HRMS-Portal-77-screens-light.pdf`](exports/HRMS-Portal-77-screens-light.pdf) · [`exports/HRMS-Portal-77-screens-dark.pdf`](exports/HRMS-Portal-77-screens-dark.pdf)

---

## Preview

| Workspace picker | Team attendance (light) |
|---|---|
| ![Workspace picker](screenshots/workspace-picker.png) | ![Attendance light](screenshots/attendance-light.png) |

| Team attendance (dark) | Mobile layout |
|---|---|
| ![Attendance dark](screenshots/attendance-dark.png) | <img src="screenshots/mobile.png" width="260" alt="Mobile layout"> |

---

## What's inside

**77 screens across 7 areas of the product:**

| Area | Screens | Covers |
|---|:--:|---|
| Entry & access | 9 | Splash, multi-tenant workspace picker, candidate & employee sign-in |
| My day | 15 | Clock in/out toggle, attendance, timesheets, requests, approvals |
| Manager | 6 | Team attendance, regularisation, work-from-home, shift configuration |
| Records | 19 | Employee directory, profiles, add-employee, documents, balances |
| IT service desk | 3 | Tickets, assignment, resolution |
| Administration | 17 | Tenants, org structure, leave policies, policy assignment, ledgers, audit |
| Onboarding | 8 | New-employee onboarding flow, offer letters, templates |

## Highlights

- **One self-contained file.** The whole portal ships as a single `index.html` — no build step, no dependencies, no network calls. Open it and it runs.
- **A small template engine.** Screens are data (`{file, name, css, js, body}`) rendered through `{{…}}` lookups, `<sc-for>` loops and `<sc-if>` conditionals — a deliberate exercise in building just-enough framework rather than reaching for one.
- **Design-token system.** Every colour, space and type ramp is a token with light and dark palettes (see [`design-system/`](design-system/)). Theming is a single attribute flip, not a restyle.
- **Light + dark, done properly.** All 77 screens are checked for tone and text contrast in both themes. Toggle lives in the viewer; the portal opens in light mode.
- **Responsive to mobile.** Container-query breakpoints collapse the rails into a hamburger drawer, drop card grids to a single column, turn popovers into bottom sheets, and scroll wide tables — the desktop ERP becomes a usable mobile app shell.

## Repo layout

```
.
├── index.html                      # the portal (open this / GitHub Pages entry)
├── HRMS-Portal-77-screens.html     # identical copy, explicit name
├── exports/                        # print-ready PDF walkthroughs of all 77 screens
│   ├── HRMS-Portal-77-screens-light.pdf
│   └── HRMS-Portal-77-screens-dark.pdf
├── screenshots/                    # preview images
├── design-system/                  # extracted design tokens (CSS + JSON)
└── README.md
```

## Demo accounts

The prototype has no backend — these demo addresses appear on the candidate sign-in to show role-based access. Any six-digit code is accepted.

| Role | Email |
|---|---|
| Employee | `demo.employee@acme.com` |
| Manager | `demo.manager@acme.com` |
| HR admin | `demo.admin@acme.com` |

All other names, companies and emails in the prototype are fictional sample data (`@example.com`).

## Running it

No tooling required.

```bash
# clone, then just open the file
open index.html          # macOS
start index.html         # Windows
xdg-open index.html      # Linux
```

Or serve it locally:

```bash
python3 -m http.server 8000
# then visit http://localhost:8000
```

Use the controls in the viewer to switch screens, toggle **light / dark**, and preview **Desktop / Laptop / Tablet / Phone** widths.

## Notes

- All names, companies and data in the prototype are **fictional sample data** for demonstration.
- This is a UI/UX prototype — flows and screens are interactive, but there is no backend.

## License

[MIT](LICENSE)
