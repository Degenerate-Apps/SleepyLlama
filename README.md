<p align="center"><img src="docs/media/cover.jpg" alt="SleepyLlama — Bad Decisions. Good Sleep." width="100%"></p>

<p align="center"><strong>Windows x64 · Native Rust · In development</strong><br>
<a href="https://github.com/Degenerate-Apps">Degenerate Apps</a> · <a href="#what-it-does">Features</a> · <a href="#safety">Safety</a> · <a href="https://github.com/Degenerate-Apps/SleepyLlama/issues">Issues</a></p>

# SleepyLlama

**Your monitors can have a bedtime, too.**

SleepyLlama is a small native Windows tray utility in development. Give your displays names, assign optional keyboard shortcuts, and choose a group to blank at bedtime without rearranging your desktop. It is intended to make a wonderfully ordinary task less annoying.

> 🌙 **Development preview:** the generalized local candidate is staged and being tested. There is no public executable release or active update service yet. The repository will receive reviewed source and signed release metadata as the release gates are completed.

## What it does

| One display | Bedtime group | All displays |
| --- | --- | --- |
| Toggle an individual screen with a shortcut. | Pick which displays join your custom bedtime selection. | Blank or restore your configured displays, with a visible recovery path. |

- Discover one to twelve separate, unambiguous Windows displays and show their arrangement.
- Choose friendly monitor roles/names and record your own hotkeys; no default chord is imposed.
- Restore the covered screens safely and re-confirm changed layouts before trying again.
- A compact notification-area app with no mandatory accounts, background service, or runtime download.

The development candidate uses opaque black overlay windows, **not hardware monitor power or brightness controls**. It does not change resolution, disconnect displays, suspend the PC, or claim panel power savings.

## A look inside

![SleepyLlama synthetic four-display settings preview](docs/media/settings-synthetic.png)

*Actual native settings client rendered in a hidden test fixture using four invented displays, sample names and shortcut selections. This is not a real user's desktop. The first public release's interface, settings and restore options may still change.*

## Safety

- No automatic blanking or default global shortcuts. The current candidate requires an eligible layout and explicit configuration.
- Ambiguous/mirrored or stale layouts fail visible rather than guessing. Layout/session changes clear covers and invalidate the mapping.
- The update signature and payload verifier is currently an offline development fixture. Production signing identity, download/installer lifecycle, real multi-monitor QA and update rollback remain release gates.
- No telemetry or remote control service in the current candidate. Local display identity information remains on the user's device.

## Follow along

The [releases page](https://github.com/Degenerate-Apps/SleepyLlama/releases) will carry verified packages and clear instructions when the first release is ready. For now, there is no public download.

### A Degenerate Apps project

A little useful software. A little llama nonsense. Built to give your time back.

[Explore the suite](https://github.com/Degenerate-Apps) · [Report an issue or share an idea](https://github.com/Degenerate-Apps/SleepyLlama/issues)
