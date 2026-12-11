<h1 align="center">
  <img src="assets/readme-banner.svg" alt="RosyNight Browser" width="1200">
</h1>

<p align="center"><strong>Your quiet corner of the web.</strong></p>
<p align="center">A Windows browser with a customizable workspace, Speed Dial, built-in VPN, and sound effects.</p>

<p align="center">
  <a href="#downloads"><img src="assets/download-windows-en.svg" alt="Download RosyNight for Windows" width="258"></a>
</p>

<p align="center"><strong>1.2.0</strong> · Windows x64 · <strong>English</strong> · <a href="README.ru.md">Русский</a></p>

[Downloads](#downloads) · [Screenshots](#screenshots) · [Features](#features) · [FAQ](#faq) · [Known limitations](#known-limitations) · [Project links](#project-links)

## Screenshots

[![RosyNight New Tab with the Rose accent, search, clock, and Speed Dial](assets/screenshots/new-tab.png)](assets/screenshots/new-tab.png)

| Settings | VPN · Subscriptions | Rosy Vault |
| --- | --- | --- |
| [![Appearance settings with six accent presets and a Full Theme mode](assets/screenshots/settings.png)](assets/screenshots/settings.png) | [![VPN subscription controls and the compatibility notice in an empty workspace](assets/screenshots/vpn-subscriptions.png)](assets/screenshots/vpn-subscriptions.png) | [![Rosy Vault showing its case selection, collectibles, and fictional credit balance](assets/screenshots/rosy-vault.png)](assets/screenshots/rosy-vault.png) |

*RosyNight Browser 1.2.0 running on Windows with a fresh profile and the Rose accent. Select a screenshot to view it at full size.*

## Features

| Feature | What you can do |
| --- | --- |
| **Browsing workspace** | Open independent tabs, use bookmarks and history, manage downloads, and reopen your previous session. Keep frequently visited pages on the New Tab Speed Dial or in Quick Access. |
| **Built-in VPN** | Import your own compatible subscriptions or proxy profiles, organize servers, and connect from the VPN tab. Proxy routing applies to browsing inside RosyNight. |
| **Extensions** | Discover packages from public GitHub repositories, import compatible ZIPs or unpacked folders, and review requested permissions before installation. Manage installed extensions from one page. |
| **Appearance** | Choose a dark interface with one of six accents or switch to one of four full themes. Adjust interface scale, change the language, or toggle seasonal decorations. |
| **Sound Mods** | Customize supported browser sounds with imported sound packs, including compatible Opera GX sound mods. |
| **Rosy Vault** | Open cases with fictional credits, collect illustrated items, and play the Rosy Memory matching game offline. |

### VPN and subscriptions

Open **VPN → Subscriptions** to add a subscription URL or import a supported configuration. Use **Servers** to choose an endpoint and **Dashboard** to connect. RosyNight selects the compatible bundled engine, sing-box or Xray, for the selected profile. Credentials are stored locally using the app’s encrypted VPN storage.

Subscription availability depends on the provider and profile format. Some providers restrict client compatibility or handle device lists differently. Review the notice beside the subscription import controls and follow your provider’s terms.

### Extensions

Use the **Extensions** manager to add an unpacked extension or review a compatible ZIP package. The Extension Store can discover releases from public GitHub repositories. RosyNight validates the selected package and asks for confirmation before installing it.

Compatibility depends on the manifest, permissions, and Chromium APIs that the extension uses. Some packages or permissions are unsupported. Chrome Web Store listings are available for browsing. Installation uses the package import options above.

### Themes and customization

- **Accent Color** keeps the dark palette and lets you choose Rose, Mauve, Lavender, Blue, Sage, or Amber.
- **Full Theme** offers Dirty White, Neon Mint, Dry Lime, and Ice.
- **Holiday Decorations** adds optional New Year and Halloween artwork to browser-owned surfaces during the corresponding seasonal periods.

Change the interface language in **Settings → Language**. The browser and installer support English and Russian.

### Rosy Vault

Open Rosy Vault from the **R.** icon on New Tab. Use in-game credits to open cases, browse or sell items in the local inventory, and play **Rosy Memory**. Credits and collectibles have no real-world value.

## Downloads

> **GitHub release link pending.** The project configuration does not specify a GitHub repository. The download button points here until the official Releases URL is confirmed.

| Windows x64 build | File to look for once the release is published |
| --- | --- |
| **Setup** | `RosyNight Browser 1.2.0 Setup.exe` |
| **Portable** | `RosyNight Browser 1.2.0 Portable.exe` |

### Install on Windows

1. Open the project’s GitHub Releases page once the official link is available. Download the 1.2.0 **Setup** executable.
2. Close any running RosyNight window, then start Setup. Choose English or Russian and follow the installer prompts.
3. Launch **RosyNight Browser** from the Start menu or from the desktop shortcut if you selected it.

To run without Setup, launch the **Portable** executable. It uses RosyNight’s normal Windows profile location by default.

### System requirements

| | Requirement |
| --- | --- |
| **Operating system** | Windows 10 or Windows 11 |
| **Architecture** | x64 |
| **Window size** | 860 × 560 minimum browser window |
| **Connectivity** | Internet access for websites, subscription refreshes, and online extension discovery. Rosy Vault works offline. |

RosyNight brings its own Electron and Chromium runtime. [Electron’s Windows platform support](https://www.electronjs.org/blog/windows-7-to-8-1-deprecation-notice)

### Version information

**RosyNight Browser 1.2.0** · Electron **33.4.11** · Chromium **130.0.6723.191**. See **Settings → About** for the versions reported by the running browser.

## FAQ

**Does the VPN route other Windows applications?**  
It routes browser traffic inside RosyNight. Other Windows applications keep their own network routes.

**Can I install every Chrome extension?**  
Compatibility varies. Use the Extensions manager to review the available package and its permissions.

**Does uninstalling delete my browser profile?**  
The Windows installer’s uninstaller retains the browser profile. Downloads remain in their selected folders.

**Can I disable the seasonal artwork?**  
Yes. Turn off **Holiday Decorations** in **Settings → Appearance**.

## Known limitations

- RosyNight 1.2.0 release builds target Windows x64.
- Provider restrictions, subscription formats, and extension APIs can affect compatibility.
- The supplied Setup and Portable executables are unsigned under the current build configuration. Windows may show a publisher warning.
- The portable launcher runs without installation. It shares the default Windows profile location with Setup installations unless a separate profile is specified.

## Project links

| Destination | Placeholder pending repository confirmation |
| --- | --- |
| Latest release | `{{REPOSITORY_URL}}/releases/latest` |
| Issues | `{{REPOSITORY_URL}}/issues` |
| Discussions | `{{REPOSITORY_URL}}/discussions` if enabled |
| Branding | [RosyNight logo](assets/rosynight-logo.svg) |
