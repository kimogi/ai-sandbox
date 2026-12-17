# Feature Brief: Neon Dixie Boot Banner

| | |
|---|---|
| **Status** | Implemented; awaiting the owner's review of the 16-colour and `NO_COLOR` stills |
| **Date** | 2026-12-17 |
| **Relates to** | [feature-brief-dixie-banner.md](feature-brief-dixie-banner.md). The original banner is kept unchanged; this brief adds a second banner that becomes the boot default. |
| **Source asset** | `dixie/neon-dixie.gif` (the only image committed) |
| **Touches** | new `dixie/neon-dixie-banner`, new `dixie/tools/gif-to-frames`, `Dockerfile`, `README.md` |

## 1. Summary

Add a new boot banner, `neon-dixie-banner`. It plays an animation converted from `dixie/neon-dixie.gif`, a pixel-art, neon magenta and cyan portrait of a cyberpunk woman who raises her hand to her brow in a two-finger salute. The picture is cropped to her face and hand, and the background is darkened and desaturated so the face and the salute stand out at terminal size. The frames are otherwise the original GIF's own, with no added effects. The container's first interactive shell runs the new banner in place of `dixie-banner`.

`dixie-banner` (heart monitor, construct boot, salute) stays in the repo and in the image **byte-for-byte unchanged**. It can still be run by hand, but the boot hook no longer calls it.

The rest of the boot behaviour is the same as before: the banner plays once per container, any key skips it, it falls back to the plain greeting where it can't render, and it ends on a still frame with the greeting underneath.

## 2. Source asset

| Property | `neon-dixie.gif` |
|---|---|
| Size | 708 × 233 px, about 870 KB |
| Frames | 9, 180 ms each (1.62 s per loop) |
| Content | Frames 1–3: head turns. Frames 4–9: the hand rises into a two-finger salute, with the fingers at the brow in frame 9. |
| Palette | Magenta, violet, teal, cyan, black |
| Rights | Confirmed by the owner for committing to this repo |

Facts that shape the design (measured on 2026-12-17):

- **Crop.** The face and hand lie within x ≈ 123–505. The hand's furthest left point is x = 123 (frame 9); earlier frames reach x = 132–229. Her hair and the wrist are already cut off at the top and bottom of the source. The crop box **x 100–543, y 0–233** (443 × 233, ratio 1.90) holds the face and hand in all 9 frames, with at least 23 source px (about 4 terminal pixels) to spare on the left, and it matches the 76 × 40 px terminal canvas (ratio 1.90) with no stretching.
- **Scale.** At 76 × 40 px, one terminal pixel covers about 5.8 × 5.8 source pixels. The face and the salute stay readable.
- **Layout.** The old banner uses 20 art rows, a blank line and the greeting on row 22, which fits in 80 × 24. The new banner uses the same rows.
- **Tools.** The container has only `python3-minimal` (already in the image before this change), with no Pillow or ImageMagick, so all image work happens **on the developer's machine**. The host has Python 3 with Pillow 10.2.
- **Build cost.** Building the print strings in bash from stored colour numbers took about 120 ms for 9 frames of 76 × 26 (a worst case with random colours). At 76 × 40, expect about 0.15 s.
- **Character fit.** Accepted: the portrait is a mood image, not Dixie himself, and the greeting stays "Hey bro, …" word for word.

## 3. Goals

1. Show the face and hand of `neon-dixie.gif`, cropped and with a darkened background, as a 256-colour half-block animation on the first interactive shell.
2. Play the 9 frames once, about 2.6 s in total, and let any key skip it.
3. Keep the greeting text exactly as it is: "Hey bro, you're in. Run 'flatline' to access my construct."
4. Add no apt or npm packages to the image.
5. Leave `dixie/dixie-banner` unchanged.

## 4. Non-goals

