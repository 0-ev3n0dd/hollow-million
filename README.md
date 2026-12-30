# Hollow Million

[Play Hollow Million](https://0-ev3n0dd.github.io/hollow-million/) · [Credits and licenses](credits.txt)

The Hollow Million game pack running in the single-threaded Godot 4.7.2 web player. Use a desktop browser with WebGL 2 and hardware acceleration. Click inside the game for mouse control and audio. Saves stay in the current browser profile.

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Move and look | WASD and mouse | Sticks |
| Light attack | Hold left mouse | X |
| Heavy attack | Right mouse | Y |
| Jump, double jump, enemy step | Space | A |
| Dash or hold to sprint | Shift | B |
| Deflect a boss's blade | V | LT |
| Skills | Q, E, R, G | LB, RB, RT, D-pad up |
| Special and ultimate | F, T | D-pad right, L3 |
| Lock on | X or middle mouse | R3 |
| Chain list | C | D-pad down |
| Skill tree and pause | Tab, Esc | Back, Start |

## Boss duels

- **Deflect** as the gold ring closes on you, then press heavy to riposte. A red marker without a ring cannot be deflected: dash.
- **Blade locks** follow a stopped slam or draw cut. Press light fast to overpower him, or switch on the hold option in Settings.
- **Power moves send you flying** through buildings. Dash to catch yourself, or press heavy just after a wall to kick off it and strike back.
- **Break his guard**, then press heavy to send him through the scenery instead.
- At two thirds and one third of his health he **awakens**.

## The ending

At 999,999 kills one Hollow is left. Walk up to it. What it becomes takes two fights, and the count stays at 1 until both are won. To see it straight away, open the [ending preview](https://0-ev3n0dd.github.io/hollow-million/?ending); it uses its own save slot. Space skips a scene.

## Tips

Try Q then E for Twin Fang. For an aerial combo, use a light attack and hold heavy to follow the enemy up. Jump on an airborne Hollow to reset your air actions.

To host a local copy, run `python -m http.server 8000` in the extracted site folder and open http://localhost:8000/.
