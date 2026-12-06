# Clash AI Coach

An Android screen-reading coach for Clash Royale. It watches the match through Android's own screen-capture API and suggests what to play, where to place it, when to play it and why, with an elixir cost and a confidence number for every call.

Strictly read-only: it never plays for you, never injects input, and never touches the game process. No network permission either, so nothing leaves the phone.

## Install

1. Download `ClashAICoach-1.0.apk` from [Releases](../../releases/latest).
2. Tap the file on the phone and allow "install unknown apps" for the app you opened it from.
3. Open Clash AI Coach, press START and allow screen capture.

## What it reads

- Elixir bar fill, both sides' health bars, unit positions and hand-slot changes, all from the captured frame.
- Card identity is inferred from unit size and role, not from card art; the opponent's hand and elixir are estimated, never read.

## Notes

Recommendations are advisory. Screen-reading tools are your own call under Supercell's terms of service.
