# Changelog

All notable changes to this project are documented in this file.
Japanese: [CHANGELOG.ja.md](CHANGELOG.ja.md)

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.12.10] - 2026-12-31

First public release.

### Added
- Records when Windows starts, shuts down, sleeps, hibernates and is locked, and when you are away, and shows it as a timeline and a calendar
- Measures how long each stage of a startup takes and charts how the startup time changes over time. Also measures how long each shutdown takes and shows it in a list
- Finds unexpected power losses and blue screens from the Windows event logs
- Records CPU, memory, disk, network and power load. You can stop recording each item separately
- AI assistants on the same PC can read the records through a built-in local MCP server
- Checks for updates automatically. You can turn this off in the settings

### Notes
- Recording starts after you install the recording service from the button in the app. Windows asks for administrator permission
- While the app is not running, time away from the PC is not detected, and the MCP server and update checks stop. The service keeps recording startups, shutdowns, sleep, hibernation, locks and load
