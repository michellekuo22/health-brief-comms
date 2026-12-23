# Health Brief Comms

Clickable phone prototype announcing Furbo's Health Brief (also called Vet Brief). Plain HTML, CSS and JavaScript in one file, `index.html`, with no build step. Images and icons exported from Figma are in `a/`.

Preview: run `python3 -m http.server` in this folder, then open http://localhost:8000

## Design source
Figma file "Furbo Product 2026", page "Vet Brief"
https://www.figma.com/design/kCCnhiemYf3PmPYFVprZhB/Furbo-Product-2026?node-id=22943-38358
- Comms flow: section "122227"
- Chat, date range and brief screens: section "121128" (Vet Brief Final)

## Flow (links: add the hash to the URL)
#slide-up > #popup-1 > #popup-2 > #health-brief > #nanny-chat or #generated-brief

## Decisions so far
- Popup pages share popup 1's background. The glow, wave and BETA tag stay still.
- "Slide together": phone, UI and text slide as one piece. No fades, no micro-animations.
- Carousel dots stay in one place on both pages.
- White page background. Title: Health Brief Comms.
- "Health Brief" is used everywhere, including chat copy that says "Vet Brief" in Figma.
- The layout is drawn at 390px wide and scaled to the screen. `fit()` handles browser bars and the keyboard; `setPan()` handles the popup.

## Open questions
- How to close the popup without tapping "Try Health Brief"
- Whether popup page 1 needs a button
- 14-day brief, Eating: Figma says "330 to 306", copied from Activity. The prototype uses an estimate, "8 to 7".
- 30-day brief, Barking: 46 in the text, 49 on the chart
- Brief footnote compares every range to Nov. 29 - Dec. 5, which falls inside the 14- and 30-day ranges