- Adding effects (glitch, pulse, flicker) to the original frames. The only change to the art is the darker, desaturated background (§6.1 step 3).
- Changing `dixie/dixie-banner` in any way.
- Decoding GIFs at runtime inside the container.
- Truecolor, sixel or kitty graphics. The banner uses Unicode half-blocks only.
- Panning or zooming. One fixed crop box is used for every frame.
- Showing the whole 708 px scene.
- Animating in 16-colour or `NO_COLOR` mode.
- Changing the launcher, the once-per-container marker or the settings.
- Sound.
- Implementing the `flatline` command.

## 5. Requirements

### Functional

| ID | Requirement |
|---|---|
| N1 | The first interactive shell runs `neon-dixie-banner`, which clears the screen, plays the animation and prints the greeting. |
| N2 | The animation is drawn with **Unicode half-blocks** (`▀`, foreground = top pixel, background = bottom pixel) at **76 columns × 20 rows** (76 × 40 px), centred horizontally as in `dixie-banner` (indented 2 columns at 80). A blank line follows it and the greeting is on **row 22**. Everything fits in the 80 × 24 minimum terminal size. |
| N3 | The picture is the crop box **x 100–543, y 0–233** of each source frame, the same box for every frame. The face and the whole visible hand stay inside it in all 9 frames. |
| N4 | The 9 frames play **once**, in order, at 180 ms per frame (1.62 s). |
| N5 | **Frame 9** (fingers at the brow) is the final still. It stays on screen while the greeting types out beneath it (about 0.8 s). Total time is about 2.6 s, including about 0.15 s to build the frames before the screen clears. |
| N6 | **256-colour** is the only animated mode. Colours are matched to the nearest xterm-256 entry **in Lab space, using only entries 16–255** (the colour cube and grey ramp; 0–15 are left out because they change with the terminal theme). **No dithering.** |
| N7 | **16-colour** (`TERM` without `256color`): show only the final still, mapped at runtime through the `TO16` table (each 256-colour entry → the nearest of the **default xterm 16 colours, in Lab**). Themed terminals will shift these colours; that is accepted. No animation. |
| N8 | **`NO_COLOR`**: show only the final still as shade characters, one per cell (76 × 20; the two pixels of each cell are averaged), using **5 levels: space `░▒▓█`**. The `TOSHADE` table maps each 256-colour entry to a level, using **equal-count bins worked out from frame 9's brightness**, so the dark image doesn't come out as mostly `░`. No colour escapes and no animation. |

### Behaviour carried over from `dixie-banner` (copied into the new script)

- Any keypress or Ctrl-C skips to the final still and the full greeting, and the key is discarded.
- Plays once per container, using the **same marker** as `dixie-banner` (`/tmp/.dixie-booted`). Running `neon-dixie-banner` by hand always plays.
- `neon-dixie-banner --frame N` prints frame N as a still, for N = 1–9. `--frame all` prints every frame one after another. In 16-colour and `NO_COLOR` mode these stills are mapped as in N7 and N8.
- Falls back to the plain greeting for later shells, `DIXIE_BANNER=off`, a non-TTY or dumb terminal, a non-UTF-8 locale, or a terminal smaller than 80 × 24.
- `DIXIE_BANNER=static` shows the final still and the greeting with no animation.
- The cursor, SGR and `stty` restore logic, the rule that INT/TERM only set a flag, and the `|| true` on the hook.
- The greeting's colours and the amber highlight on `'flatline'`, as in `dixie-banner`.

## 6. Design

### Files

```
dixie/
├── dixie-banner          # unchanged; installed but no longer hooked
├── neon-dixie-banner     # new: player + embedded frame data
├── neon-dixie.gif        # source asset (kept for future reuse)
└── tools/
    └── gif-to-frames     # dev-time: GIF -> data section of neon-dixie-banner (Python 3 + Pillow)
```

Only `neon-dixie.gif`, `gif-to-frames` and `neon-dixie-banner` are committed. No remade GIF is stored. Only `neon-dixie-banner` and `dixie-banner` go into the image.

The earlier `dixie/tools/remake-gif` (which added window, pulse and glitch effects) is deleted. No effects are added to the original frames.

### 6.1 Convert (`dixie/tools/gif-to-frames`)

A single Python 3 + Pillow script, from the original GIF to the frame data, all in memory:

