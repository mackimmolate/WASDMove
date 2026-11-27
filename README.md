# WASD Move for Starsector

Steer your campaign fleet with WASD or the arrow keys using Starsector’s normal movement physics. You can move diagonally, click abilities while steering, and click a destination to switch back to mouse navigation.

## Download and install

WASD Move 0.1.3 was tested with **Starsector 0.98.5a-RC8 on Linux**. It requires no other mods.

1. Download `WASDMove-0.1.3.zip` from the [GitHub release](https://github.com/mackimmolate/WASDMove/releases/tag/v0.1.3).
2. Extract the `WASDMove` folder into Starsector’s `mods` folder. The expected path is `mods/WASDMove/mod_info.json`.
3. Enable **WASD Move** under **Mods** in the Starsector launcher.

## Controls

- Hold **WASD** or the **arrow keys** to steer. Two perpendicular directions give you diagonal movement at the same speed.
- Hold the game’s slowdown key while steering to fly slowly. Release the last direction while holding slowdown to stop.
- Click an ability to use it while steering. Click a navigation destination to hand steering back to the mouse.
- **Ctrl+D** and the **Outposts** button open the Outposts tab when **D** is used for movement in the campaign view.

Starsector binds **S** to **Bring fleet to a stop or move very slowly** by default. For plain WASD, move that action to another key, such as **Left Alt**, under **Controls → Campaign**. You can use **Down Arrow** to move down with the default bindings.

You can change the movement keys in `data/config/wasdmove.json` inside the mod folder. Use LWJGL key names such as `W`, `UP`, or `NUMPAD8`, then reload your campaign. Menus and combat use their usual controls.

## Feedback and security

[Report a bug or suggest an improvement](https://github.com/mackimmolate/WASDMove/issues/new/choose). For bugs, include your Starsector and WASD Move versions, any relevant key rebindings, and the steps to reproduce the problem.

[Report a security vulnerability privately](https://github.com/mackimmolate/WASDMove/security/advisories/new). See the [security policy](SECURITY.md) for what to include.
