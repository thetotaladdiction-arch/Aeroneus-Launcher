# Aeroneus Launcher

Install and update your game mods from one Windows app. Pick your game, check the folder and confirm the changes. Aeroneus downloads the files you need.

## [Download Aeroneus for Windows](https://github.com/thetotaladdiction-arch/Aeroneus-Launcher/releases/download/v0.1.3/Aeroneus.zip)

**Public preview 0.1.3** · One ZIP · Already using 0.1.3? Keep your current installation.

[First setup](#first-setup) · [Supported games](#supported-games) · [Updates](#updates) · [Help](#help) · [Release notes](https://github.com/thetotaladdiction-arch/Aeroneus-Launcher/releases/tag/v0.1.3)

![Aeroneus Library showing the Stellar Blade setup button](.github/launcher/library.png)

## First setup

1. **Extract the whole ZIP** to a local NTFS drive, outside your game folder. Keep the folder named `Aeroneus`.
2. **Open `Aeroneus.exe`** from the extracted folder. Review the terms and choose **Agree and continue** if you accept.
3. **Select your game** in the Library. For Stellar Blade, select **Set up Mod Suite** and then **Choose game folder**.
4. **Find your game folder in Steam.** Right-click the game and select **Manage → Browse local files**. In Aeroneus, choose the same folder Steam opened.
5. **Close the game and any open mod panel.** Select **Install Mod Suite** or the update offered for your installation. Check the destination, then confirm.

Choose **Open panel** to access your mod controls. They open in a separate window in this preview. Start the game through Steam.

<details>
<summary>Show the game folder screen</summary>

![The Stellar Blade setup page with the Choose game folder button](.github/launcher/setup.png)

</details>

## Supported games

| Game | Steam build | Available in Aeroneus |
| --- | --- | --- |
| Stellar Blade 1.5.0 | 26123051 | [Stellar Blade Mod Suite 2.6.12](https://www.nexusmods.com/stellarblade/mods/3479) |

Each game needs a compatible mod package. After a game patch, wait for a matching release if Aeroneus reports an unsupported build.

## Updates

Aeroneus checks for new releases. You choose when to install them. There’s no need to download individual mod ZIPs.

| What you want to update | Where to go |
| --- | --- |
| The launcher | **Updates** → **Download launcher update** → **Restart and update** |
| Stellar Blade Mod Suite | **Stellar Blade** → **Check Mod Suite** → choose the offered version and confirm |

## Help

<details>
<summary><strong>The launcher won’t open after extraction</strong></summary>

Check that the folder containing `Aeroneus.exe` is named exactly `Aeroneus`. If Windows added a version number or “(1)” to the folder name, change it back. Keep `_internal` and the rest of the extracted files next to the executable. Run the extracted app outside the ZIP.

</details>

<details>
<summary><strong>I moved my game</strong></summary>

Open the game page in Aeroneus and select **Change game folder**. Use the folder Steam opens through **Manage → Browse local files**.

</details>

<details>
<summary><strong>I already installed Mod Suite manually</strong></summary>

Choose the existing game folder and let Aeroneus check it. If it reports a conflict, leave your files in place and review the warning. For help with mod features or existing installations, see [Mod Suite on Nexus Mods](https://www.nexusmods.com/stellarblade/mods/3479?tab=posts).

</details>

<details>
<summary><strong>An update was interrupted</strong></summary>

Close the game and keep your backups.

- **Aeroneus still opens.** Reopen it from the same folder. Follow the recovery notice under **Updates** for the launcher or **Stellar Blade** for Mod Suite.
- **`Aeroneus.exe` is missing or won’t open.** Leave the `Aeroneus` folder and the `.Aeroneus-update` folder beside it in place. Don’t extract a new ZIP over either folder. [Get help with recovery](https://github.com/thetotaladdiction-arch/Aeroneus-Launcher/issues/new?template=launcher.md). Include the last step you completed and any error message. Keep saves and personal file paths private.

</details>

[Report a launcher problem](https://github.com/thetotaladdiction-arch/Aeroneus-Launcher/issues/new?template=launcher.md) · [All releases](https://github.com/thetotaladdiction-arch/Aeroneus-Launcher/releases)

The Windows download includes `Aeroneus-source-kit.zip` and the applicable license notices. GitHub’s **Source code** links on the release page contain this public guide and screenshots.
