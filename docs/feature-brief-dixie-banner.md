# Feature Brief: Animated Dixie Flatline Boot Banner

| | |
|---|---|
| **Status** | Implemented on `dixie-flatline` (art approved 2026-12-16) |
| **Branch** | `dixie-flatline` |
| **Date** | 2026-12-16 |
| **Touches** | `Dockerfile`, `copilot-sandbox.sh`, new `dixie/dixie-banner`, `README.md` |

## 1. Summary

When an interactive shell starts in the sandbox container, it currently prints one plain line:

```
Hey bro, you're in. Run 'flatline' to access my construct.
```

This feature replaces that line with a ~4 second coloured, animated banner. A heart-monitor trace flatlines, the line breaks up into Dixie Flatline's ROM construct, Dixie gives a two-finger salute, and then the greeting types out underneath. It plays once per container, any key skips it, and it falls back to the plain line wherever it can't render properly.

## 2. Current state (project analysis)

The project is a small Docker wrapper that runs GitHub Copilot CLI in a rootless, locked-down container.

| File | Role | Relevance to this feature |
|---|---|---|
| `copilot-sandbox.sh` | Host launcher. Prints a framed `====` header ("Launching Dixie Flatline sandbox", project path), then runs `docker run --rm -it ... --hostname dixie-box ... bash` with `--cap-drop ALL`, `--cap-add CAP_NET_RAW` and `--security-opt no-new-privileges`. Mounts `$PWD` at `/workspace` and the named volume `copilot-sandbox-root` at `/root`. | Header shortened. Passes `TERM`, `DIXIE_BANNER` and `NO_COLOR` into the container. |
| `Dockerfile` | `ubuntu:22.04` with Node 22, `@github/copilot`, utilities. Line 39 appends the greeting `echo` to `/etc/bash.bashrc`. | Hook point. Installs the banner and sets the locale. |
| `README.md` | Setup and usage docs. Its sample output is out of date ("Launching Copilot sandbox container", `root@copilot-sandbox`). | Update to the new boot experience. |

Facts that shape the design:

- **The hook must be part of the image.** `/root` is a persistent named volume, so anything put in `/root/.bashrc` would not pick up image updates. The hook stays in `/etc/bash.bashrc`, and the script lives under `/usr/local`.
- **The hook only runs in interactive shells.** Ubuntu's stock `/etc/bash.bashrc` returns early when `PS1` is empty, so lines appended after that run only in interactive shells. Copilot tooling's `bash -c` calls are not affected. This must stay true.
- **An environment-variable guard doesn't work.** `docker exec` starts with a fresh environment, so an exported variable can't stop the animation replaying in exec sessions. A marker file is needed (§5, F6).
- **`TERM` inside the container is always `xterm`.** `docker run -it` sets it regardless of the host (the host here is `xterm-256color`). Colour detection only works if the launcher passes the host `TERM` through.
- **No UTF-8 locale in the image.** `LANG` is unset in the image today. Half-block art needs `LANG=C.UTF-8`.
- **Minimal image.** `figlet`, `lolcat`, `toilet` and Python are not installed. The implementation uses plain bash and ANSI escape codes, and adds no packages.
- **`shellcheck` isn't installed on the host.** Run it in a throwaway container instead (§7).

## 3. Goals

1. Show an original, head-and-shoulders ASCII/half-block portrait of Dixie Flatline giving a two-finger salute.
2. Play a short animated sequence (§6) that ends on a static portrait with the greeting underneath.
3. Keep the greeting text exactly as it is: "Hey bro, you're in. Run 'flatline' to access my construct."
4. Be fast, skippable and safe: never break non-interactive shells, and never leave the terminal in a broken state.

## 4. Non-goals

- Implementing the `flatline` command (deferred; see §9).
- Adding apt or npm dependencies.
- Sound, images or terminal-graphics protocols (sixel, kitty).
- Support for 24-bit truecolor.

## 5. Requirements

### Functional

