# Settings Guide

Configure the global behavior of TagForge. Access this menu by clicking the **Gear Icon** in the sidebar.

## 🌍 General

### Language
Change the application interface language.
*   **Supported**: 18 locales (English, Deutsch, Français, Español, 中文, 日本語, and more).
*   **Contribution**: Want to add your language? Check out the `TRANSLATION_GUIDE.md` in the repo!

---

## 🔐 Security & Privacy

TagForge is designed with a **Zero-Trust Architecture**.

### API Key Storage
- **Encryption**: Keys are secured using a machine-specific, hardware-salted XOR layer.
- **Cross-Platform**: This security model works natively on Windows, Linux, and macOS.
- **Device Locking**: Keys are tied to your specific hardware profile. Your data remains protected even if the raw configuration files are accessed by unauthorized software.

---

## 💾 Maintenance & Recovery

### History Management
You can **Import** or **Export** your full chat and generation history from the Settings panel. This uses the `.tfb` format for portable, compressed backups.

### Factory Reset
If you need to wipe all configurations or resolve technical issues:
1.  Navigate to the **Settings** panel.
2.  Click the **Reset Settings** button.
3.  Confirm the action.

> [!WARNING]
> This will wipe all API keys, custom configurations, and history logs. Use the **Export History** tool before resetting if you wish to keep your data.

### Manual Reset
If you cannot open the application, you can manually reset by deleting the data folder:
- **Location**: `~/.tagforge/` (User Home directory)
