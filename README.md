<p align="center">
  <img src="docs/reefbound-banner.svg" alt="Reefbound — a mint-green fish weaving through a sunlit reef" width="100%">
</p>

<h1 align="center">Reefbound</h1>
<p align="center"><strong>Eat smaller fish. Grow. Outswim the hunters.</strong></p>

<p align="center">
  <img src="https://img.shields.io/badge/Windows_11-x64-246685?style=flat-square&logo=windows" alt="Windows 11 x64">
  <img src="https://img.shields.io/badge/Godot-4.7.2-478cbf?style=flat-square&logo=godotengine&logoColor=white" alt="Godot 4.7.2">
  <img src="https://img.shields.io/badge/Gameplay-Offline-28776d?style=flat-square" alt="Offline gameplay">
</p>

<p align="center">
  <a href="https://github.com/solah438-hub/Reefbound/releases/latest/download/Reefbound-Setup-x64.exe"><strong>Download for Windows 11</strong></a>
  &nbsp; · &nbsp;
  <a href="https://github.com/solah438-hub/Reefbound/releases">Release notes</a>
</p>

## Your first dive

> [!NOTE]
> **Early-build screenshots**
>
> Screenshots on this page show Reefbound’s first playable builds. The visuals and interface may change before the final release.

![Reefbound gameplay showing an eastbound current, two kelp shelters, and edible fish marked with pale arcs](docs/gameplay.png)

Start as a small fish in a sunlit reef. Swim toward fish marked with a pale arc to eat them. At five catches, choose **Dash** to burst past danger or **Suction** to pull edible fish toward you. Grow through three size tiers and reach **23 catches** before you lose all three hearts.

| In the reef | How to use it |
| --- | --- |
| **Shifting current** | Arrows in the center channel show which way the water is moving. Ride it for speed, or stay outside the channel to hold your course. |
| **Kelp cover** | Swim into the marked kelp patches to break a hunter's pursuit. |
| **Predator windup** | A coral-colored circle and dashed line signal the next lunge. Move across that line before the hunter commits. |
| **Personal best** | Finished runs save your high score locally, ready for the next dive. |

## Controls

| Action | Keyboard and mouse | Controller |
| --- | --- | --- |
| Swim | **WASD**, **arrow keys**, or **hold left click** | Left stick |
| Use evolution ability | **Space** | A |
| Pause or resume | **Esc** or **P** | Start |

## Install and update

1. Download **Reefbound-Setup-x64.exe** from Releases and run the unsigned Windows installer.
2. Open **Reefbound** from the Start menu.
3. For future builds, select **Check for updates** on the title screen, then **Install update** when a newer version is available.

The updater contacts this repository's public GitHub Releases only when you request a check or download. It verifies the installer against GitHub's SHA-256 digest, applies the update, and reopens Reefbound. Gameplay and local saves work without a connection.

## About the prototype

Reefbound is built in **Godot 4.7.2** with GDScript and the Compatibility renderer. The fish and reef scenery are drawn and animated in-engine. This first build contains one replayable reef arena with two evolution choices, alternating currents, and predators with predictable attack cues.

<p align="center"><sub>Reefbound · First playable reef</sub></p>
