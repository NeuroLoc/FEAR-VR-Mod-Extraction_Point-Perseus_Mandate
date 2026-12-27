# F.E.A.R. VR — Extraction Point, Perseus Mandate and the Original Campaign

> **NeuroLoc release:** `v1.3.1`

[Русская версия](README_RU.md)

> [!WARNING]
> **Security and antivirus warnings**
>
> Some browsers and antivirus products flag the download. [Read the audit findings and limitations](SECURITY.md) before installing.

**An unofficial VR modification for F.E.A.R., F.E.A.R. Extraction Point, and F.E.A.R. Perseus Mandate.**

**NeuroLoc** developed the VR ports of **Extraction Point** and **Perseus Mandate** and extensively updated the VR modification for the original **F.E.A.R.** The package contains only the VR modification files. Install the compatible base game or expansion separately before applying the mod.

The project includes hundreds of fixes and improvements involving reverse engineering, engine interface adaptations, debugging, testing, and the development of additional VR features.

## VR Gameplay Video

NeuroLoc recorded VR gameplay from both **Extraction Point** and **Perseus Mandate**. The commentary is in Russian. [Watch on YouTube](https://www.youtube.com/watch?v=UFFo9qezZYE)

[![Preview of the VR gameplay video for Extraction Point and Perseus Mandate](https://i.ytimg.com/vi/UFFo9qezZYE/maxresdefault.jpg)](https://www.youtube.com/watch?v=UFFo9qezZYE)

## Supported Games

- **F.E.A.R.**
- **F.E.A.R. Extraction Point**
- **F.E.A.R. Perseus Mandate**

Compatible **GOG** and **Steam** releases are supported. Some behavior depends on the specific game version; see **Important Compatibility Notes** below.

The project is distributed as **one 3-in-1 package** containing the VR modifications for all three games. The installer lets you choose which of your installed games to modify; you do not have to install the VR mod for all three.

## Main Features and Improvements

The project includes hundreds of changes, including:

- VR ports for Extraction Point and Perseus Mandate.
- Cutscenes that previously appeared on a flat screen can play in stereoscopic 3D VR. Look around freely while the scene follows its scripted camera path. Switch between flat-screen and 3D playback in the in-game VR Options.
- Engine compatibility fixes involving rendering, the camera, field of view (FOV), menus, and the HUD.
- Support for expansion-specific weapons and improvements to manual VR reloading.
- Fixes to physical object grabbing, hand interactions, and the holster system.
- Physical crouching and improved interaction with objects near floor level.
- Player collision fixes involving the environment.
- Improved VR ladder interaction in Perseus Mandate.
- A custom wrist-mounted Slow-Mo meter.
- A bilingual VR interface in English and Russian.
- Separate settings and user profiles for each game.
- Dedicated launchers with VR and standard desktop launch modes.
- Memory, save/load, level loading, and story transition fixes.
- A unified installer with backups, updates, removal, and file verification.

Some features and fixes apply only to specific games. This is a summary, not a complete list. For details, see [`CHANGELOG.md`](CHANGELOG.md).

## Requirements and Installation

**You will need:**

- An installed, compatible PC version of the game you want to play.
- A VR headset and a compatible **OpenXR runtime**.
- The unified **3-in-1** VR modification package.

**Installation:**

1. Download the **3-in-1** archive from this repository's **Releases** section.
2. Extract the archive.
3. Run the included installer.
4. Select the game or games for which you want to install the VR modification.
5. Follow the installer's instructions.
6. Launch each game using its dedicated launcher.

VR opens in a 1280×960 window by default. You can change this in the launcher settings. Tutorial cards are enabled for new profiles.
<!-- readme-review: VR-FIRST-RUN-DEFAULTS-449 -->

To use Steam Link, set SteamVR as the OpenXR runtime in SteamVR settings. Then open the desktop in Steam Link and start the game’s VR launcher. To switch back to Virtual Desktop, select VDXR in Virtual Desktop Streamer settings.

New profiles use **Auto Pickup** by default.
<!-- readme-review: VR-AUTOPICKUP-DEFAULT-456 -->

**Original game executables are not included** in this modification.

## Controls

The VR button layout lets you rebind the menu and flashlight. Hold Y opens the menu by default. You can disable this backup in the layout settings. The flashlight has a dedicated reset that restores the forehead gesture.
<!-- readme-review: VR-CONTROLS-STEAM-LAYOUT-MENU-462 -->

In VR Options → Controls → Button Layout, Quick Save defaults to holding B. Quick Load uses the quick-save slot and starts unbound. Both actions can be rebound.
<!-- readme-review: VR-QUICKSAVE-BINDING-483 -->
<!-- readme-review: VR-QUICKLOAD-BINDING-484 -->
<!-- readme-review: VR-QUICKSAVE-NOTICE-COMPLETION-488 -->

<!-- readme-review: VR-FLASHLIGHT-BINDING-HAPTICS-461 -->
<!-- readme-review: VR-MENU-BACKUP-Y-468 -->

The layout uses the available OpenXR inputs for each hand. Trigger and Grip support taps and holds. Touch inputs are off by default. Enable Use Touch Sensors (Experimental) to assign them, and set a touch delay between 0 and 5 seconds. A value of 0 disables the delay. A PICO user reported that VR input worked, with frequent accidental touches before this option was added. The new settings were tested by NeuroLoc on Meta Quest 3.
<!-- readme-review: VR-OPENXR-UNIVERSAL-INPUT-471 -->
For a bug report, enable **Diagnostic Mode** in the main **VR Options** menu and reproduce the issue. After exiting the game, copy `VR_Diagnostics.log` from the folder next to the game executable. Diagnostic Mode starts off each time the game launches. Enabling it for the first time in a launch replaces the previous log.

<!-- readme-review: VR-INPUT-CONTACT-DIAGNOSTICS-472 -->
<!-- readme-review: FEAR-VR-DIAGNOSTICS-491 -->
<!-- readme-review: VR-SENSOR-SETTINGS-DELAY-476 -->

## Updating and Uninstalling the Mod

### Updating

Close the game and its VR launcher. Download and extract the new 3-in-1 package from [Releases](https://github.com/NeuroLoc/FEAR-VR-Mod-Extraction_Point-Perseus_Mandate/releases). Run its installer and select the same game folder. You can install the new NeuroLoc version over the previous one. The installer keeps the original backups for full removal.

### Uninstalling

Close the game and its VR launcher. Run `УДАЛИТЬ VR-МОД.exe` in the game folder. The uninstaller restores the backed-up original game files and keeps game saves and third-party plugins. Keep the installation records and backup folder until removal is complete.

## Important Compatibility Notes

> [!IMPORTANT]
> NeuroLoc fully tested all three games on GOG and Steam using **Meta Quest 3**, the only headset available to him. NeuroLoc has not tested any other headsets. Other headsets may work through OpenXR.

- The installer supports compatible Steam and GOG versions, but behavior may vary depending on the exact build and the condition of the installed game files.
- For **Extraction Point** and **Perseus Mandate**, the launchers can automatically prepare the executables for a larger address space (**Large Address Aware, LAA**) when starting in VR, with backups created before modifying files.
- **Original F.E.A.R. on Steam:** setting the LAA flag on the tested Steam executable causes a launch error. The Steam executable for the original game is therefore **not modified automatically**. VR support is still available, but the game's usable address space may be limited. The installer displays a notice explaining this difference.
- The tested **GOG version of the original F.E.A.R.** already has the LAA flag set in its stock executable.

If the game fails to launch, include the exact game version and store (Steam or GOG) when reporting the problem.

## Languages

The VR interface is available in:

- **English**
- **Russian**

The language is selected during initial VR setup and can also be changed later in the VR interface settings.

**Note:** This refers to the VR interface, its menus, and prompts. Dialogue and other original game content depend on your installed game version and any separately installed localizations.

## Development Status

**NeuroLoc played all three campaigns from start to finish in VR**: F.E.A.R., Extraction Point, and Perseus Mandate. Some campaigns were completed more than once. Cutscene and gameplay issues encountered during those playthroughs were fixed and the affected sequences were retested in VR.

The project may receive bug fixes, compatibility improvements, and new features. Updates will be released when needed and when the author has time; there is no fixed release schedule.

## Project Background and Attribution

This project was originally based on **F.E.A.R. VR 1.3.1 by TheFreeMike**. That version was reverse engineered to develop ports for the expansions, followed by extensive independent development, compatibility fixes, additional VR interactions, and new systems.

**TheFreeMike has explicitly granted permission to publish this independent version, including the VR modification for the original F.E.A.R. and both expansions.**

**Important disclaimer:**

This is an independent, **unofficial** project by **NeuroLoc**. **TheFreeMike is not involved in developing or maintaining this version, does not endorse it, and does not provide technical support for it.** This project is separate from his own F.E.A.R. VR releases and should not be confused with them.

**Do not contact TheFreeMike about bugs, compatibility issues, or technical support for this project.** Direct all questions about this version to **NeuroLoc**.

This modification is also not an official product of, or endorsed by, the developers or publishers of the original F.E.A.R. games.

## Acknowledgments

Special thanks to [Pavel419](https://www.youtube.com/@Pavel419) for helping test the mod on PICO 4! His testing helped fix several critical controller issues that occurred only on that headset and did not occur on my Meta Quest 3. It also led to substantial improvements to the controls.

## Bug Reports and Technical Support

If you encounter a problem, please open an **Issue** in this GitHub repository. If possible, include:

- The affected game.
- Game version and store (Steam or GOG).
- VR headset model and OpenXR runtime.
- A description of the issue and any steps you remember before it happened.
- If possible, record the issue and share a link to the clip on YouTube or another video host.
- Relevant logs, if available.

Issues are public. If you prefer to share crash dumps or logs privately, email them to **neuroloc89@gmail.com**.

Please check existing Issues before submitting a new report.

## Author and Links

The **Information** window in each launcher lists the support contact and NeuroLoc's links.

<!-- readme-review: LAUNCHER-INFORMATION-445 -->
<!-- readme-review: UNINSTALL-CLEANUP-446 -->

**NeuroLoc**

- **GitHub:** https://github.com/NeuroLoc
- **YouTube:** https://www.youtube.com/@NeiroZvukInGame
- **Telegram:** https://t.me/NeiroZvukInGame
- **Boosty:** https://boosty.to/neuroloc

## Distribution and Optional Support

This modification is distributed **free of charge**. Supporting the author through Boosty is entirely optional and is not required to download or use the mod.

Thank you for your interest in the project and for supporting community VR modding!
