<p align="center">
  <img src="./assets/banner.webp" alt="Optimizer for Windows" width="100%">
</p>

<p align="center">
  <a href="https://github.com/hellzerg/optimizer/releases/latest">
    <img src="./assets/download-button.png" alt="Download the latest Optimizer release">
  </a>
</p>

# Optimizer for Windows

**Optimizer** is a Windows privacy and security configuration utility for managing system settings, performance tweaks, network options, and application preferences. It provides a graphical interface for reviewing and applying changes, including after a fresh Windows installation.

Windows settings can affect other applications and hardware. Review each option before applying it, and create a Windows restore point or a suitable backup of important data first.

## What features does Optimizer include?

- **Privacy:** Configure Windows and Office telemetry settings and review privacy-related options.
- **System settings:** Manage selected Windows services, startup items, power plans, and system tweaks.
- **Network tools:** Check latency, change DNS settings, flush the DNS cache, and edit the hosts file.
- **Maintenance:** Clean selected files, inspect hardware, and manage installed UWP applications.
- **Profiles and automation:** Import or export saved configurations and run selected operations with a JSON template.
- **Languages:** Choose an interface language in the language selector.

## How to download and install Optimizer

1. Open the [latest release](https://github.com/hellzerg/optimizer/releases/latest).
2. Download `Optimizer.exe` from the release assets.
3. Ensure **.NET Framework 4.8** is installed.
4. Launch the executable and review the available settings before applying changes.
5. Restart Windows if the application indicates that a restart is required.

The project lists Windows 7, 8, 8.1, 10, and 11 as compatible. Windows Server 2008, 2012, 2016, 2019, and 2022 can be used with `/unsafe`, though some options may not work correctly.

## Where can you see screenshots?

Browse the [screenshots gallery](./docs/IMAGES.md) to see the interface and available tools.

## How can you automate configuration?

The [automation guide](./docs/AUTOMATION.md) explains how to customize a template for your Windows version. Review the template before running it because it can change system settings.

```powershell
Optimizer.exe /config=template.json
```

See the [command-line options](./docs/CONFS.md) for additional switches and troubleshooting examples.

## Frequently asked questions

### Does Optimizer need to run in the background?

No. You can close it after applying your selections. Some changes take effect after a restart or sign-out.

### How do I change the interface language?

Open **Options → Language**, select a language, and choose **Apply**.

### Can I import someone else's profile?

Only use profiles from sources you trust. Review the import preview carefully, as profiles can change services, registry settings, and system components. A saved Optimizer configuration backup is separate from Windows System Restore.

### What should I do if a Windows feature stops working?

Review the relevant setting, turn it off or reset it where appropriate, and restart Windows if required. The [full FAQ](./docs/FAQ.md) covers examples involving Windows Hello, games, printers, and OneDrive.

### How can I report a security issue?

Consult the [security policy](./docs/SECURITY.md) for supported versions and reporting guidance.

## Where can you find updates?

Visit [Releases](https://github.com/hellzerg/optimizer/releases) for published downloads and read the [changelog](./docs/CHANGELOG.md) for version history.

## Community and contributions

Join the [Discord community](https://discord.gg/RmHYWMxWfJ) or contribute a translation using the project's language resource files. The [English translation file](https://github.com/hellzerg/optimizer/blob/master/Optimizer/Resources/i18n/EN.json) can serve as a starting point.

## License

See [LICENSE](./LICENSE) for the GNU General Public License, version 3.