1. **Load** the 9 frames of `neon-dixie.gif` as RGB. Fail if the size or frame count isn't 708 × 233 × 9.
2. **Crop** each frame to x 100–543, y 0–233. **Check that the hand fits:** fail if any frame has hand or face pixels (the lavender skin colour, at least 3 pixels in a column) within 8 px of the crop's left edge. This protects the crop if the numbers are changed later.
3. **Bleak background:** build a soft mask of the face, neck and hand from the lavender skin colour (remove specks with a 7 px opening, join the shapes with a 15 px closing, fill the holes of the eyes, lips and nostrils, then feather the edge with a 3 px blur). Everything outside the mask is desaturated to `BG_SAT` = 0.35 and dimmed to `BG_DIM` = 0.45, so the face and hand stand out. Inside the mask, the pixels are unchanged. After xterm-256 matching, the dimmed background falls almost entirely on the grey ramp (232–255), because the colour cube has no dark tinted entries; the magenta and cyan neon are no longer visible. Raise `BG_SAT` and `BG_DIM` to bring some colour back.
4. **Resize** to 76 × 40 px with Lanczos. No sharpening.
5. **Colour match** each pixel to the nearest xterm-256 entry in Lab space, using entries 16–255, with no dithering.
6. **Write** the marked, generated section of `dixie/neon-dixie-banner` in place:

```bash
# >>> generated by dixie/tools/gif-to-frames — do not edit >>>
# source: neon-dixie.gif sha256=<hash>  pillow=<version>
F1=( '<152 hex chars>' ... )   # 40 strings, one per pixel row, 2 hex chars per pixel
...
F9=( ... )
TO16=( ... )                   # 256 entries: 16-colour index
TOSHADE=( ... )                # 256 entries: shade level 0-4
# <<< end generated <<<
```

The data is about 6 KB per frame, **about 55 KB** for all 9.

7. **`--preview PATH`** also writes a preview GIF made from exactly the data being embedded (76 × 40, xterm-256 colours, 9 frames, 180 ms), plus an 8× enlarged copy with hard pixel edges. The owner reviews these before the bash player exists.

**Reproducible:** the same GIF and the same Pillow version always give a byte-identical script, so running the tool again leaves no git diff. This is not checked in CI. If the installed Pillow version differs from the one in the header, the tool **warns but still runs**.

### 6.2 Play (`dixie/neon-dixie-banner`)

The script is a single, self-contained bash file. It copies the guard, skip and restore logic from `dixie-banner` rather than sharing a library, so that `dixie-banner` stays untouched.

1. Run the guards (TTY, `TERM`, locale, size, `DIXIE_BANNER`, marker), as `dixie-banner` does.
2. **Build:** turn the hex rows into one print-ready string per frame, two pixel rows per terminal row, and emit an SGR code only when the colour pair changes. This takes about 0.15 s and happens before the screen clears. In 16-colour and `NO_COLOR` mode, build only the final still, through `TO16` or `TOSHADE`.
3. **Play (256-colour only):** hide the cursor and clear the screen. For frames 1–9, draw the frame with a single `printf` at `\e[H` (no clear between frames), then wait with `read -rsn1 -t 0.18`, the same timer and skip check `dixie-banner` uses.
4. **Settle:** frame 9 stays on screen. The greeting types out on row 22 at about 12–20 ms per character.
5. On a skip, draw frame 9 and the full greeting at once, then restore the terminal.

### Settings

No new settings. `DIXIE_BANNER`, `NO_COLOR` and `TERM` mean the same as in `dixie-banner`, and both scripts share the `/tmp/.dixie-booted` marker. Only one banner plays per container.

### Dockerfile and launcher

- `COPY` and install `dixie/neon-dixie-banner` to `/usr/local/bin/neon-dixie-banner`, next to the existing `dixie-banner`.
- Point the `/etc/bash.bashrc` hook at `neon-dixie-banner` instead of `dixie-banner`, keeping `|| true`.
- The GIF and `tools/` are not copied into the image.
- No launcher change.

### Documentation

