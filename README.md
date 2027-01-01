# Perceptron

A private preview of Perceptron, an AI assistant that runs entirely on your own Windows PC. It helps with coding (Python, Lua and Luau), writing and tasks on your computer. Your chats stay on your PC.

Aria can also use your mouse and keyboard when you ask her to, for example to send a Discord message, or take control of your PC until you want it back. A blue frame shows around your screen while she works, and **Esc** takes control back at any time. In **voice mode** you just talk with her out loud, hands-free, and she answers out loud. She uses the Windows voice unless you add your own ElevenLabs key for a more natural one; then the text she reads out is sent to ElevenLabs.

## Install

1. Download **[Perceptron-Setup.exe](https://github.com/AIResearchengineer/perceptron/releases/latest/download/Perceptron-Setup.exe)** (under 1 MB).
2. Run it, choose a folder and the models, and click **Install**.

The installer downloads the app (about 350 MB), the model engine (about 37 MB) and the models you picked, and checks every file. Aria 2.0 is about 4.4 GB, so leave the window open until it finishes. It adds Start Menu and Desktop shortcuts.

The other files in **Releases** are what the installer downloads. You don't need to download them yourself.

Windows may say "Windows protected your PC" because the app isn't signed yet. Click **More info**, then **Run anyway**.

## Models

| Model | Download | Notes |
| --- | ---: | --- |
| Aria 2.0 (default) | 4.4 GB | Coding, writing and PC tasks. Best with 6 GB or more of graphics memory. |
| Aria 1.0 | 2.0 GB | Smaller and faster, for PCs with less memory. |
| Solara 1.5 and 1.2 | included | Perceptron's own small models. |

## Requirements

- 64-bit Windows 10 or 11
- Microsoft Edge WebView2 Runtime (already part of Windows 11)
- A graphics card with Vulkan support (AMD, NVIDIA or Intel). Without one, Aria runs on the processor, more slowly.
- About 7 GB of free disk space for the app and Aria 2.0

## Uninstall

Open **Settings > Apps > Installed apps** and uninstall Perceptron. Your chats are kept, and it asks before deleting the models.
