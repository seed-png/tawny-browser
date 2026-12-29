# Tawny

![Tawny: the light, private browser for gamers and everyone else. Free for Windows](pictures/cover.jpg)

**The light, private Chromium browser for gamers and everyone else.** No tracking, and ads and pop-ups are blocked. In our test it used **1/5 of Chrome's memory** and was just as fast. It holds back while a game is running, and works with your Chrome extensions.

**[Download the newest version](https://github.com/seed-png/tawny-browser/releases)** · **[Tawny's page](https://portalowl.com/tawny)** · **[Website: portalowl.com](https://portalowl.com)**

## What it does

- **Uses less memory:** 1/5 of what Chrome used in [our test](#memory-measured). Tabs you haven't used for 15 minutes go to sleep, and wake up when you come back.
- **Game mode.** While a game fills the screen, Tawny keeps to a small part of your processor and lets the game go first for graphics and memory. You choose how much.
- **Blocks ads and trackers** with uBlock Origin Lite, in incognito windows too.
- **Blocks pop-ups** and third-party cookies.
- **Incognito windows** are one click away on the start page, or press Ctrl+Shift+N.
- **Chrome extensions.** Add them from the Chrome Web Store.
- **Remembers your passwords,** if you say yes when it asks. They are saved on your PC only, and you can import yours from Chrome.
- **No tracking and no account.** What you do in Tawny isn't sent to us.
- **Works with AI agents.** Connect Claude Code, Codex or Cursor with one click. The agent gets its own empty browser, unless you decide otherwise. If you allow it, Tawny can sign in to a site for the agent without showing it your password.

| Game mode | Incognito |
| --- | --- |
| ![Game mode settings](pictures/game.webp) | ![An incognito window in Tawny](pictures/incognito.webp) |

## Memory, measured

| Ten tabs, left alone for 17 minutes | Memory |
| --- | --- |
| Tawny | 234 MB |
| Chrome | 1,163 MB |

That is about 1/5 of Chrome's memory.

We measured this on one PC (Ryzen 7 7800X3D, 32 GB) on December 26, 2026. Your numbers will differ with your tabs and extensions. In the speed test Speedometer 3.1, both were equal: 36.5 and 36.7.

## Install

Tawny needs 64-bit Windows 10 or 11. It installs for your user only and doesn't need administrator rights.

1. Download `Tawny-Setup-0.2.0.exe` from [Releases](https://github.com/seed-png/tawny-browser/releases) and open it.
2. We don't pay for a certificate, so Windows can say "Windows protected your PC". Select **More info**, then **Run anyway**. If Smart App Control is on in Windows 11, it can block the setup without that button.

Each release has a `SHA256SUMS` file, so you can check that your download is the real one.

## Good to know

- This is a first beta, based on Chromium 159. Chromium 160 follows as soon as ungoogled-chromium, the project we build on, has it. Tawny can look for updates once a day, and tells you when there is one.
- We have tried game mode with a test program, but not yet with many real games. Tell us how it goes.
- Netflix, Disney+ and similar services don't play, because they need a licensed video part that Tawny doesn't have.
- There is no sync with a Google account.

## Who makes it?

The people behind [PortalOwl](https://portalowl.com), which [streams your PC games to your TV](https://portalowl.com/pc).

Tawny is built on [ungoogled-chromium](https://github.com/ungoogled-software/ungoogled-chromium) and comes with [uBlock Origin Lite](https://github.com/uBlockOrigin/uBOL-home) and [Chromium Web Store](https://github.com/NeverDecaf/chromium-web-store). Thank you to everyone who works on them. All licences are in the browser: open `chrome://credits`.

This page is for downloads, news and problem reports. Tawny's own parts aren't open source; see [LICENSE.txt](LICENSE.txt).

## Something doesn't work?

[Open an issue](https://github.com/seed-png/tawny-browser/issues) and tell us your Windows version and what you did.

---

Chrome and Chromium are names of Google LLC. Tawny isn't made or endorsed by Google.
