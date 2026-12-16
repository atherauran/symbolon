# Symbolon

Symbolon is a single-player browser game inspired by Alan Becker’s _Animation vs. Math_. A student is pulled into a homework sheet and has to solve their way out. Carry numbers and operators, build equations, work through physics and biology puzzles, and face the Unknown.

## Getting started

Install Node.js 22.12 or later, then run:

```sh
npm install
npm run dev
```

Open the local address printed in the terminal. The game is designed for a desktop browser with a keyboard and mouse. Progress and settings are saved in the browser.

## How to play

Move through each zone, collect symbols, and place them in the equation rail. Press F to evaluate the equation and operate the device. Look for measurements and other clues in the scene. Square slots take numbers and round slots take operators; aim at a slot to choose it. Racks offer symbols you have learned, while new ones can be found in the world or dropped by enemies.

Falsehoods are walking false equations. Throw a number at one to bring it closer to true, or throw ÷ to halve its error. When the equation becomes true, the enemy drops a symbol. Melee pushes enemies back.

Focus is your health. Holding a symbol or editing an equation slows combat and drains focus; hits also cost focus. Put symbols down to recover it. If focus runs out, you return to the checkpoint. Learning symbols and laws increases your maximum focus.

The five pens have different strengths: Orange has more focus, Green has longer attack warnings and more precise aiming, Yellow sees previews, Blue moves and handles symbols faster, and Red hits harder.

| Control              | Action                                   |
| -------------------- | ---------------------------------------- |
| A/D or Left/Right    | Run                                      |
| Space                | Jump; release early for a shorter jump   |
| E                    | Grab, drop, insert, or retrieve a symbol |
| Mouse and left click | Aim and throw; strike when empty-handed  |
| Scroll or Q          | Cycle symbols at a nearby rack           |
| F                    | Evaluate a nearby rail                   |
| R                    | Restart at the current checkpoint        |
| Escape               | Pause                                    |

The campaign has six chapters covering arithmetic, measurement, motion, forces, light, waves, and biology. Progress is saved at each zone and boss phase. Reached chapters can be replayed from the title screen.

## Development

```sh
npm run build    # Type-check and build into dist/
npm run check    # Type-check
npm test         # Test the math, science rules, and authored puzzles
npm run preview  # Serve the production build locally
```

The game uses TypeScript, Phaser 3, Arcade Physics, and Vite. Art and sound are generated in the game; fonts are bundled.

- `src/content/campaign.ts` defines chapters, puzzles, and boss phases.
- `src/game/` contains the scenes, devices, controls, art, and audio.
- `src/math/`, `src/physics/`, and `src/rules/` contain the expression evaluator and game rules.
- `src/main.ts` handles menus, overlays, and browser saves.

When adding a puzzle, define its canonical solution in the campaign. Tests check that the required symbols are available and that the solution satisfies the device. The tests do not exercise the game in a browser.

### Recording a playthrough

```sh
npm run record                         # Save recordings/symbolon-playthrough.mp4
npm run record -- --from 3.0 --to 4.0  # Record between checkpoints
npm run record -- --dry                # Run the autopilot without capturing video
```

Recording requires Playwright’s Chromium and `ffmpeg`. It steps through the campaign using simulated keyboard and mouse input; enemies and hazards are harmless during recording. The autopilot uses Blue by default because the food-chain lift needs Blue’s jump. A full video takes about 75 minutes to render.

## Credits

Symbolon is an independent fan game, not an official Alan Becker release. It uses STIX Two Math and Manrope under the SIL Open Font License, and Phaser under the MIT License. See `public/third-party-notices.txt` for notices.
