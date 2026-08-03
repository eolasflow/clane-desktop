# Clane AI Desktop

Windows desktop app for [Clane AI](https://clane.ai).

**[Download the latest release](https://github.com/eolasflow/clane-desktop/releases/latest)** — run the `.exe`. One click, no Node.js, no terminal. Python and the document toolchain are bundled.

> **Windows will warn you on first run.** The installer is not code-signed yet, so SmartScreen shows *"Windows protected your PC"* with an unknown publisher. Choose **More info → Run anyway**. A signing certificate is in progress; until then the warning is expected.

## What it adds over the web app

The desktop app signs into the same workspace and adds what a browser cannot do:

- **Work on your own files** — read, write and edit in a folder you choose. Each task is bound to its own folder, so one chat's output never lands in another's.
- **Run code locally** — Python, Node and shell run on your machine, in that task's folder, using the bundled runtimes.
- **Real context** — the agent sees the paths and folders you have actually granted it, and nothing else.

Every folder the agent can reach is one you approved. Manage or revoke access under **File → Manage Local Access**.

## Requirements

Windows 10 or 11, 64-bit. About 400 MB on disk after install.

## Updates

The app checks for updates in the background and applies them on next launch.

## About this repository

This repo hosts the installer downloads and the auto-update feed. The application source is not public.

Found a bug? [Open an issue](https://github.com/eolasflow/clane-desktop/issues).
