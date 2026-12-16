# Explosion Animation: Design

Status: proposed, not built yet.

## Goal
Every shot gets a short animation in the shooting team's colors. The player who fires sees it on **Enemy waters**. After the device is passed, the other player sees the same shot play on **Your fleet**, so they learn what happened to them.

## What plays
| Result | Animation | Length |
|---|---|---|
| Miss | Water splash: a pale ring spreads out and a few droplets jump up and fall | about 0.5 s |
| Hit | Blast: a white-hot flash, an orange fireball, 8 sparks flying out in the shooter's two team colors, then a puff of smoke | about 0.7 s |
| Sunk | Bigger blast on every square of the ship, one after another along its length (about 80 ms apart), and a quick board shake at the end | about 1.2 s |

Team colors: sparks alternate between the shooter's primary and secondary colors. Each spark has a thin white edge, so a dark or blue team color (Kansas blue on blue water, for example) still shows up. The fireball stays orange and yellow, so a hit always looks like a hit.

## How it works

### Drawing it
- `render()` rebuilds every square, so the effect is added **after** `render()` runs and is never stored in the board state.
- A new `playShotEffect(boardEl, r, c, result, shooterTeam)` finds the square, adds a temporary `.fx` child made of a few `<span>` pieces (flash, sparks, smoke), and sets `--blast-1` / `--blast-2` on it from the shooter's team. Team colors go on the effect itself because Enemy waters is colored for the *enemy* team.
- Squares normally have `overflow: hidden`. While an effect plays, the square gets an `.exploding` class that sets `overflow: visible`, `position: relative` and a higher `z-index`, so sparks can fly over the neighboring squares.
- All motion is CSS `@keyframes` (transform and opacity only, so it stays smooth on phones). Each spark's direction comes from a `--angle` custom property.
- The `.fx` element removes itself on `animationend`. A timer removes it as a backup.

### When it plays
1. **When firing** (`fire()`): after `render()`, play the effect on Enemy waters. The **Pass to …** button appears only once the animation finishes, so the device isn't handed over mid-blast. The board is already locked (`phase = "fired"`), so a second shot can't get in.
2. **On the next turn** (`startTurn()`): each player saves `lastShot = { r, c, result, shooterTeam, shipCells }` with the incoming shot. After the cover screen lifts and `render()` runs, wait about 300 ms and replay the effect on Your fleet. Clear `lastShot` afterward so it plays only once.
3. **Win**: the winning shot plays the sunk blast first, then the trophy title appears.

### Accessibility
- With `prefers-reduced-motion: reduce`, sparks, the shake and the motion are turned off. The square just fades into its hit, miss or sunk color.
- The `aria-live` text messages ("Hit!", "Miss.", "… sinks …") stay as they are, so the result still reaches screen-reader users.

## Files touched
- `script.js`: `playShotEffect()`, save `lastShot` in `fire()`, replay in `startTurn()`, delay the Pass button.
- `style.css`: `.fx` pieces, `.exploding`, keyframes for flash, sparks, smoke, splash and shake, and the reduced-motion rule.
- `ROADMAP.md`: add Milestone 5 with a test checklist.
- `README.md`: mention the animations.

## Out of scope (for now)
- Sound. It is already on the plan's nice-to-have list and can hook into `playShotEffect()` later.
- Image or sprite files: everything is drawn with CSS.

## Test (Milestone 5)
- Fire a miss, a hit and a sinking shot. Each plays its animation in the shooter's colors, and the Pass button appears only afterward.
- Pass the device. The other player sees the same animation replay on Your fleet, once.
- Try a dark-colored team and a blue team, and check the sparks are visible on the water.
- Turn on reduced motion in the OS, and check there are no sparks or shake and the result still shows.
- Play a full game to the win, and check the final blast plays before the trophy title.
- Check on a phone-sized screen that sparks at the board's edge don't cause sideways scrolling.
