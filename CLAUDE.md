# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

A tip calculator contained entirely in `index.html`, with inline CSS and JavaScript and no dependencies. Keep it a single file.

The owner is a beginner learning JavaScript. Keep the explanatory comments (the script is organised as `STEP 1` to `STEP 8`), update them when the code changes, prefer plain readable code over clever shortcuts, and explain how JavaScript changes work.

## Commands

There is no build, lint or test setup. To run it on macOS: `open index.html`.

## Architecture

- `calculate()` is the only function that computes and renders results. It re-reads the bill and people inputs each time; event handlers update state and then call it.
- The selected tip is the one value not read from the inputs at calculation time. It lives in the `selectedTip` variable, which must stay in sync with two pieces of UI: the `active` class on the preset buttons and the custom tip box. Choosing a preset clears the custom box, and typing a custom value clears `active`.
- Preset buttons are discovered through `.tip-buttons button` and their `data-tip` attribute, so adding a preset needs only HTML.
- The default tip of 15% is set in three places: the `active` class in the HTML, the initial `selectedTip`, and the reset handler.
