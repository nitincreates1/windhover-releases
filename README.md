# Windhover

An AI assistant for your Windows PC. Tell it what you want done, and it works through the steps in the apps you already have. It asks before it sends, deletes, pays or signs in, and pressing Esc twice stops it.

**This is an early test version. Expect bugs, and don't rely on it for important work.**

[**Download for Windows 10 and 11**](https://github.com/nitinjaiswal001/windhover-releases/raw/main/downloads/1.0.1/Windhover-Setup.exe) ([portable version](https://github.com/nitinjaiswal001/windhover-releases/raw/main/downloads/1.0.1/Windhover-portable.zip), [checksums](https://github.com/nitinjaiswal001/windhover-releases/raw/main/downloads/1.0.1/SHA256SUMS.txt))

Version 1.0.1. You need 64-bit Windows 10 or 11, and a key from OpenRouter, OpenAI, Anthropic or Google Gemini, or a local model in Ollama or LM Studio. It starts in Dry run, where it only shows its plan.

**It has not been tested on a real Windows PC by its maker yet.** The app is also not code signed, so Windows may warn about an unknown publisher. Compare your download with the checksums before you run it. In PowerShell: `Get-FileHash .\Windhover-Setup.exe`

While a task runs, pictures of your screen go to the AI provider you choose, after you agree. Windhover has no servers of its own and collects nothing.

This repository holds the downloads and update files only. Installed copies check here for new versions and install them only when you say so.