| ID | Requirement |
|---|---|
| F1 | The first interactive shell in a container clears the screen and plays the animated banner, then prints the greeting. |
| F2 | The art is a **head-and-shoulders portrait** of an older console cowboy: short cropped hair, shades, stubbled jaw, and a faint scanline/wireframe tint so he reads as a ROM construct. The design is original, not copied or traced from existing artwork. |
| F3 | The art uses **Unicode half-blocks** (`▀▄█` with fg/bg colour per cell) and fits within **76 columns × 20 rows**. |
| F4 | **256-colour** palette: green→cyan "construct" tones, with the saluting hand in amber. |
| F5 | The total animation is **about 4 seconds** (§6). |
| F6 | **Any keypress or Ctrl-C** skips to the final frame plus the full greeting. The key is thrown away and never reaches the prompt. |
| F7 | The animation plays **once per container**, using the marker file `/tmp/.dixie-booted` (containers run with `--rm`, so each container starts without it). Later interactive shells, including nested `bash` and `docker exec`, print the plain greeting line only. |
| F8 | Running `dixie-banner` by hand always plays, whatever the marker says. |
| F9 | `dixie-banner --frame N` prints frame N as a still and exits. Used to review the art. |
| F10 | The final frame stays on screen: the portrait with **fingers at the brow**, the greeting below it, then the prompt. |

### Screen and fallbacks

| ID | Condition | Behaviour |
|---|---|---|
| S1 | Full animation, `DIXIE_BANNER=static`, or `dixie-banner` run by hand | Clear the screen (`\e[2J\e[H`) and draw at the top. |
| S2 | `DIXIE_BANNER=static` | Show the final frame and greeting, with no animation. |
| S3 | Host `TERM` lacks `256color` | Use the 16-colour version of the same palette. |
| S4 | `NO_COLOR` is set | Show the half-block shapes with no colour. |
| D1 | Later shell (marker exists) | Print the plain greeting line. No clear. |
| D2 | `DIXIE_BANNER=off` | Print the plain greeting line. No clear. |
| D3 | stdout not a TTY, or `TERM=dumb` | Print the plain greeting line. No clear. |
| D4 | Locale is not UTF-8 | Print the plain greeting line. No clear. |
| D5 | Terminal smaller than **80 columns × 24 rows** | Print the plain greeting line. No clear. |

### Robustness

- Hide the cursor during playback. On exit, always show the cursor again, reset colours (SGR) and restore the saved `stty` state.
- `INT` and `TERM` only set the skip flag; they don't exit from the trap. Bash's `read -s -n` puts back its own terminal mode as it unwinds after an interrupt. If the trap restored the terminal and exited, that unwind would leave the shell with echo off (found during testing).
- Errors in the banner must never abort `/etc/bash.bashrc`. The hook ends with `|| true`.
- Total runtime must never be more than about 4 s, and stops sooner if a key is pressed.

## 6. Animation sequence (~4 s)

| Phase | Duration | Content |
|---|---|---|
| 1. Heart monitor | ~1.0 s | A green ECG trace sweeps left to right, blips twice, then goes **flat**: a long steady line, the "flatline". |
| 2. Construct boot | ~0.8 s | The flat line bursts into scanline noise (`░▒▓`), which resolves into the portrait. |
| 3. Salute | ~1.4 s | 3–4 frames: hand rises, then two fingers touch the brow, then they flick outward, then they return to the brow. |
| 4. Greeting | ~0.8 s | The greeting types out below the portrait at about 15–20 ms per character. |

The final frame is the fingers-at-brow pose with the greeting (F10).

## 7. Design

### Files

```
copilot-sandbox/
├── dixie/
│   └── dixie-banner      # single self-contained bash script; frames embedded as heredocs
├── Dockerfile
└── copilot-sandbox.sh
```

### `dixie-banner` behaviour

1. **Parse arguments:** `--boot` (called from bashrc; respects the F7 marker), `--frame N` (prints one still, F9), or no argument (plays the banner by hand, F8).
2. **Pre-flight:** check the marker (only with `--boot`), `DIXIE_BANNER`, TTY, `TERM`, UTF-8 locale and terminal size (D1–D5). If any check fails, print the plain greeting and exit 0.
3. **Set up:** create the marker, set the `trap`, save the `stty` state, hide the cursor (`\e[?25l`) and clear the screen.
4. **Playback:** draw each frame at the top-left with `\e[H`. Wait between frames with `read -rsn1 -t <delay>`, which acts both as the frame timer and as the skip check (F6). On a keypress, jump straight to the final frame and print the full greeting.
5. **Colour:** choose the 256-colour, 16-colour or no-colour palette at start-up from `TERM` and `NO_COLOR`.
6. **Finish:** reset colours, show the cursor, print a newline and hand back to the prompt.

