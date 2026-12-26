# A Little Midnight Magic — New Year 2027

Personalised New Year greeting site, rebuilt from Priyanshu's Christmas site
("A Little December Magic"). **Stored locally only — not published yet.**
Publish only when Priyanshu says so (exam first).

## Use
Open `index.html` or serve the folder. Personalise with query params:

```
?to=Kavya&from=Priyanshu
?to=Your%20Butter%20to%20My%20Peanut&from=Priyanshu
```

`?sender=` also works as alias for `?from=`. Deep-link a scene with
`&scene=countdown|wish|letter|midnight|finale`.

## Scenes
1. Welcome — 2027 orb, moon, personalised greeting
2. Countdown — live to local midnight 1 Jan 2027, auto-celebrates at zero
3. Make a wish — tap, fireworks, auto-advances
4. Letter — New Year note, scrollable, signed by sender
5. Midnight — Happy New Year 2027, tap anywhere for fireworks
6. Finale — keep shining, replay

## Features
- Canvas starfield + fireworks (DPR-capped, particle cleanup, pauses when tab hidden)
- Share button (Web Share API, clipboard fallback, personalisation preserved)
- Music toggle (gesture-first; `assets/music-placeholder.mp3` is the Christmas
  track as placeholder — replace with a New Year song before publishing)
- Keyboard arrows, swipe, prev/next, progress bar, scene counter, history/popstate
- `prefers-reduced-motion` respected (no fireworks/animations)
- OG/Twitter meta, theme-color, safe-area insets, mobile-first
- Faint cursive "made by Priyanshu" bottom centre, blended into background
  (never a pill) — per Priyanshu's standing rule

## Publish checklist (when he's back)
1. Replace music placeholder with chosen New Year track
2. Confirm wording / letter
3. Create repo (e.g. `new-year-2027`) + GitHub Pages, like greeting sites
4. Verify live + personalised links per category
