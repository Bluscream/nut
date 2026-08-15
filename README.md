# Network UPS Tools (NUT) Custom Core Override for Home Assistant

[![hacs_badge](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://github.com/hacs/default)

This custom integration **overrides/shadows the built-in core Home Assistant `nut` integration** by using the exact domain `nut` with a custom `version: 1.0.0` manifest tag.

## ✨ Enhancements over Core NUT
- **Auto-Generated Button Entities for ALL Commands**: Automatically creates clickable `button.*` entities for every command reported by your UPS driver (`beeper.toggle`, `beeper.enable`, `beeper.disable`, `test.battery.start.quick`, `shutdown.return`, `load.off`, `load.on`, `shutdown.stop`, etc.).
- **Action Service `nut.run_command`**: Adds support for calling `action: nut.run_command` with `command_name: "beeper.toggle"` directly from Home Assistant automations or Developer Tools.
- **Direct Core Shadowing**: Automatically replaces the core `nut` component when installed in `custom_components/nut/`.

## 📦 HACS Installation
1. Open **HACS** in Home Assistant.
2. Click **Integrations** ➔ 3 dots top right ➔ **Custom Repositories**.
3. Add repository URL: `https://github.com/Bluscream/nut` with Category **Integration**.
4. Click **Download** and restart Home Assistant!
