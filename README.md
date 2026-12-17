# Taqueria El Sazón de Mamá: demo website

Concept site for **Taqueria El Sazón de Mamá**, 101 CR 237, Jarrell, TX 76537, (737) 215-6815.
Live: https://corbancarroll-1.github.io/sazon-de-mama-demo/

## The pitch
Google's website button goes to a Facebook page, so anyone without Facebook gets no menu or hours. This site gives a build-your-order menu, breakfast section, trucker info and a call-ahead form.

## What's real vs. guessed
| Item | Source |
|---|---|
| Name, address, phone, 4.6★/100, hours (Mon 6–3, Tue–Fri 6–5, Sat 8–3, Sun closed) | Google Maps |
| Menu items, styles and 10 meats | The shop's menu board (Google Maps photo) |
| Prices | **Not posted**: page says 'about $4' from one review; confirm |
| Cesar and family run it; semi parking; 4 salsas | Google reviews |
| Photos | Google Maps customer photos |

Look: Dela Gothic One + Public Sans, highway-sign blue / sunflower / navy.

## Stack & standards
- Plain HTML/CSS/JS, no build step. Preview with `python3 -m http.server` and open http://localhost:8000.
- Fonts self-hosted from Fontsource (SIL Open Font License 1.1, see `assets/fonts/OFL-LICENSE.txt`).
- Security: strict CSP (no inline JS/CSS, no third-party hosts), HSTS, nosniff, frame-deny, referrer and permissions policy in `_headers` and `vercel.json`. Hours JSON is validated before use and rendered with `textContent` only. Forms have a honeypot and client-side checks; they send nothing yet.
- Accessibility: semantic landmarks, skip link, visible focus, keyboard tabs and menu (Escape closes), labelled form fields with inline errors, count-ups announce only the final number, every animation off under `prefers-reduced-motion`. axe-core (WCAG 2 A/AA): 0 violations.
- Live "Open now / Closed" pill in Central Time from `data/hours.json`: the owner edits one file.

## Before going live
- Confirm everything marked with a dotted underline on the page (listed above).
- Wire the form to a real inbox or SMS service and validate on the server too; add that host to `connect-src` / `form-action`.
