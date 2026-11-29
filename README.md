# AgentHalo pitch deck (Slidev)

Chedly's story, 15 slides (no backup), a 6-minute pitch, numbered bottom right, in the reference deck's look: black, lime #ABE73B, Outfit (a free stand-in for Garet), pill bands and notched lime cards. Codes and logs stay in JetBrains Mono, like the product.
The full script, with timings and speakers, is in the speaker notes.

## Run it (Windows PowerShell, macOS or Linux)

```
cd agenthalo-pitch
npm install
npm run dev
```

- **Audience view:** http://localhost:3030. Put it on the projector and press `F` for full screen.
- **Presenter view, with the script, the next slide and a 6-minute countdown:** http://localhost:3030/presenter. Keep it on your laptop.
- **Keys:** `→` or `Space` for the next click or slide, `←` to go back, `O` for the overview.
- **Offline:** the fonts are bundled, so after `npm install` no internet is needed on stage.

## Before the pitch

1. **Fill the blanks.** In `slides.md`, search for `[X]`, `[Y]`, `[Z]` (results from `eval/results/summary-*.md`), `[Name` and `[30]`. They show an amber dashed underline until you remove `class="fill"`.
2. **Start on the black slide.** Click when S1 starts speaking, and "08:00" types itself in.
3. **Plan B.** `slides-export.pdf` is the same deck as a PDF. Re-export after editing:
   ```
   npx playwright install chromium   # once
   npm run export                    # → slides-export.pdf
   ```

## Animations

- **Where they live:** `styles/theme.css`. They play when a slide appears or on a click; go back and forward to replay one.
- **Count-up:** the "80 seat-years" counter is `components/CountUp.vue`. Use `<CountUp :to="12" />` for your result numbers too.
- **The live demo slide:** its click reveals a still of the block card and the map. Use it only if the live demo dies.

## Files

- `slides.md`: the slides. Each `---` starts a slide; the HTML comment at the end of a slide is its script. `deco: a|b|c|d|e|none` in a slide's frontmatter picks its decoration.
- `components/`: `HaloMark` (the logo, with its halo colour), `BlockedCard` (the panel's block card, with the same wording as the extension), `FlowMini` (the map), `CountUp`.
- `styles/theme.css`: layout and animations · `styles/reference.css`: the reference look (wins over theme.css) · `slide-bottom.vue`: the decorations.
