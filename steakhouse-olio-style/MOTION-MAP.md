# MOTION MAP — OLIO reel (webspry, 31.9 s) → Ember & Oak rebuild

Studied from `~/workspace/style-refs/reel-DhLl9AWzmAn/reel.mp4`, dense frames at
6 fps (182 frames) plus the 16 sparse frames. Times below are reel time; the
reel is a screen recording of the site being scrolled, so reel time ≈ scroll
progress. The promo frame (desktop + phone mockups, side annotations) is not
site motion and is ignored.

## The grammar (what makes it attach)

1. **Scroll = time.** The header clock chip advances with scroll (12:00 PM →
   2:00 PM → 2:30 PM → 5:30 PM → 6:30 PM → 8:15 PM) and the light follows the
   clock. The visitor is not scrolling a page; they are spending a day.
2. **The dish is the actor; the world changes around it.** Plates never fade
   in. They glide in from the right with weight — translate + a few degrees of
   rotation — and *settle* (decelerate, rotation → 0), like a plate set down
   on marble. The same plate then holds center while light, candles, and
   night happen around it.
3. **Small things pop in sequence after the dish lands.** One sauce bowl pops
   in at the plate's feet ~0.3 s after it settles; text lines land one at a
   time; the + button pops last. Staggers run ~120–250 ms.
4. **Text slides, never fades.** Lines come in horizontally, staggered,
   timed to land with the photo moves.
5. **Light moves across the scene; it does not dim.** Day→night is a warm
   golden wash that travels left→right across the frame while edges fall
   dark — a sweep, not a dimmer switch.
6. **Backgrounds carry across beats.** The ember field stays on screen for
   two story beats while text and a photo card swap on top of it. Sections
   hand off; they do not cut.
7. **Interactive objects are physical.** The booking clock is a real clock
   on the table — you drag the hand. The menu's dish photo follows your
   selection down the list and grows.
8. **Micro-motion everywhere:** a peppercorn drops through the gold scene,
   garnish (rosemary, garlic) drifts on the marble at a slower rate than the
   plate (parallax layers), embers breathe, leaf shadows float on the marble.

## Scene by scene

### S1 · Hero at noon (0.0–1.0 s)
Board (steak, three sauce bowls, sides) rests right of center at moderate
size on pale marble. Giant ghost "OLIO" letters behind everything. Headline
left: "Steak, from noon to midnight." Clock chip 12:00 PM. Leaf shadows
drift almost imperceptibly on the marble.

### S2 · The push-in (0.8–2.2 s)
Scroll becomes a camera move: the board scales up steadily (~1× → ~1.5×)
and drifts left/down until the sauce bowls are foreground-large and the
board crops off the right edge. Nothing fades; everything glides on the
same ease. Mid-zoom the headline cross-slides to "Steak, sides, sauces.
You choose." Clock 12:00 → 1:15 PM.

### S3 · Dish swap — Tomahawk (2.2–3.2 s)
The over-zoomed board keeps sliding/scaling off and the Tomahawk plate
slides in from the right, slightly rotated, and settles flat. Text lines
slide in from the left in order: name → weight/price → description →
+ Add button (pops last, small overshoot). One sauce bowl pops in at
bottom-center after the plate lands. Clock 2:00 PM.

### S4 · Dish swap — T-Bone (3.2–4.8 s)
Same grammar, second dish. Plate in from the right with settle. A rosemary
sprig (top) and a garlic bulb (bottom-left) sit on the marble and drift at
a slower rate than the plate — two parallax layers. Clock 2:30 PM.

### S5 · The light sweep (4.8–6.5 s)
Full-bleed photo: steak on a black plate. A warm golden wash travels
across the scene from the left; highlights move, edges fall toward dark.
A single peppercorn drops through frame mid-scene (tiny, easy to miss,
makes it feel filmed). Text slides in line by line: "Late in the day,
the light turns gold." Clock 5:30 PM.

### S6 · Candles (6.5–10 s)
The same plate holds center. Candles glow in around it one by one; bokeh
string lights bloom in the dark background. The actor does not move —
the world does. "Then the candles." Clock 6:30 PM.

### S7 · Midnight (10–12 s)
Top-down: plate bottom-right on marble, three candles lit, deep night.
"We are open until midnight." + gold Book button slides up. Clock 8:15 PM.

### S8 · The menu (12–16 s)
Dark scene. Rows glide in staggered from below. A circular dish photo
floats OVER the list: it enters small beside the active row, follows the
selection down the list, and grows ~2× as it travels. The active row gets
a gold underline sweep and a tiny flame marker; tapped rows earn a
checkmark. On mobile the same rows carry round thumbs and checkmarks.

### S9 · Story over live fire (16–20 s)
One continuous full-bleed ember field, two beats. Beat 1 text slides in:
"It started with fire." The ember cluster at center breathes (glow pulses
slowly). Then a photo card — the board, top-down — rotates in over the
embers in 3D, tilted like a print laid on coals, while beat 2 text
replaces beat 1: "Built on craft, not trends." The background never
leaves; that is the handoff.

### S10 · Rooms (20–24 s)
Split stage: dark text panel anchored left; the photo on the right
cross-slides garden → tree room. Text swaps with a short slide. The
panel is the constant; photos hand off to each other.

### S11 · Booking clock (24–28 s)
A giant physical clock sits on the marble. Dragging turns the hand (and
the table shadow) — time is an object you grab. The form lives in a dark
card beside it; day chips fill gold with a sweep when tapped.

### S12 · Ember finale (28–32 s)
The ember field returns and the coals ignite into the OLIO wordmark,
letter by letter — the logo is made of fire. "Back to noon" loops the day.

## How this maps onto Ember & Oak (this rebuild)

| Reel beat | Our build |
|---|---|
| S1–S4 pinned dish stage, push-in, plate set-downs | Hero + spotlight + band become ONE pinned show (340vh track, sticky stage). Board push-in (scale/drift), T-Bone plate glides in rotated and settles, candles scene rises over it. |
| Sauce-bowl pop sequence | In the T-Bone beat, price line, paragraph and Add button pop in sequence after the plate lands (staggered scale/slide). |
| S5 light sweep | A warm gradient layer sweeps left→right across the stage tied to show progress, on top of the existing photo grade — light travels, not dims. Plus two rising ember sparks in the candle scene (the peppercorn's cousin). |
| S8 menu disc | A circular dish photo floats over the menu list on desktop, glides to the hovered/focused row and grows; rows get the gold underline sweep; dishes enter with the set-down move (drop + tiny rotation + overshoot settle), replayed on tab switches. |
| S9 ember card | The board photo returns as a tilted card over the story's ember field, rotating in as you scroll; ember background gets a slow scrub-zoom so the field feels alive. |
| S10 rooms | Room cards slide in from opposite sides and settle; photos keep parallax and gain a slow scale scrub. |
| Overlap handoffs | Rooms slide over the story's ember edge and Booking slides over Rooms (rounded tops, negative margins) — no hard cuts. |
| Micro-motion | Header clock dot breathes; dish thumbs pop when a dish is added; buttons nudge. Body text stays still. |

## Tech guardrails (kept from the glitch war)
Transform/opacity only (the one pre-existing hero filter grade stays).
rAF-throttled scroll work, passive listeners. No backdrop-filter animation,
no animated blur. `prefers-reduced-motion` → the pinned show never engages;
the page renders as the static stacked site. No-JS → same static site.
