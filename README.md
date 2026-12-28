# Lumen Ward

**A stealth survival game about a small repair robot, a big security robot, and one very long night.**

This is our Final Year Project (FYP). This repository holds the 3D side of it: characters, props, rigs and animations, mostly as Blender files.

![Warden grabbing Lumen, recorded in Blender](docs/images/warden-catches-lumen.gif)

## The story

Lightning hits a futuristic workshop, damages its energy core and locks every door. The power surge wakes the robots up, but only two of them still work properly.

**Lumen** is the one you play. It was built to repair things, not to fight.

**Warden** is the security robot. It treats anything that moves as a threat, and you move.

You have until sunrise to repair the workshop and stabilise the core.

## What the game is designed around

- **Hiding, not fighting.** Lumen has no weapons.
- **An enemy with three moods.** Warden patrols, chases, and searches the last place it saw you.
- **Repairs as puzzles.** Wires, fuses, gears and power cells, each opening more of the workshop.
- **A clock.** When the sun comes up, the night is over.
- **Broken robots you can rescue.** It costs time, but they can help you later.

This is the design we are building towards. The game is still in development, and there is no playable build in this repository.

## A look at the assets

| Keypad, locked in | Keypad, alert |
| --- | --- |
| ![Keypad in blue light](docs/images/keypad-blue.jpg) | ![Keypad in red light](docs/images/keypad-red.jpg) |

| Access cards | First blockout of Lumen |
| --- | --- |
| ![Two scan cards on a table](docs/images/access-cards.jpg) | ![Early block model of Lumen](docs/images/lumen-blockout.jpg) |

## Where things are

The work is split across four branches.

| Branch | What is in it |
| --- | --- |
| [`main`](https://github.com/mr-ahmiee/FYP/tree/main) | Rigged Warden, the Warden and Lumen animation, keypad, early blockouts |
| [`mr-ahmiee-Models`](https://github.com/mr-ahmiee/FYP/tree/mr-ahmiee-Models) | Fuse box, wires, key, access cards, circuit breaker, security console, energy core |
| [`Animated`](https://github.com/mr-ahmiee/FYP/tree/Animated) | Rigged NPC robot with its stand-up animation |
| [`Environment-Assets`](https://github.com/mr-ahmiee/FYP/tree/Environment-Assets) | Generators, batteries, storage door, turret and other props, zipped |

## Opening the files

1. Install [Blender](https://www.blender.org/download/) 5.1 or newer. Most files were saved in 5.1.
2. Download the branch you want with **Code → Download ZIP**.
3. Open any `.blend` file. For the animation, open `waeden animation.blend` and press Space.

The `.fbx` and `.glb` files can also be imported into Unity or another 3D program. A few files have missing textures, because those images were never packed into them.

## Tools

Blender for modelling, rigging and animation. Photoshop for 2D and textures. Unity and C# for the game itself. Some models and materials come from BlenderKit and other asset sites.

## Credits

[ASSET_CREDITS.md](ASSET_CREDITS.md) lists the third-party models and materials, and which files they are in.

## License

**All rights reserved.** You are welcome to look around, but please don't use, copy, modify or sell our work without written permission. The full notice is in [LICENSE](LICENSE).

It does not cover the third-party material in [ASSET_CREDITS.md](ASSET_CREDITS.md), which keeps its own terms.

Want to use something? [Open an issue](https://github.com/mr-ahmiee/FYP/issues) and ask first.
