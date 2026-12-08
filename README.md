<p align="center"><img src="docs/reefbound-banner-0.5.png" alt="Reefbound, five habitats in one underwater arcade campaign" width="100%"></p>

# Reefbound

Eat smaller fish, grow through the food chain, and dodge the hunters. **Reefbound 0.7.0** is an offline underwater arcade game in active development for **Windows 11 x64**. Only the title-screen updater connects to the internet.

[Download the Windows installer](https://github.com/solah438-hub/Reefbound/releases/latest/download/Reefbound-Setup-x64.exe) · [Release notes](https://github.com/solah438-hub/Reefbound/releases) · [Report an issue](https://github.com/solah438-hub/Reefbound/issues)

> [!NOTE]
> **Early-build screenshots.** The art, interface, and game balance are still in development. The gallery includes images from versions 0.5.0 through 0.7.0.

| Arctic Waters | Volcanic Depths |
| --- | --- |
| ![Arctic Waters and an approaching rare Polar Glassfin](docs/arctic-0.7.png) | ![Cinderback marks a volcanic attack](docs/volcanic-0.7.png) |
| **Arctic campaign chart** | **Ocean modes** |
| ![Painted overhead field with Arctic pearl route](docs/arctic-chart-0.7.png) | ![Offline Ocean modes](docs/ocean-modes-0.7.png) |

<details>
<summary>Stage results, power-ups, and more screenshots</summary>

![Stage results with three stars and a hidden objective](docs/stars-0.6.png)
![Collectible power-ups and a timed effect in Moonstone Grotto](docs/powerups-0.6.png)
![Reefbound 0.7.0 display, audio, and controls](docs/settings-0.7.png)
![Reefbound 0.7.0 dive log](docs/progress-0.7.png)
![Local profile management](docs/profiles-0.7.png)

![Reefbound title with animated ocean-glass menus](docs/title-0.5.png)
![Classic Arcade, Survival, and Tide Trials](docs/replay-0.5.png)
![Keyboard and controller remapping](docs/controls-0.5.png)

</details>

## Campaign

Explore **Sunlit Reef**, **Kelp Forest**, **Lantern Trench**, **Galleon Graveyard**, **Moonstone Grotto**, **Arctic Waters**, and **Volcanic Depths**. The last two bring the campaign to **105 stages**, with freezing pockets, thermal plumes, migrating schools, and territorial predators. Get close to the rare Polar Glassfin or Ember Dragonfish to log a sighting. Follow numbered pearls across a painted overhead chart for each habitat. Larger medallions mark boss fights. Each habitat has 15 stages with feeding, pearl routes, bite chains, timed growth, and boss stages at 5, 10, and 15. Dodge pressure blasts, feints, vent fields, broadsides, and paired charges. Use a critical bite when armor is exposed. Clearing each boss opens a timed **Pearl Rush** bonus stage.

Each stage offers up to three stars. Earn one for clearing it, one for meeting the target time, and one for keeping every heart. The chart keeps your best rating and reveals hidden objectives as you discover them. Pick up Bubble Shield, Mega Bite, Pearl Magnet, Turbo Swim, Time Slow, or Electric Shock during a dive.

Choose **Relaxed**, **Classic**, or **Expert** for different heart counts, growth targets, predator speed, and warning windows. Campaign milestones unlock new player fish and cosmetic finishes. Five swimmers have distinct signatures and painted Dash, Suction, and Ink evolutions. Icefin and Cinder Runner unlock in the new chapters.

## Replay modes

- **Classic Arcade** carries your score and remaining hearts across seven feeding dives.
- **Survival** tests how long you can keep feeding as predator waves intensify.
- **Time Attack** gives you 90 seconds to rack up points. Each habitat has a repeatable layout and a local high score.
- **Challenge board** has five timed contracts, including a clean pearl route, a dive with abilities disabled, and a full-size duel against Ironjaw. It records your fastest clears locally.
- **Tide Trials** use six-digit codes for repeatable 105-second dives. Share the habitat and code to play the same setup offline.
- **Boss Rush** links seven boss fights with a shared life pool. **Predator Mode** starts at full size and challenges you to feed before hunger catches up.
- **Relaxed Aquarium** is a peaceful wildlife-viewing mode. **Endless Ocean** moves your fish into a new habitat every 45 seconds. **Daily Challenge** rotates locally using the device's calendar.
- The **Field Journal** tracks fish catches and rare discoveries. The **Dive Log** shows achievements, statistics, stars, secrets, and bonus-stage completion. **Local profiles** keep separate progress and can restore the previous verified snapshot.

## Graphics, audio, and controls

The habitats combine painted backdrops, independent foreground and midground layers, drifting fish, bubbles, and animated water. Curved wisps and drifting particles show where the currents are moving. **Underwater lighting** and **Water reflections** each have **Off**, **Low**, and **High** settings. The **Low** graphics preset switches both effects off. Enable **Reduced Motion** to limit decorative movement and hit flashing.

Choose **Fit monitor** to size the window to your display’s work area, or use borderless or exclusive fullscreen.

Choose **30**, **60**, **120**, **240 FPS**, or **Unlimited**. For a 240 Hz display, select its refresh rate in Windows and choose **240 FPS** in Reefbound. VSync may limit the game to the display’s active refresh rate. Actual frame rate depends on your hardware, graphics settings, and resolution.

Each habitat and boss has its own music. Predator approaches, exposed bosses, pearls, changing tides, and local ambience all have sound cues. Music, ambience, effects, and the output device are adjustable separately.

| Action | Default keyboard and mouse | Default controller |
| --- | --- | --- |
| Swim | Mouse movement, WASD, or arrow keys | Left stick or D-pad |
| Evolution ability | Space | A |
| Fish signature | Shift | Y |
| Critical bite | C | X |
| Pause or resume | Esc or P | Start |

Use **Settings → Remap controls** for keyboard keys and controller buttons. Moving the mouse faster swims faster up to your fish's speed limit. The cursor hides during mouse steering and returns when you pause, enter a menu, or leave the game window. Use the mouse sensitivity setting or hold left-click if you prefer. **Settings → Accessibility** includes HUD text size, colour and contrast, and English or Spanish interface text.

## Install and update

1. Run **Reefbound-Setup-x64.exe** from GitHub Releases. The installer is unsigned.
2. Open **Reefbound** from the Windows Start menu.
3. For future builds, use **Check for updates → Install update** on the title screen. Reefbound verifies the installer’s SHA-256 digest before running it and then reopens the game.

## Coming next

- Expand campaign objectives, boss arenas, and late-habitat rewards.
- Broaden translation coverage and tune accessibility from player feedback.
- Validate frame pacing, display modes, and controllers on more Windows 11 systems.

<p align="center"><sub>Original fish, ocean artwork, and soundtrack · Built with Godot 4</sub></p>