### Dockerfile changes

Replace the current greeting line (line 39) with:

```dockerfile
ENV LANG=C.UTF-8
COPY dixie/dixie-banner /usr/local/bin/dixie-banner
RUN chmod +x /usr/local/bin/dixie-banner \
 && echo '[ -x /usr/local/bin/dixie-banner ] && dixie-banner --boot || true' >> /etc/bash.bashrc
```

### `copilot-sandbox.sh` changes

- Replace the `====` header with one line: `▸ Jacking into <absolute project path>…`. The banner then clears it from the screen, which is intended.
- Add these to `docker run`: `-e TERM -e DIXIE_BANNER -e NO_COLOR`.

### Settings

| Variable | Values | Default | Set via |
|---|---|---|---|
| `DIXIE_BANNER` | `on` / `static` / `off` | `on` | host env, forwarded by launcher |
| `NO_COLOR` | any value | unset | host env, forwarded by launcher |
| `TERM` | host terminal type | host value | forwarded by launcher |

## 8. Delivery plan

1. **Art first.** Write `dixie/dixie-banner` with all the frames and the `--frame N` flag. The owner reviews each still on the host (`bash dixie/dixie-banner --frame N`) and approves it before anything else changes.
2. **Animation.** Add the playback, skip, fallbacks and cleanup. Test on the host.
3. **Integration.** Change the Dockerfile and launcher, and update the README.
4. **Verification** against §10.

## 9. Follow-ups (out of scope)

- **`flatline` command:** the greeting tells users to run `flatline`, but nothing defines it yet. The likely fix is a `/usr/local/bin/flatline` wrapper that runs `exec copilot "$@"`. Deferred on purpose; the greeting text stays as it is.

## 10. Acceptance criteria

Verified 2026-12-16 against an image built as `copilot-sandbox:dixie-test`, driving a pseudo-terminal through the same `docker run` flags as the launcher.

- [x] Each frame from `--frame N` was approved before integration.
- [x] `docker build` succeeds with no new apt or npm packages.
- [x] In an 80×24 terminal with 256 colours, `copilot-sandbox.sh` shows `▸ Jacking into …`, then clears and plays all four phases in about 4 s, ending on the fingers-at-brow portrait, the greeting and a prompt in `/workspace`.
- [x] Pressing a key mid-animation jumps to the final frame plus the full greeting, and the key does not appear at the prompt.
- [x] Ctrl-C mid-animation jumps to the final frame and leaves a visible cursor, default colours, sane `stty` settings (`echo icanon`) and a working prompt.
- [x] A nested `bash` and `docker exec -it <ctr> bash` print only the plain greeting, with no clear.
- [x] `docker run --rm $USER/copilot-sandbox bash -c 'echo ok'` outputs exactly `ok`.
- [x] `DIXIE_BANNER=static`, `DIXIE_BANNER=off` and `NO_COLOR=1` set on the host each behave as specified.
- [x] With `TERM=xterm` on the host, the 16-colour palette is used.
- [x] A terminal smaller than 80×24 gets the plain greeting with no clear.
- [x] `dixie-banner` run by hand inside the container replays the animation.
- [x] `docker run --rm -v "$PWD:/mnt" koalaman/shellcheck /mnt/dixie/dixie-banner /mnt/copilot-sandbox.sh` passes.
- [x] The README shows the new boot experience and documents `DIXIE_BANNER` and `NO_COLOR`.

## 11. Risks

| Risk | Mitigation |
|---|---|
| The animation gets tiresome for frequent users | Plays once per container, any key skips it, `DIXIE_BANNER=static|off`. |
| Terminal left broken after an interrupt | `trap` on EXIT/INT/TERM restores the cursor, colours and `stty`. Ctrl-C is tested by hand. |
| Non-interactive use by Copilot CLI or scripts breaks | The hook sits after the stock `PS1` guard, the script checks for a TTY, and acceptance includes a `bash -c` test. |
| Half-blocks render badly in some terminals | UTF-8 locale check, and the plain-line fallback. |
| Passing the host `TERM` causes problems when the container lacks a matching terminfo entry | Ubuntu's base image ships `xterm-256color` and common entries. If a type is unknown, the banner falls back to 16 colours. |
| Character likeness / IP | Original art drawn for this project, not traced or copied from existing artwork. |
