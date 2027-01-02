# Hollow Million

[Play Hollow Million](https://0-ev3n0dd.github.io/hollow-million/) · [Credits and licenses](credits.txt)

The Hollow Million game pack running in the single-threaded Godot 4.7.2 web player. Use a desktop browser with WebGL 2 and hardware acceleration. Click inside the game for mouse control and audio. Saves stay in the current browser profile.

| Action | Keyboard and mouse | Gamepad |
| --- | --- | --- |
| Move and look | WASD and mouse | Sticks |
| Light attack | Hold left mouse | X |
| Heavy attack | Right mouse | Y |
| Jump (tap for a hop, hold for full height), double jump, enemy step, wall jump | Space | A |
| Dash or hold to sprint | Shift | B |
| Slide | C | LT while sprinting |
| Deflect | V | LT |
| Skills | Q, E, R, G | LB, RB, RT, D-pad up |
| Special and ultimate | F, T | D-pad right, L3 |
| Rift Hook, once Garm is beaten | Middle mouse | D-pad left |
| Lock on / let go | X | R3 |
| Chain list | B | D-pad down |
| Skill tree and relics (C switches), pause | Tab, Esc | Back, Start |

Change any of these except pause in **Settings > Keybinds**, for keyboard, mouse and gamepad. The prompts in the game follow your keys. Ctrl, the F keys and the side mouse buttons belong to the browser and cannot be used here.

## Combos

**Combos** (L is light, H is heavy). Lights build, and a heavy after any of them ends the string with its own job. Heavies build too, and a light ends those:

| | | |
|---|---|---|
| L L L L L | Cleaver | cuts down what is in front |
| L H | Launcher | lifts them (**hold H to go up with them**) |
| L L H | Guard Breaker | a flurry, hardest on a captain's or a Warden's guard |
| L L L H | Wide Blow | clears the space around you |
| L L L L H | Vortex | drags the crowd in, then throws it up |
| L L L L L H | Ground Slam | the biggest crater a light string has |
| H H H H | Earthbreaker | thrust, sweep, a split down the road, then the whole street |
| H L | Draw Cut | straight through the line and out the other side |
| H H L | Whirlwind | hold L to keep spinning, and steer it |
| H H H L | Blade Waves | three waves, far ahead |
| hold H | Charged Cleave | the longer you hold it the further it splits the ground |

**Variety:** ending two strings the same way is worth less each time (70%, 50%, 38%). A different ending each time adds 25%, up to double. The finisher's name and its bonus show under the hit counter.
**The blue bar** under your health is what skills run on, and only the sword fills it: every cut a little, a finished combo the most, and perfect dodges, deflects and enemy steps too. Kills made by skills, the Comet or your Echoes give nothing back. Each skill shows its price.
**Follow up:** cast within about a second of a finisher landing and that skill costs half and hits 35% harder. The bar turns gold and a small line over his head shows how long you have. Zero Hour keeps its own gauge, everything is free while its finisher window is open, and boss powers never cost anything. **Deep Reserve** in the skill tree makes the bar longer.
**In the air a tap keeps you up, a hold brings you down.** L L L keeps them at your height; L L H spikes them into the ground while you stay. H H H is a wide cleave, a rising cut that takes them with you, and a drive straight down. **Hold H** and he winds up a crash, aimed where you look: the longer you hold, the bigger the crater. Hold slide to come out of it sliding; a dash calls it off. Jump on an airborne Hollow to reset your air actions.
**How they take it:** Hollows flinch, stagger, get thrown, held up, slammed, lie there and get up. They only stay in the air while you keep cutting, and then they drop at full speed. Brutes keep their feet until they are half beaten.

**Captains** have a guard, the thin bar under their health. Until it breaks they cannot be lifted. Then launch them (L H), juggle them or execute them (H). Every cut in the air makes them heavier, until they drop and get up with a fresh guard.

## Getting about

- **Keep moving:** hold a direction and he runs through his own swings, bending the way you point. A swing closes the gap to a Hollow up to about 6.5 m in front of him. Once a cut lands you can jump straight out of it.
- **Vault:** run or dash at walls, cars, rubble and steps up to about 2.4 m and he goes over at full speed. Just miss a roof and he **grabs the edge** and flips up.
- **Flow:** hold a direction through a long drop and he rolls out of it at full speed. Push another way during a dash and it bends. Rend Fang, Gravity Well and Twin Fang go off on the run, and skills hand your speed back when they end.
- **Lines:** fourteen to ride in every district, drawn on the map. Run up a low end or drop onto one, then attack, cast or jump off whenever you like. Power lines shock what is below, mooring chains throw you off their far end, foundry pipes boost you if you jump at a steam vent, bridges of light appear when you strike one of their crystals, and prison chains run faster toward the throne.
- **Rift Hook:** beat Garm to take it. Look at a roof, a captain or Warden, a great sword or a line and throw: you fly after it. With none of those in view it drags in a group of Hollows. Two charges, refilled by a wall run, a line or an enemy step.
- **Dash jump:** jump during a dash or a sprint. **Slide:** its own key, on the move or standing still. In the air it drops you into a slide. Jump out of it at any point for a full dash jump.
- **Everything into everything:** any move goes straight into any other at the speed you had.
- **Aiming:** attacks and skills go where the camera looks, up and down too when you are in the air. Movement keys only move. **Attacks follow the camera** in Settings turns this off.
- **Lock-on:** takes the captain or Warden nearest the middle of your view and keeps you both in the picture. The mouse does nothing until you press it again or the target falls.
- **Wall run:** jump along a wall, or straight at one to run up it. Jump kicks off.
- **Momentum:** every dash, jump, slide, wall run and wall kick adds to the speed you already have. Mix them to go fastest; jump right as you land to keep it all. Past 26 m/s you go straight through Hollows.
- Roofs and floors can be stood on, and rings of broken stone throw you skyward.

- **Camera:** it leans into your run and dips when you land, but never turns your view. **Camera motion** in Settings scales it, down to off.

## What the Wardens leave you
Each Warden leaves a new way to move. Only the hook has a button of its own.

| From | | How |
|---|---|---|
| Garm | **Rift Hook** | See above |
| Neris | **Riptide** | Slide and keep the button held to ride a wave. It slows by itself, and every Hollow it takes gives some speed back. It carries you up the front of a building onto the roof. Jump sends it on without you, heavy crashes it |
| Ashur | **Cinder Wings** | Hold jump while falling and fly where you look: down for speed, up for height. Embers burn what is below. Tap heavy for a burning cut from the wings; hold it to dive-bomb, and the higher you start the bigger the crater |
| Viola | **Shatterstep** | Dash in the air, then jump: you kick off a pane of glass whichever way you push, at full speed. Two before you land |
| Malik | **Black Comet** | Speed. From 26 m/s the army is torn off the ground and follows you, up to about 40,000 flat out. Let go of the movement keys and it goes past you as a tidal wave; holding heavy in the air is a meteor; light swings it round you. The full pull takes about 40 seconds to come back |

## The hero

He has a new model in the same cel-shaded style, with a face that reacts in fights. His coat, scarf and hair are simulated: they stream when he runs, flare when he spins and settle when he stops. His animations carry momentum from one move into the next, and the double jump is a somersault.

## Wardens, captains and relics

- Five Wardens, one per district: **Garm** the gate hound, **Neris** the sea serpent, **Ashur** the furnace drake, **Viola** the mirror duellist and **Malik** the six-armed executioner. Meet one straight away: [1](https://0-ev3n0dd.github.io/hollow-million/?warden=1) · [2](https://0-ev3n0dd.github.io/hollow-million/?warden=2) · [3](https://0-ev3n0dd.github.io/hollow-million/?warden=3) · [4](https://0-ev3n0dd.github.io/hollow-million/?warden=4) · [5](https://0-ev3n0dd.github.io/hollow-million/?warden=5). These use a spare save slot.
- **Captains** hold the posts marked with red dots on the map. Each kind has one thing that beats it. Stun one, then press heavy to execute it.
- **Blade Rank** adds a new sword effect at each of its seven levels, from a second slash to a cut across the whole field.
- **Each district is fiercer than the last.** From 100,000 left, whole ranks march on you: every 10,000 you kill adds a tenth of the map to the range they come from, so nobody has to be chased down at the end.
- **Relics** change your skills, and every one you find is always active. Wardens carry five, vaults hold five and monuments give five. Nothing drops at random; the Relics screen says where each one is.

## Skill tree

Tab opens it. Seven branches on one map: wheel zooms, drag moves, Q and E go from branch to branch, your lock key shows it all. A number on a branch is how many things in it you can afford.

| Branch | What is in it |
|---|---|
| **Blade** | Blade Rank, Mastery, Musou Arts, Killing Intent, and one node for each of the thirteen ways to end a combo. Each finisher has five levels, and the fifth changes what it does |
| **Skills** | Three levels for each skill, then two forms of it with five levels each. Own both and use either: same key, same cost. Max both and you can fuse them into one skill that does what both did |
| **Chains** | Every chain is learned and leveled on its own. The fifth level changes it. Each fused skill also makes the chains that use it 15% stronger |
| **Movement** | Flash Step, Momentum, Sky Step (more jumps and dashes in the air), Long Slide, Slipstream (a perfect dodge bursts), Line Rider |
| **Body** | Vitality, Second Wind, Iron Nerve, Blood of the Blade (finishers heal), and the blue bar: Deep Reserve, Hungry Blade, Follow Through |
| **Boss Powers** | Five levels for everything the Wardens leave you. Rift Hook reaches 90 m, Riptide is 76 m wide, Cinder Wings burn 96 m wide, Shatterstep reaches 70 m, Black Comet pulls from 250 m. The fifth level adds something: the hook drags the whole pack, a second wave follows, a dive-bomb leaves the ground on fire, the panes explode, the crater keeps pulling |
| **Fusions** | Eight that join two fused skills, or a fused skill and a maxed boss power |

Movement opens after 1,000 kills, Boss Powers with the first Warden, Fusions with your first fused skill or maxed boss power.

**Runs from before this tree** keep everything that still exists. Chains you could already do stay learned at level 1, and the essence you paid for skill levels past the third comes back to spend.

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
