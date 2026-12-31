# WinLifeLog

English | [日本語](README_ja.md)

**A log of your PC: when it started, shut down and slept, and how long startups and shutdowns took.**

WinLifeLog is a desktop app for Windows. It automatically records when your PC starts, shuts down and sleeps, where the time goes during startup and how long shutdown takes, so you can look back with lists, charts and a calendar. The screens are available in Japanese and English.

**Product page: <https://www.usarasoft.com/winlifelog/en/>**

![Timeline: active, idle, locked and sleep time on a time axis](docs/images/timeline-en.png)
*Timeline. The records shown in the screenshots are sample data.*

![Boot & Shutdown: the time each stage of a startup takes](docs/images/analysis-en.png)
*Boot & Shutdown: the time each stage of a startup takes.*

## Features

- Records when Windows starts, shuts down, sleeps, hibernates and is locked, and when you are away, and shows it as a timeline and a calendar
- Measures how long each stage of a startup takes and charts how the startup time changes over time. Also measures how long each shutdown takes and shows it in a list
- Finds unexpected power losses and blue screens from the Windows event logs
- Records CPU, memory, disk, network and power load. You can stop recording each item separately
- AI assistants on the same PC can read the records through a built-in local MCP server
- Checks for updates automatically. You can turn this off in the settings

## Download

Get the installer from [Releases](https://github.com/UsaRaSoft/WinLifeLog/releases/latest).

- Windows 11 (x64)
- The installer is not code-signed, so Windows may show a SmartScreen warning. Check that the SHA-256 matches the one on the release page, then choose **More info** > **Run anyway**. On PCs where Smart App Control is on, the installer may be blocked even if you follow these steps. You can turn Smart App Control off temporarily while you install WinLifeLog, but be careful not to forget to turn it back on.
- After installation, the app checks `dl.usarasoft.net` for updates about every 24 hours while it is running (you can turn this off). You download and apply an update with a button. Before applying it, the app verifies WinLifeLog's own digital signature (separate from Windows code signing) and the SHA-256.

## Getting started

1. Run the installer. The app opens when the installation finishes.
2. Press **Install / Update Service (UAC)** in the notice at the top of the window. Windows asks for administrator permission; the prompt shows the program name `winlifelogsetup.exe`. Recording starts once the recording service is installed.
3. To connect an AI assistant, open **Settings & System** > **Local MCP Server (AI Integration)**, press **Copy MCP Config JSON**, and paste it into the configuration file of your AI client on the same PC (for Claude Code, `.mcp.json`). If the file already has settings, add only the `winlifelog` entry inside `mcpServers`.

The copied JSON contains the token for the connection. Do not give it to anyone or put it in a public repository. The connection has been checked with Claude Code 2.1.354.

## Privacy

Your records are stored only on your PC and are never sent to the developer. The app connects to the internet only to check for and download updates. However, if you connect an AI assistant, it can read your records. If it runs in the cloud, the records it reads are sent outside your PC.

What is recorded, who can read it and what remains after you uninstall: [WinLifeLog privacy](https://www.usarasoft.com/winlifelog/en/privacy/)

## Background

WinLifeLog grew out of WinLog, a background app the author made for personal use around 2001. Written in Borland C++, it recorded when Windows 98 / Me started and shut down. WinLifeLog is a rebuild of that idea with more features.

## License

- WinLifeLog: [LICENSE](LICENSE). Free of charge, including commercial use. Unmodified installers may be redistributed together with the license and the third-party notices. No warranty.
- Third-party components: [THIRD_PARTY_NOTICES.txt](THIRD_PARTY_NOTICES.txt)

The source code is not public.

## Contact

- Official website: <https://www.usarasoft.com/en/>
- Contact: <contact@usarasoft.com> (English or Japanese). WinLifeLog is developed by an individual, so not every message can be answered.
- To report a security problem, see [SECURITY.md](SECURITY.md).

Copyright (c) 2026 UsaRa
