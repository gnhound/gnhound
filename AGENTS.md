# GNHOUND
Interactive pixel-art web art at https://gnhound.com, deployed from main/root via GitHub Pages. Keep CNAME and DNS intact.

## Art direction
A quiet moonlit forest with a black Groenendael-inspired dog, pointed ears, long fur and yellow eyes. Dark navy and purple, limited retro 8-bit palette, crisp pixels. No visible navigation, titles, text or scrollbars. Preserve the existing forest and character identity unless requested. Responsive desktop and mobile, including Instagram's in-app browser.

## Implementation
Static HTML/CSS/JS, Canvas, no backend. Keep pixel smoothing disabled and full transparent sprite frames; never animate by overlaying rectangular background crops. Keep consistent frame dimensions, foot baseline and facing direction. Test walk/idle transitions, both directions, narrow mobile viewports, touch and reduced-motion preference. No unsolicited push or deployment; ask the owner to approve changes.

## Roadmap
- v0.2.1: fix walking sprite artifacts; verify on desktop and phone.
- v0.3: natural walk, idle, sit, sleep, stretch and howl animations; state machine with sensible randomized transitions.
- v0.4: subtle click/touch interactions and hidden easter eggs.
- v0.5: rare environmental events, optional user-activated ambience, weather.
- v1.0: visual polish, cross-browser testing, accessibility and optimization.

Work on one version at a time. Before changing code, inspect existing files and explain the approach. Preserve previously working behavior. Report test results and unresolved problems accurately.
