<p align="center"><img src="docs/reefbound-banner-0.5.png" alt="Reefbound, five habitats in one underwater arcade campaign" width="100%"></p>

# Reefbound

Eat smaller fish, grow through the food chain, and dodge the hunters. **Reefbound 0.6.0** is an offline underwater arcade game in active development for **Windows 11 x64**. Only the title-screen updater connects to the internet.

[Download the Windows installer](https://github.com/solah438-hub/Reefbound/releases/latest/download/Reefbound-Setup-x64.exe) · [Release notes](https://github.com/solah438-hub/Reefbound/releases) · [Report an issue](https://github.com/solah438-hub/Reefbound/issues)

> [!NOTE]
> **Early-build screenshots.** The art, interface, and game balance are still in development. The gallery includes images from versions 0.5.0 and 0.6.0.

| Campaign chart and star ratings | Ironjaw’s broadside warning |
| --- | --- |
| ![Sunlit Reef chart with stage stars](docs/campaign-0.6.png) | ![An Ironjaw broadside marked across the arena](docs/broadside-0.6.png) |
| **Time Attack** | **Challenge board** |
| ![Time Attack habitat picker and local high score](docs/time-attack-0.6.png) | ![Broadside Duel challenge rules and personal time](docs/challenges-0.6.png) |

<details>
<summary>Stage results, power-ups, and more screenshots</summary>

![Stage results with three stars and a hidden objective](docs/stars-0.6.png)
![Collectible power-ups and a timed effect in Moonstone Grotto](docs/powerups-0.6.png)
![Display and audio settings](docs/settings-0.5.png)

![Reefbound title with animated ocean-glass menus](docs/title-0.5.png)
![Classic Arcade, Survival, and Tide Trials](docs/replay-0.5.png)
![Keyboard and controller remapping](docs/controls-0.5.png)

</details>

## Campaign

Explore **Sunlit Reef**, **Kelp Forest**, **Lantern Trench**, **Galleon Graveyard**, and **Moonstone Grotto**. Follow numbered pearls across a painted overhead chart for each habitat. Larger medallions mark boss fights. Each habitat has 15 stages with feeding, pearl routes, bite chains, timed growth, and boss stages at 5, 10, and 15. Dodge pressure blasts, feints, vent fields, broadsides, and paired charges. Use a critical bite when armor is exposed. Clearing each boss opens a timed **Pearl Rush** bonus stage.

Each stage offers up to three stars. Earn one for clearing it, one for meeting the target time, and one for keeping every heart. The chart keeps your best rating and reveals hidden objectives as you discover them. Pick up Bubble Shield, Mega Bite, Pearl Magnet, Turbo Swim, Time Slow, or Electric Shock during a dive.

Choose **Relaxed**, **Classic**, or **Expert** for different heart counts, growth targets, predator speed, and warning windows. Campaign milestones unlock new player fish and cosmetic finishes. The Reef Darter, Kelp Skipper, and Lantern Glider have their own signatures and painted Dash, Suction, and Ink evolutions.

## Replay modes

- **Classic Arcade** carries your score and remaining hearts across five feeding dives.
- **Survival** tests how long you can keep feeding as predator waves intensify.
- **Time Attack** gives you 90 seconds to rack up points. Each habitat has a repeatable layout and a local high score.
- **Challenge board** has five timed contracts, including a clean pearl route, a dive with abilities disabled, and a full-size duel against Ironjaw. It records your fastest clears locally.
- **Tide Trials** use six-digit codes for repeatable 105-second dives. Share the habitat and code to play the same setup offline.
- **Field Journal** records the fish you catch. Personal records and settings are saved locally.

## Graphics, audio, and controls

The habitats combine painted backdrops, independent foreground and midground layers, drifting fish, bubbles, and animated water. Curved wisps and drifting particles show where the currents are moving. **Underwater lighting** and **Water reflections** each have **Off**, **Low**, and **High** settings. The **Low** graphics preset switches both effects off. Enable **Reduced Motion** to limit decorative movement and hit flashing.

Choose **Fit monitor** to size the window to your display’s work area, or use borderless or exclusive fullscreen.

Choose **30**, **60**, **120**, **240 FPS**, or **Unlimited**. For a 240 Hz display, select its refresh rate in Windows and choose **240 FPS** in Reefbound. VSync may limit the game to the display’s active refresh rate. Actual frame rate depends on your hardware, graphics settings, and resolution.

Each habitat and boss has its own music. Predator approaches, exposed bosses, pearls, changing tides, and local ambience all have sound cues. Music, ambience, effects, and the output device are adjustable separately.

| Action | Default keyboard and mouse | Default controller |
| --- | --- | --- |
| Swim | Pointer, WASD, or arrow keys | Left stick or D-pad |
| Evolution ability | Space | A |
| Fish signature | Shift | Y |
| Critical bite | C | X |
| Pause or resume | Esc or P | Start |

Use **Settings → Remap controls** for keyboard keys and controller buttons. Mouse steering can follow the pointer, require left-click, or turn off.

## Install and update

1. Run **Reefbound-Setup-x64.exe** from GitHub Releases. The installer is unsigned.
2. Open **Reefbound** from the Windows Start menu.
3. For future builds, use **Check for updates → Install update** on the title screen. Reefbound verifies the installer’s SHA-256 digest before running it and then reopens the game.

## Coming next

- Expand campaign objectives, boss arenas, cosmetics, and offline progression.
- Validate frame pacing, display modes, and controllers on more Windows 11 systems.

<p align="center"><sub>Original fish, ocean artwork, and soundtrack · Built with Godot 4</sub></p>