- `README.md`: describe the neon banner as the boot banner, say that `dixie-banner` is still available to run by hand, and document regeneration (`dixie/tools/gif-to-frames [--preview PATH]`, with Python 3 + Pillow on the host).
- `feature-brief-dixie-banner.md` is not marked as superseded. The original banner still exists.

## 7. Delivery plan

1. **Converter and preview.** Write `dixie/tools/gif-to-frames` (crop with the hand check, bleak background, resize, colour matching, tables, `--preview`). Delete `dixie/tools/remake-gif`. The owner reviews the preview GIFs. Tune only through the named settings until approved.
2. **Embed.** Create `neon-dixie-banner` with the generated section and `--frame N`. The owner reviews the stills in 256-colour, 16-colour and `NO_COLOR`.
3. **Player.** Add the guards, the frame build, the play-once loop, the settle step, skipping and the terminal restore. Check the timing (about 2.6 s).
4. **Image.** Update the Dockerfile install and the hook.
5. **Docs and verification** against §8.

## 8. Acceptance criteria

- [x] `dixie/dixie-banner` is byte-for-byte unchanged (`git diff` is empty for it).
- [x] Running `dixie/tools/gif-to-frames` again leaves no git diff, and with a different Pillow version it warns and still runs.
- [x] `dixie/tools/remake-gif` and any remade GIF are gone; `neon-dixie.gif` is the only committed image, and no effects are added to its frames.
- [x] `gif-to-frames` fails if the crop's left edge comes within 8 px of the hand in any frame.
- [x] `--preview` writes 76 × 40 and 8× GIFs that match the embedded data. The owner has approved them.
- [x] The face and the whole visible hand are inside the picture in all 9 frames.
- [ ] `bash dixie/neon-dixie-banner --frame N` works for N = 1–9 and looks right in 256-colour, 16-colour (`TERM=xterm`) and `NO_COLOR=1`.
- [x] In an 80 × 24 terminal with 256 colours, the first shell plays the 9 frames once, holds frame 9, types the greeting on row 22, and finishes in about 2.6 s. (Measured: 2.4 s.)
- [x] In 16-colour and `NO_COLOR` mode, the first shell shows the final still and the greeting, with no animation.
- [x] A keypress or Ctrl-C mid-animation jumps to frame 9 and the full greeting. The terminal is left sane (cursor visible, colours reset, `echo icanon`), and the key doesn't reach the prompt.
- [x] A nested `bash` and `docker exec` print only the plain greeting. (Verified with a nested `bash`; `docker exec` uses the same marker.) `bash -c 'echo ok'` outputs exactly `ok`.
- [x] `DIXIE_BANNER=static|off`, a non-UTF-8 locale and a terminal smaller than 80 × 24 behave as specified.
- [x] `dixie-banner` is still installed in the image and plays when run by hand.
- [x] The image builds with no new apt or npm packages, and contains no GIF, no `tools/` and no GIF tooling.
- [x] `neon-dixie-banner` is under 100 KB.
- [x] `shellcheck` passes on `dixie/neon-dixie-banner` and `copilot-sandbox.sh`.
- [x] The README describes the new banner and how to regenerate it.

## 9. Risks

| Risk | Mitigation |
|---|---|
| 256-colour matching muddies the neon palette or the face | Match in Lab space; review the `--preview` GIF, which uses the real terminal colours, before writing the player. |
| The skin mask misses part of the face or hand, or catches background | The mask is cleaned with an opening and a closing and has its holes filled; check every frame in the preview. The mask's sizes are named settings. |
| A later crop change clips the hand | The tool's hand check fails the conversion. |
| The build step delays the first prompt | Expected at about 0.15 s. If it is noticeably slower on real hardware, build frame *i*+1 during frame *i*'s 180 ms wait. |
| Slow drawing causes flicker | Draw each frame with one `printf` at `\e[H`, with no clear between frames, and emit SGR codes only when the colour changes. |
| The copied guard and restore logic drifts from `dixie-banner` | Accepted, to keep `dixie-banner` untouched. Fix both by hand if a bug is found. |
| Themed terminals shift the 16-colour still | Accepted; 16-colour mode is a fallback. |
