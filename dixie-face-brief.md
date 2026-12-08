# Brief: Custom splash banner for Copilot CLI

## Summary

The sandbox image installs GitHub Copilot CLI (`@github/copilot`) globally. When it starts,
the CLI plays its own animated ASCII splash banner. This feature replaces that banner with a
custom one that matches the sandbox's "Dixie Flatline" theme, so starting the agent inside
the container has its own look.

## Goals

- Turn off or hide the built-in Copilot CLI splash animation inside the container.
- Show a custom ASCII banner, animated or static, each time the CLI starts.
- Keep the change inside this repo (`Dockerfile`, `copilot-sandbox.sh`, or a new banner
  asset), so a fresh image build gives the same result.
- Leave Copilot CLI's behaviour and its arguments unchanged.

## Non-goals

- Forking or patching the Copilot CLI source code.
- Changing the CLI's interactive UI after the splash.
- Changing how the host-side launcher prints its own text.

## Proposed approach

1. **Turn off the built-in banner.** Use a supported option if one exists, such as a CLI
   flag, an environment variable or a setting in `$COPILOT_HOME` (`/root/.copilot`). Check
   which one the installed version actually supports. Avoid editing files under the global
   `node_modules`, because an `npm install` upgrade would overwrite them.
2. **Add a banner asset.** Store the custom art in the repo, for example `banner/dixie.txt`,
   and have the Dockerfile `COPY` it into the image.
3. **Wrap the entry point.** Add a small script, for example `/usr/local/bin/flatline`. It
   prints or animates the custom banner, then runs `exec copilot "$@"`. The launcher already
   tells users to run `flatline`, so that command name fits. Optionally, add a shell alias so
   that `copilot` itself shows the banner too.
4. **Animation, if wanted.** Use plain bash: draw frames with ANSI cursor control and a short
   `sleep`, keep the total under about 1–2 seconds, and let any keypress skip it.

## Considerations

- **Terminal compatibility:** detect a non-TTY or a narrow terminal and fall back to a
  static banner, or to none.
- **Upgrades:** pinning the `@github/copilot` version keeps the "turn off the built-in
  banner" step stable.
- **Opt-out:** an environment variable such as `FLATLINE_NO_BANNER=1` skips the custom
  banner, for scripts and CI.
- **Persistence:** `/root` is a named volume (`copilot-sandbox-root`). Settings written
  there at runtime outlive image rebuilds. Settings baked in at build time can be hidden by
  an existing volume.

## Open questions

- Which option does the installed Copilot CLI version offer for turning off its banner?
- Animated or static art? Which design?
- Show the banner on every start, or only the first start in each container session?

## Acceptance criteria

- Running `flatline`, or `copilot` if aliased, in a fresh container shows the custom
  banner and never the built-in one.
- After the banner, the CLI behaves exactly as before.
- The banner does not appear when output is not a TTY, or when the opt-out variable is set.
