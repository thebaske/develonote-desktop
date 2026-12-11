# Develonote desktop

Releases of the Develonote desktop app. Develonote is a document-first notes app: one written document per project, cards hung on its words, and a heap of notes not yet placed. The web app is at https://develonote.develosaur.com.

The desktop app runs Develonote in a window of its own on your computer and gives the agents you use (Claude Code and others) a tool to read and write your documents. Sign in once.

## Install on Windows

In PowerShell:

```powershell
irm https://develonote.develosaur.com/install.ps1 | iex
```

It installs for you only, with no administrator rights, into `%LOCALAPPDATA%\Develonote\app`. It starts with Windows and has an icon beside the clock: Open, Quit.

Or download `develonote-windows.zip` from the latest release, unpack it anywhere and run `start.bat`.

## For agents

With the app running, the manual is at http://127.0.0.1:41787/llms.txt.
