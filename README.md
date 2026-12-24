# Clack Plus

[![License: MITNC-1.0](https://img.shields.io/badge/License-MITNC--1.0-red.svg)](LICENSE)
[![GitHub stars](https://img.shields.io/github/stars/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/stargazers)
[![GitHub forks](https://img.shields.io/github/forks/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/forks)
[![Last commit](https://img.shields.io/github/last-commit/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/commits)
[![Issues](https://img.shields.io/github/issues/songoao25/clack-plus-releases)](https://github.com/songoao25/clack-plus-releases/issues)

**English** | [简体中文](README.zh-CN.md)

A cat that lives on your desktop and types along with you.

macOS 13+ · Apple Silicon & Intel · ~1 MB · no account, no telemetry

## Download

Grab the `.dmg` from [Releases](../../releases). The `.zip` contains the same app if you prefer it.

## Install

1. Open the disk image and drag **Clack Plus** into *Applications*.
2. The build is not notarized, so macOS warns on first launch: open *System Settings → Privacy & Security*, scroll down, click **Open Anyway**. (Right-clicking the app and choosing *Open* also works.)
3. Clack Plus asks for **Input Monitoring**. Enable it under *Privacy & Security → Input Monitoring*, then click **Restart** in the app's welcome window.
4. Optional: enable **Accessibility** too. That lets it recognise password fields precisely instead of falling back to the system-wide secure-input flag.

## What it does

- **Types along** — every key lights up on the little keyboard, with a name bubble
- **Wakes and sleeps** with you; fourteen-second idle blink, naps when you leave
- **Makes itself scarce** when an app goes fullscreen, when an app you picked is in front, or while the system is recording — and comes back on its own
- **Hide for 30 minutes** when you need a quiet screen
- **Password fields** — no key names, no characters. The pet never receives characters at all, only key codes
- **Eight cats**, with a hand-over animation and optional auto-swap
- **Resize** 30%–200%, mirror mode, reduced motion
- **Global hotkeys**, all rebindable
- **Click-through**, so it never blocks a click

## Hotkeys

| Action | Default |
| --- | --- |
| Show / hide | ⌃⌥C |
| Bigger / smaller | ⌃⌥= / ⌃⌥- |
| Settings | ⌃⌥, |
| Hide key names | ⌃⌥P |
| Click-through | ⌃⌥T |
| Hide for 30 minutes | ⌃⌥H |

All of them can be changed in *Settings → Shortcuts*.

## Privacy

Key codes and the cursor position are used locally to drive the animation. No keystroke history, no clipboard access, no network requests.

## Credits

The cat scene and artwork come from [Clack Clack](https://github.com/Chingyim/Clack-Clack) by Chingyim, used with thanks. Clack Plus is an independent macOS shell around that scene; this repository distributes installers only — no source code.

## Known limits

- Not notarized, so the first launch needs the *Open Anyway* step.
- Third-party meeting apps are not detected automatically; add them under *Settings → 用这些应用时* to hide the pet while they are in front.
- Password detection is exact only with Accessibility permission; without it the system-wide secure-input flag is used.

## License

Licensed under [MITNC-1.0](LICENSE) (MIT + No Claude): MIT-style terms for everyone except Anthropic, PBC and its affiliates.
