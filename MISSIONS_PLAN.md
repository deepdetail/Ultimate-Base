# Missions plan: courses, starfighter flying, and real-looking vehicles

Phoenix's ideas, approved November 3: missions become arcade courses instead of an open-world sim. A plane flies a lane of rings and a car drives a road with checkpoints. Steering and aiming get help.

## How every update ships
- **GitHub:** a push to the `claude/base-building-game-design-qpewo0` branch.
- **Game link for quick play-testing**, with no upload: https://claude.ai/artifact/2NEphQxGX7mwigZw9zMLPN
- **Website zip** (`dist/basedcommander.com.zip`) for cPanel, whenever the main domain should update.
  - Optional upgrade: cPanel's Git Version Control pulls the site straight from GitHub, so the domain updates in a couple of clicks instead of a zip upload. It needs the owner's GitHub and cPanel logins.

## Decisions (approved)
1. **Starfighter controls for everyone,** with today's realistic flying kept as an option. The mode button cycles STARFIGHTER (the default), ASSISTED and REAL PILOT.
2. **Speed:** automatic, with a BOOST button, in Starfighter mode. Assisted and Real pilot keep the throttle.
3. **Checkpoint size:**
   - A plane counts within about a quarter mile, and within a tenth of a mile is a bullseye worth $1,000.
   - A car counts within about 0.15 mile.
4. **A missed checkpoint:** keep going with fewer points, never get turned around.
5. **Road edges:** soft bumpers that slow you down, not walls (Phase 3).
6. **Auto-lock:** strong in Starfighter, lighter in Assisted, off in Real pilot (Phase 2).
7. **Roads:** smooth made-up roads between real landmarks first; real highways later (Phase 3).

## Phases
| Phase | What | Size | Status |
|---|---|---|---|
| 1 | Starfighter flying, BOOST, forgiving checkpoints, missed checkpoints that hand over to the next, off-course help, cars steered on the stick with GAS and BRAKE | About half a session | **Shipped** (see below) |
| 2 | Auto-targeting: point roughly at a target, it locks in about half a second, aim drifts toward it and shots curve in. Photo missions snap automatically when the camp is close and roughly in view | About a quarter session | **Shipped** (lock-on brackets, curving shots, laser auto-aim, auto photo) |
| 3 | Courses: a real road ribbon on the terrain with soft edges and checkpoint arches; sky lanes of rings with chevrons; obstacles and bad guys along the way (rocks, roadblocks, raider trucks, drones crossing, cliff turrets) | About a full session | **Shipped** (see below; cliff turrets and rock obstacles still to come) |
| 4 | Course layouts for each region, tuned from Phoenix's play | About half a session | Planned |

### Phase 1, as shipped
- **Starfighter flying:**
  - Stick sideways turns (see the flying update of November 10): all the way over, about 44 degrees a second for the Cessna and about 70 for fighters right away, and about a third more when held over.
  - Pull the stick back (down on the screen) to climb and push it forward to dive, and the plane levels itself when you let go.
  - It can't stall, looks ahead and pulls up near the ground, and BOOST goes faster.
- **Checkpoints:**
  - A ring counts within about a quarter mile, and a bullseye (a tenth of a mile) adds $1,000.
  - Flying well past a checkpoint counts it as missed and the next one takes over. Missed rings don't pay.
- **Off-course help:** more than about half a mile off the line, the plane eases back toward the next checkpoint in Starfighter mode. Cars are told to head for the arrow.
- **Cars and boats:**
  - The stick only steers.
  - GAS (tall, green) and BRAKE (red) sit on the right. BRAKE stops, then backs up.
  - The up and down keys still work on a keyboard.
  - FIRE sits above GAS for armed vehicles.
- **Known gap:** cars still drive the open map, so a straight line to a checkpoint can run into a lake. Phase 3's roads fix that.

## Later, noted
- **Hover saucer:** a fast jet-like craft that can stop and hover in place without losing height at zero throttle, and zip around very fast without crashing.

## Real-looking 3D vehicles: what it takes
- **What makes a model look premium on a phone:**
  - An accurate shape, within about one percent.
  - Panel lines and decals baked into textures.
  - Real metal and glass materials, plus soft shadowing and good lighting.
  - Millimeter accuracy is invisible on a phone: a 15 meter jet is drawn about 300 pixels wide.
- **Can Claude or ChatGPT make it from photos? Not at that level yet:**
  - ChatGPT makes flat pictures.
  - Claude builds models from code shapes, which is today's toy look.
  - AI photo-to-3D tools (Meshy, Tripo, Rodin, Hunyuan3D and others) soften panel lines, wobble proportions and make messy geometry on vehicles. That's from memory, and these tools improve fast, so one free test is worth running.
- **What does look exact:** a model a 3D artist built from real drawings, either bought game-ready with a commercial license or commissioned.
- **Trademarks:**
  - There's no known public-domain carve-out for real aircraft or car designs, and makers have gone after games before. That's recalled from memory: a helicopter maker versus a shooter game around 2012, and a Humvee case a game company won in 2020. Neither is verified.
  - The safe pattern: get the exact look, then fictionalize it with new names, no maker logos, and small shape and paint changes. Check with a lawyer before the App Store.
  - A sourced research pass is available on request (High or Max mode).
- **Homework for the owner:**
  1. Pick two test vehicles. Suggested: the Cessna and the Mustang.
  2. Find a game-ready model of each on Sketchfab's store, Fab or CGTrader: PBR textures, a glTF or GLB download, under about 100,000 triangles. Skip "editorial use only" licenses, which forbid games.
  3. Check the license allows commercial app use and changes. A rough budget, from memory: about $20 to $150 for a stock model, and about $300 to $1,500 for a commissioned one.
  4. Put the GLB files in Drive, in BASED Art/3D. Claude then strips logos, renames them, and loads them into the hangar showroom and a mission for a phone test.
  5. Optional: one free AI photo-to-3D test of the same plane, for comparison.
- **The engine question:**
  - The game runs three.js r128 in a web view. That can show a few high-quality models well.
  - A full Metal Storm-style dogfight may eventually need a native engine.
  - Prove it with one licensed model in the hangar first.

## Arcade missions (November 8 and 9), Phoenix's second round
Asked for: shorter trips, obvious targets, Star Fox barrel rolls, easy enemies early, celebrations, the outside view, faster planes, and waypoint boxes like Flight Simulator 2024.
- **Short hops:** three checkpoints about 30 seconds apart (measured 29 to 33 seconds for every vehicle in a headless simulation), heading out toward the region's landmarks. Fast planes on small maps fly a loop around the landmarks so hops stay about 30 seconds.
- **Planes:** about 1.75 times faster in Starfighter mode (capped near F-22 speed), BOOST about 1.5 times on top with speed streaks and a wider view.
- **Waypoint boxes:** a tunnel of floating boxes about 1.3 seconds apart; the next three glow pink. With the stick level the plane eases to the boxes' height. The final target sits right on the path and the boxes dive at it: the simulated approach comes in about 5 degrees off the target.
- **Barrel roll (Starfighter mode only):** double tap the left or right side of the screen (a mouse double click works too). The stick flick was taken out on November 9 because quick steering kept setting it off. A deliberate double flick, lifting the thumb in between, came back on November 10. One spin with a slide; an orb that reaches you mid-roll bounces back. Normal flying never banks past about 30 degrees.
- **Roads:** a road cut into the terrain between landmarks. Let go of the stick and the car follows the road back to the middle; the edges are soft bumpers. Gems along the road.
- **Challenge picker on the mission sheet:** ROOKIE (drones only from the front, one hit, fade once passed, barely hurt), PILOT (slow orbs, some two-hit drones, oncoming trucks), ACE (enemy jets that turn and chase, trucks from behind). The default follows mission wins; any can be picked for testing.
- **Every vehicle can shoot on a mission:** with no weapon upgrade it gets a basic stun blaster. Weapon upgrades hit harder. (Decision for the owner to confirm.)
- **Celebrations:** comic fireballs that stay visible at a distance, BOOM and POW words, points with combos up to x4, lock-on brackets, CHECKPOINT and PERFECT LINE banners, a little repair at each checkpoint, screen shake, a red flash when hit, stars on the results. Synthesized sound effects (no sound files) with a SOUND button.
- **Outside view by default:** each mission opens with about three seconds in the cockpit and a line from the tower, then the camera swoops outside. Tap to skip.
- **The helicopter is out of the game for now:** owners get its full price back ($1,200,000). The prize at 12 wins is now the L-39, and the armored SUV is the prize at 16.
- **3D roster:** `art/MISSION_3D_ROSTER.md` lists the bad guys, targets, obstacles and bosses to build in 3D, with a handover spec so models drop in.

### Controls update (November 9)
Asked for: turns that bank only 10 to 15 degrees at first, pull back to climb like Star Fox and Metal Storm, and no rolling unless you double tap.
- **Gentle turns (Starfighter mode):**
  - The stick all the way over banks about 12 degrees and turns at three quarters of the plane's best rate. (On November 10 the turn became strong from the start, while the bank stays gentle.)
  - Held all the way over for more than about a second, the turn tightens to the full rate and the bank deepens to about 30 degrees.
  - Quick back and forth steering stays under about 11 degrees.
  - Assisted and Real pilot still roll to turn, like a real plane: if the MODE button reads ASSISTED or REAL PILOT, sideways rolls on purpose.
- **Pull back to climb, in every flying mode:**
  - Drag the stick down (or press the down key) to climb, and push it up to dive.
  - The drawn cockpit yoke moves toward the pilot when you pull.
  - The hover's Assisted and Real pilot modes keep a helicopter stick, where pushing forward flies forward.
- **Up and down blend with the boxes:** let go and the plane follows the boxes' height. A small nudge now adds to that height instead of replacing it, so the nose always moves the way you pushed. Before, a small push could pull the plane out of a dive.
- **Rolls only on a double tap:** double tap the left or right side of the screen, or double tap a turn key on a keyboard. Wiggling the stick never rolls.
- **Measured in the headless simulation:**
  - Every plane still finished with full health and no missed targets, with the same 30 second hops.
  - The fast jets flew through more boxes: the F-16 got 63 of 70 on Tahoe, up from 56.

### Flying update (November 10)
Asked for: an autopilot you can switch on and off, a BOOST button, better turning, and an instant barrel roll from a double tap on either side or on the stick that dodges and attacks.
- **Why BOOST seemed to be missing:**
  - BOOST, barrel rolls and the new autopilot are Starfighter features.
  - The MODE button in a mission used to switch modes on every tap. A stray tap could leave a pilot in Assisted, where a throttle replaces BOOST, sideways rolls the plane, and double taps do nothing.
  - Every save is switched back to Starfighter once, with a message.
  - MODE now opens a picker that pauses the mission and explains each mode. Picking a mode there is never undone.
- **AUTOPILOT button:**
  - It sits on the left above the stick (the P key does the same).
  - When it's on, let go of the stick and the plane steers itself along the boxes and holds their height.
  - A thumb on the stick hands control back, and the autopilot takes over again a third of a second after you let go.
  - It stays on between missions until you turn it off. Starfighter only.
- **BOOST:** hold it as long as you like, or tap it for three seconds of boost so your thumb can go back to FIRE. The button glows while you boost.
- **Turning:**
  - The stick all the way over now turns 1.25 times as fast as before, right away: about 44 degrees a second for the Cessna, about 70 for fighters.
  - Held over for about a second, it turns about 1.7 times as fast as before.
  - The first second still banks only about 12 degrees, then deepens to 30.
  - The middle of the stick is gentler, for lining up on the boxes.
- **Instant barrel roll:**
  - Double tap either side of the screen, or double flick the stick: two quick flicks the same way, lifting the thumb in between.
  - It starts the moment the second touch lands and spins at full speed from the start, taking 0.45 seconds instead of 0.6.
  - It slides farther: 34 instead of 26.
  - Holding the stick and wiggling it never rolls.
- **Roll attack and dodge:**
  - The spin smashes any drone, jet or balloon within 30 for full points (SPIN SMASH!, WHIRLWIND!, ROLL ATTACK!), both when it starts and while it spins.
  - It bounces back orbs within 15 instead of 6.5.
- **Measured in the headless simulation:**
  - With the autopilot flying hands-free, every plane finished with full health and no missed targets, and the legs stayed about 30 seconds.
  - It flew through 56 to 70 boxes per run. The F-16 got 66 of 70 on Tahoe and 70 of 71 on Moab.
  - From 70 degrees off course, it was back on the line within 8 seconds.
  - Double taps and double flicks rolled on the second touch. Holding and wiggling the stick, slow double flicks, and flicks in opposite directions never rolled.
  - A roll smashed a drone 25 to one side and one 15 behind on the other side, and left one 45 away alone.

## Low-level runs (November 16), Phoenix's third round
Asked for:
- Missions as one short, fairly straight trip (like Donner Lake to Emerald Bay) instead of a circle around the lake.
- Flying low, under the gang's radar, which is why the boxes are low.
- The terrain shaping the course: gaps between trees, and canyons.
- The same for Utah, with a flight under an arch.
- Slightly smaller planes, without overcorrecting.

- **One run, one trip:**
  - Every plane mission is now a run from one real place to another. Missions no longer start at the base, and fast planes no longer loop around the lake to fill time.
  - The game picks a run that takes this plane roughly 40 to 100 seconds, so slow planes get the short runs and jets the long ones.
  - Each run keeps three stops: two checkpoints on the way and the gang outpost at the end.
- **The runs:**
  - Tahoe, short: Truckee River Canyon (Truckee to Tahoe City) and West Shore (Tahoe City to Emerald Bay).
  - Tahoe, long: Donner Lake to Emerald Bay (down the Truckee River canyon, then along the west shore) and East Shore (Incline Village to South Lake Tahoe).
  - Moab: Arches Run (Moab to Delicate Arch), River to Balanced Rock, and Colorado River Gorge (River Bend to the Fiery Furnace).
  - Donner Lake was missing from the map data, so the flat ground at its level is now filled in as water.
- **How a run is found:**
  - The game searches the real height map for the cheapest path between the two places, where high ground costs more. That makes runs follow valleys, river canyons and shorelines.
  - A gentle pull keeps runs from wandering far from the straight line.
  - Over Lake Tahoe, water far from shore costs more, so runs hug the shoreline with trees on one side.
  - Bends are smoothed only as much as each plane's turning allows.
- **Flying low:**
  - The boxes sit about 17 units above the ground for the Cessna and 24 for fast jets, above the trees on the corridor's edges.
  - They climb early for hills, no steeper than about 19 degrees, and come down gently, at about 13 degrees.
  - The plane holds the boxes' height a short way ahead, so it follows the ground.
  - Ground avoidance steps in only very close to the ground. A bump costs a little health instead of a big hit.
  - There's no TOO LOW warning on these runs.
- **The radar line:**
  - It sits about 60 to 76 units above the boxes.
  - Climb above it and you get a red glow around the screen, RADAR HIGH! in the HUD, a beeping warning and a red laser grid at the line. A meter starts to fill.
  - If the meter fills you're SPOTTED: a squad of drones scrambles from the ground ahead. There are five seconds before it can happen again.
  - Finish without being spotted for a GHOST RUN bonus (+1000).
- **Trees and canyons:**
  - In the Sierra, the run cuts a gap through the forest, lined with two ragged rows of tall pines.
  - In Moab, the canyon walls are the real terrain, and sandstone pillars stand along the run's edges.
  - Clipping a tree or pillar costs a little health and bumps you up, with a "stay in the gap" warning.
- **The arch:** every Moab run passes under a giant red rock arch, built by the game until the GLB model arrives. Flying under it pays +500 (UNDER THE ARCH!).
- **Smaller planes:** planes are drawn 15% smaller, and the chase camera sits a little closer.
- **Measured in the headless simulation (autopilot, hands off):**
  - Every run finished with full health. No radar spots, no tree or pillar hits, no ground bumps.
  - It flew through 78 to 95 percent of the boxes, and went under the arch on every Moab run.
  - Times:
    - Cessna: Truckee River Canyon 65 s, West Shore 76 s, Arches Run 80 s.
    - F-16: Donner Lake to Emerald Bay 52 s, Colorado River Gorge 38 s.
    - L-39: East Shore 64 s, Arches Run 49 s.
    - Rocket: Donner Lake to Emerald Bay 46 s.
  - A 4 second pull-up got spotted, and a swerving test hit the trees, so both checks work.

### Next for low-level runs
- More runs per region from your ideas. (Obstacles inside the corridor shipped in round 5, below.)
- The arch and pillars as real GLB models (see `art/MISSION_3D_ROSTER.md`).
- Moab's runs are short for jets (about 40 to 50 seconds since the November 17 slowdown), because the map is only 32 km across.

## Guns, missiles and a slower pace (November 17), Phoenix's fourth round
Asked for:
- Cannons with rapid-firing bullets that come from each wing and overheat after 10 seconds.
- A total of 4 to 8 heat-seeking rockets or missiles.
- Slower gameplay: it felt a little too fast.

- **Twin wing cannons (planes):**
  - Every plane has a cannon in each wing. The hover saucer has one on each side of its rim.
  - They take turns, left then right, aimed so the two streams cross about 300 units ahead.
  - Each wing fires at the installed weapon's own rate, so together they shoot twice as fast:
    - Bullets fire at least about 14 rounds a second and at most about 28.
    - Rockets and railgun slugs keep their own slower pace.
    - The laser pod fires a beam from each wing.
  - Weapon upgrades in the Hangar still decide the damage, color and muzzle speed.
  - Cars, boats and the tank keep one gun up front, with no heat.
- **Gun heat:**
  - Heat builds while FIRE is held, and 10 seconds straight overheats the guns. When that happens:
    - An OVERHEATED warning shows and a sizzle plays.
    - The FIRE button turns grey and reads HOT!.
    - GUNS HOT shows under the crosshair.
  - Overheated guns cool for 3 seconds, then fire again.
  - Letting go cools them at the same rate, so short bursts never overheat. One second on and one second off peaked at 10 percent heat.
  - Heat shows in two places: a ring around FIRE, and a curved gauge to the left of the crosshair. The gauge stays visible while a thumb covers FIRE.
- **Heat-seeking missiles:**
  - **Load per mission:**
    - Cessna: 4.
    - L-39 and hover saucer: 6.
    - F-16, MiG-29, F/A-18, F-22 and Star Hopper: 8.
  - They hang on the model, on wingtip rails and pylons, and disappear one by one as they fire, left then right.
  - **The MISSILE button:**
    - It sits above FIRE. On a keyboard, M or X fires one.
    - It shows how many are left and pulses red while you're locked on.
    - A lock tone beeps when the lock comes on.
  - **Flight:**
    - The missile drops off its pylon, lights its motor, and chases the target you're locked on to. With no lock, it chases the closest one in front of you.
    - If its target is knocked out first, it looks for another.
    - After 5 seconds it blows up on its own.
  - Heat seekers look for engines, so they skip the supply balloons.
  - On low runs the missile skims over the ground instead of flying into it. It stops skimming right at the end, so it can still hit targets on the ground.
  - A hit knocks out the target and anything else within about 22 units, with DIRECT HIT, KABOOM or SPLASH ONE.
  - The results screen lists missile hits.
- **Slower pace:**
  - Every plane flies at 80 percent of its November 10 speed, in every flying mode. Starfighter mode is still about 1.4 times the speed from before November 10.
  - Drones and enemy jets slow down with it.
  - Runs take about a quarter longer. The picker still gives slow planes the shorter runs.
  - Cruise in Starfighter mode: Cessna 64, L-39 105 and F-16 177 units a second.
- **Measured in the headless simulation (autopilot):**
  - **Overheat:** 10.0 seconds after FIRE starts, every time, then 3.0 seconds to cool. Rounds split evenly between the wings (F-16: 397 left, 396 right).
  - **Missile hits:**
    - F-16, Colorado River Gorge: 7 of 8.
    - Hover, River to Balanced Rock: 6 of 6.
    - L-39, West Shore: 6 of 6.
    - Cessna, Arches Run: 3 of 4.
    - With FIRE held at the same time, the guns often knock out a missile's target first. The missile then looks wider for another one, and blows up after 5 seconds if nothing is left. The F-16 on Colorado River Gorge still hit with 6 of 8.
  - **Low runs, hands off with FIRE held:** every run finished with full health, no radar spots and no tree hits. It flew through 90 to 100 percent of the boxes, and went under the arch on every Moab run.
  - **Times:**
    - Cessna: Truckee River Canyon 82 s, West Shore 95 s, Arches Run 101 s.
    - L-39: East Shore 82 s, Arches Run 61 s.
    - F-16: Donner Lake to Emerald Bay 71 s, Colorado River Gorge 49 s.
    - Star Hopper: Donner Lake to Emerald Bay 58 s.
  - **Earlier controls:** turns, rolls, flicks, the roll attack, BOOST, autopilot and the mode picker all pass.

### Next for weapons
- A feel test on a phone:
  - Is 10 seconds of heat right, and are 3 seconds of cooling too long?
  - Should missiles reload at checkpoints?
- A missile camera. (A lock tone that speeds up while the lock builds shipped in round 5, below.)
- Shorter runs for the Cessna: its Tahoe run is now about 80 seconds.

## Playtest round 5 (November 17), J and Phoenix
Asked for, after playing the sideways missions:
1. Obstacles along the path between waypoints, like a large tree, so you can't just fly straight on autopilot. Avoidable, never impossible.
2. Fly-through checkpoints about 15 to 20 percent further apart.
3. A throttle on the right, thinner than BOOST, resting at full, with BOOST as a button above it.
4. Cannons that feel more realistic and less electric: gray metallic tracers with the yellow streaks, more staccato, in bursts of 3 to 5 seconds.
5. A missile lock from far out (about 1 to 1.5 miles), with a reticle that appears at the initial lock and builds to a full lock over about 3 seconds. Missiles fire with or without a lock, and upgrades can shrink the lock time later.
6. More and better targets: drones now and then, ground targets like trucks, and an enemy outpost near the end that's targetable from far out and takes more than one missile or 5 to 7+ seconds of cannon fire.

Tabled for later: an end boss, importing 3D assets (the Cessna 182 model), and deeper weapon and plane upgrades.

- **Giant obstacles:**
  - A huge pine in the Sierra, a granite rock stack where a run crosses the lake, and a sandstone tower in Moab. Each stands right on the flight line and rises about 20 to 28 units above the flight path.
  - About one every 14 seconds of flying: 3 to 6 on every run a plane can draw. They're spread evenly, at least 4 seconds apart, and never near the start, a checkpoint, the Moab arch or the final run-in.
  - Each leaves a wide gap on both sides (the corridor runs about 48 to 74 units each way from the middle), or you can hop over it just under the radar line.
  - The boxes stop about 2.6 seconds before an obstacle and pick up about 1.8 seconds after it, so a dodge never costs a box.
  - While you're lined up to hit one, a warning (GIANT TREE AHEAD! or ROCK TOWER AHEAD!) and a beep come up about 2.5 seconds ahead.
  - Clipping one hurts once, as much as a drone crash (6 on ROOKIE, 7 on PILOT, 9 on ACE), shoves you clear and breaks the box streak. Slipping past is a NICE DODGE, +50.
  - AUTOPILOT does not steer around them, on purpose. It tells you to take the stick, and once you do near an obstacle it waits until you're past before taking over again.
- **Boxes 18 percent further apart:** about every 1.5 seconds instead of 1.3, and at least 82 units apart instead of 70.
- **Throttle (Starfighter):**
  - A thin throttle on the right edge (30 pixels wide; BOOST is 54) that rests at full, the normal cruise speed. Slide it down to slow to as little as half speed. It stays where you put it.
  - BOOST is now a button right above it, and still goes faster than full, whatever the throttle says.
  - On a keyboard, Q or Ctrl slows down and R speeds back up.
  - ASSISTED and REAL PILOT keep the big throttle.
- **Bursty guns:**
  - Tap FIRE for a 4 second burst, so your thumb is free while it fires. Hold FIRE and the guns fire burst after burst, with about half a second between them.
  - A steady clip you can count: about 9 to 11 rounds a second from both wings for most guns, and about 17 for the Vulcan. These replace the round 4 rates of 14 to 28 a second.
  - Real guns fire plain gray metal rounds with a glowing tracer every third round. They puff gun smoke at the muzzle and make a sharp crack and thump instead of a zap.
  - Planes without a weapon upgrade now have plain Wing Guns with yellow tracers instead of the electric Stun Blaster. Cars and boats keep the Stun Blaster.
  - About 10 seconds of firing still overheats the guns: 11.2 seconds of holding FIRE, counting the pauses.
- **Missile lock:**
  - Keep the nose on a target (within about 16 degrees) and the reticle pops up on it: yellow corners, a ring that fills up over 3 seconds, LOCKING and the range in miles. The seeker beeps speed up as it builds.
  - Range: 1 mile for slow planes up to 1.5 miles for fast jets (Cessna 1, L-39 about 1.2, F-16 1.5).
  - At full lock it snaps tight and turns red with a diamond: LOCKED, a double beep, and the MISSILE button pulses.
  - The lock stays on its target while the nose stays roughly on it, and lets go after half a second pointed away.
  - Missiles fire with or without a lock:
    - Locked: FOX TWO!, and it chases that target hard.
    - Unlocked: it flies straight, only grabs what comes right in front of it (within about a mile), and turns less sharply.
  - The lock time is one setting in the code (`lockTime`), ready for an upgrade that shrinks it.
- **More targets:**
  - Drones now and then: one flight per hop on ROOKIE and two on PILOT and ACE, down from two or three swarms per hop.
  - **A gang convoy every hop:**
    - 2 trucks, or 3 on the last hop, drive up the valley toward you on the ground beside the flight line, never on water.
    - They take 3 hits (4 on PILOT and ACE). On PILOT and ACE they lob orbs.
  - Supply balloons, and enemy jets on ACE, as before.
  - **The enemy outpost (strike runs):**
    - A walled yard about 200 m across with a command hut, a barracks, a hangar, fuel tanks, a radar dish, an anti-air gun and a flag. It stands beside the flight line at the end of the run, and replaces the old radar and road block for planes.
    - Lockable from up to 1.5 miles, with an armor bar floating over it.
    - Armor: about 5.5 seconds of steady fire from your plane's guns on ROOKIE, 6.5 on PILOT and 7.5 on ACE, or 3 missiles (each knocks off 40 percent).
    - It smokes, then burns, as it takes damage. Its gun lobs orbs at you on PILOT and ACE. It goes up in a chain of blasts.
    - Fly past it while it's still standing and you come around for another pass, like a real strafing run. The plane keeps straight for about 2.6 seconds, then swings back around (by itself in Starfighter mode and on AUTOPILOT). You get 35 seconds near it, then the mission ends without it: fewer points, never a loss.
  - Recon flights (planes without a weapon upgrade) still end with the camp photo.
- **Measured in the headless simulation:**
  - **Obstacles:**
    - A scripted pilot that steers around them dodged every one: L-39 on East Shore 6 of 6 (with 36 of 36 boxes), F-16 4 of 4, Cessna in Moab 3 of 3.
    - Hands-off AUTOPILOT hits every one (5 of 5 on the L-39's East Shore run), as designed.
  - **Guns:** a tap gave one 4.05 second burst of 41 rounds. Holding FIRE gave 3 bursts with 2 pauses and overheated at 11.2 seconds.
  - **Throttle:** the L-39 flies 105 units a second at full, 79 at half, 53 at zero and 166 with BOOST.
  - **Lock:** the initial lock came at 474 units (1.18 miles) for the L-39 and 601 units (1.5 miles) for the F-16, and the full lock 3.05 seconds later.
  - **Outpost:** guns only (M2 .50 cal) took 5.9 seconds of firing on ROOKIE, 6.8 on PILOT and 7.8 on ACE. Missiles only took 3 hits on every tier.
  - **The kids' saves:**
    - Phoenix (F/A-18 with the Vulcan): the outpost went down on all three test runs, after 0, 2 and 3 come-around passes.
    - Dude (Cessna with the M2): it went down on the first pass.
    - Both summaries list the dodged obstacles.
  - **Other vehicles:** cars, the tank, the boat, the hover saucer, ASSISTED and REAL PILOT run with no errors.

### Next for round 5
- **A feel test on a phone:**
  - Do the obstacles look big enough from far away?
  - Is a 4 second burst right?
  - Does the 3 second lock feel fair in fast jets? An F-16 at full throttle only gets its full lock about 70 units out, so pulling the throttle back, or a second pass, matters.
- Lock time upgrades in the Hangar.
- Tabled by J and Phoenix: an end boss, the Cessna 182 3D model, and deeper weapon and plane upgrades.

## Round 6, Ship A (November 17), J and Phoenix
Asked for, round 6 items 1, 3 and 4, plus a follow-up:
1. Move the big comic-book combo pop-up out of the middle of the screen to a small status readout on the far left. It's distracting mid-flight.
3. Give each enemy type its own explosion.
4. More kinds of enemies: a slow recon plane (Cessna-like), more ground cars, satellite dishes, small bunkers, mini turrets, walls and barricades.

Follow-up: recon flights should end at the outpost, not the camp photo.

Next is Ship B, the city-by-city mission progression:
- About seven missions per city, getting harder each time, with the new bad guys rolled out step by step.
- Clearing a city unlocks the next base city.
- A base switch button, and tapping an unlocked base on the map switches to it.

Bosses come after that, and the realistic Metal Storm-style look (item 2) later.

- **Status readout:**
  - Combos, kills, checkpoints, bonuses and alerts scroll by in small lines on the far left. The newest is on top, at most 4 show, and each fades after about 3 seconds.
  - Colors: amber for combos, green for good news, red for SPOTTED! and COME AROUND!.
  - Only GO! and the end of the mission still get a big banner in the middle.
  - The floating HIT! words are gone. A quick white X around the gunsight marks each hit instead.
  - Sideways phones show the readout under the AUTOPILOT button; upright, under the objective.
- **Explosions by enemy type:**
  - Drones: an electric pop with blue sparks and rotor bits.
  - Enemy jets: a big fireball, then a crash on the ground.
  - The recon plane: a fireball, and a white smoke trail as it spins down.
  - Cars and trucks: a rising fireball, then a burning wreck tipped on its side, with black smoke and flames. Buggies blow up smaller.
  - Balloons: a pop with confetti.
  - Mines: a water geyser.
  - Road blocks, concrete barriers and barricades: they crumble in a cloud of dust.
  - Bunkers: a heavy blast with a dust ring and concrete chunks, leaving a flattened, smoking ruin.
  - Dishes: sparks and a toppled dish.
  - Turrets: the gun gets blown off.
  - Each has its own sound: zap, crack, pop, splash, crunch or boom.
- **New bad guys (planes):**
  - **Gang forts:** one every hop, beside the flight line on dry ground. Each has:
    - a concrete bunker
    - a mini turret (two on PILOT and ACE) that swings toward you
    - a satellite dish
    - a row of concrete barriers
    - a sandbag barricade with steel hedgehogs
    - On PILOT and ACE the bunker and turrets shoot orbs.
  - **Mixed convoys:**
    - A pickup with a gun in the back that swings toward you (it shoots on PILOT and ACE).
    - A truck, a fast buggy and a tough SUV.
  - **A slow recon plane:**
    - A gang Cessna a little above the flight line, flying the same way at about 40 percent of your speed, so you catch it from behind.
    - One on the middle hop, plus another on the last hop on PILOT and ACE.
  - **Points:** bunker 300, turret 200, recon plane 200, dish 150, barriers and barricades 60, vehicles 250.
- **Recon flights end at the outpost:** every plane now flies a strike run to the enemy outpost, including planes without a weapon upgrade, which have the Wing Guns and missiles. The camp photo is gone from flying missions.
- **Cash:** doubling the bad guys made plane missions pay 30 to 60 percent more, because knockouts and points count toward the cash. On plane runs those now count for less, which keeps the cash near round 5's level (the kids' test runs now pay 0 to 20 percent more). Ship B's per-city rewards will set this properly.
- **Measured in the headless simulation:**
  - **L-39 on East Shore:**
    - 3 forts, a mixed convoy every hop and the recon plane appeared.
    - A scripted pilot knocked out most of them and the outpost, with no errors.
    - The readout never showed more than 4 lines, and it sits clear of the AUTOPILOT button in both orientations.
  - **Cessna without a weapon upgrade, in Moab:** now a strike run; the outpost was destroyed.
  - **F-16 on ACE:** 6 turrets, 4 enemy jets and 2 recon planes; the outpost was destroyed.
  - **The kids' saves:** Phoenix's and Dude's runs all destroyed the outpost, and the summaries are fine.
  - **Other vehicles:** cars, the tank, the boat, the hover saucer, ASSISTED and REAL PILOT run with no errors.

## Round 6, Ship B (November 17), J and Phoenix: the campaign, city by city
Asked for, in order of importance:
1. **Mission progression.** The Hangar gave a random mission every time, and the map let you click a town, go there and raid it. J wanted that replaced:
   - Flying missions from the Hangar should advance you along the map, outpost by outpost.
   - About seven successful missions per city, getting slightly harder each time, with cooler, varied bad guys.
   - Clearing them unlocks the next base city.
   - A button switches between unlocked bases, and tapping an unlocked base on the map switches to it.
2. Recon flights end at the outpost (shipped in Ship A).

Still to come: bosses and the realistic look.

- **Three base cities:** your home (Lake Tahoe or Moab), then Las Vegas, then the other home region.
- **Seven missions per city:**
  - **From your home:** six outposts down the road to Las Vegas, then the assault on the Las Vegas gang fortress.
    - Lake Tahoe's road: Truckee, Carson City, Yerington, Hawthorne, Tonopah, Beatty, then Las Vegas.
    - Moab's road drops one Utah town to make seven.
  - **From Las Vegas:** six towns down the road to the other home region, then the assault on it. From the Lake Tahoe side: Mesquite, St. George, Cedar City, Torrey, Hanksville, Green River, then Moab.
  - **The last city:** seven patrols around it. For Moab: Delicate Arch, Fiery Furnace, Balanced Rock, Slickrock, Colorado River, Canyonlands and Castle Valley.
  - **What counts:** a mission counts when its outpost is destroyed. If the outpost is still standing at the end, you fly that mission again.
  - **Opening a city:** winning the seventh mission opens the next city, with a bonus ($50,000, then $100,000), and the summary offers to fly from there.
  - **After a city is cleared:** its missions become patrols at its top difficulty.
- **Harder each mission, with the new bad guys rolling out:**
  - **Lake Tahoe (ROOKIE):**
    - Mission 1: drones, a truck convoy and supply balloons.
    - Mission 2: adds the slow recon plane.
    - Mission 3: gang forts (a bunker behind barriers) and fast buggies.
    - Mission 4: mini turrets.
    - Mission 5: drones, bunkers and turrets that shoot back, plus satellite dishes and pickups with guns.
    - Mission 7: tougher red drones.
  - **Las Vegas (PILOT):** bigger squads, two turrets a fort and armored SUVs from mission 1, and an enemy jet from mission 3.
  - **The last city (ACE):** two enemy jets from mission 2.
  - **Pay and armor:** the cash grows with the difficulty (about 4 percent more each mission). The enemy outpost's armor grows too, from 5.5 seconds of gunfire at the start up to 8.
  - **The mission card shows:** the mission number, seven progress dots, the outpost, the difficulty and what's new this mission.
- **Switching base cities:**
  - **Ways to switch:**
    - A city button on the main screen, above the MAP button, once two cities are open.
    - City tabs on every mission card.
    - Tapping an open city on the map, or SWITCH BASE there.
  - Your crew flies its plane missions from the city you pick. Cars and boats fly from it too, on that city's map.
  - Your base itself stays where it is.
- **The map is the campaign board:**
  - Each town on the road shows Taken, Next mission (pulsing), or the number of a mission still ahead. Cities show Open base.
  - Tap a town to see where it stands.
  - The recon flights and raids from the map are gone.
  - It opens on your next mission's town, and the last city's patrols sit in a ring around it.
- **Old saves:**
  - Towns captured on the old map count as missions won (Dude's save starts at mission 2).
  - Capturing Las Vegas opens it.
  - A region your planes reached opens everything before it. The Moab test copy of Phoenix's save has all three cities open, with Moab at mission 1.
  - Phoenix's real save starts at Lake Tahoe mission 1.
- **Where missions fly, for now:** the Nevada towns fly on the Sierra 3D map and the Utah towns on the Moab canyons, named for the town, until each stretch gets its own terrain.
- **Measured in the headless simulation:**
  - **Fresh game, mission 1 (Truckee, ROOKIE):** drones, trucks and balloons only. Won with the outpost down, then "Truckee is yours! Next: mission 2 of 7, Carson City."
  - **Mission 7, the assault on Las Vegas:** forts and the recon plane by then, and armor 60. Won; Las Vegas opened with the $50,000 bonus, and the city button appeared.
  - **Las Vegas mission 1 (Mesquite, PILOT, on the Moab canyons):** won, then "Next: mission 2 of 7, St. George."
  - **The kids' saves:**
    - Phoenix's: mission 1 won on all three test runs.
    - Dude's: mission 2 won (his old map progress carried over).
    - The Moab test copy: Lake Tahoe and Las Vegas cleared, Moab open at mission 1.
  - **Other vehicles:** cars, the tank, the boat, the hover saucer, ASSISTED and REAL PILOT run with no errors.

### Next for the campaign
- Bosses at the city assaults (a fortress, and the original six-legged walker), once J and Phoenix answer.
- Real terrain for the Nevada and Utah towns, a flyover on the map when a city opens, and Sky Vegas and the Bahamas as later cities.
- The first missions may feel easy for a high-level save like Phoenix's. A way for veterans to skip ahead is one option.

## Round 6, Ship C (November 17), J and Phoenix: real rock, and walls, gaps and tunnels
Asked for:
1. **Moab obstacles:** they didn't love the Moab spires. Make them look more like real rocks.
2. **New obstacle types, varied across the mission progression:**
   - Walls you have to fly over.
   - A flat wall with a gap you fly through (like flying under a bridge).
   - A bigger, grander arch to fly under (the old one felt small).
   - A short cave or tunnel you fly into and out of. One of the Tahoe missions should have one.
   - Mixed into missions as the progression gets harder, not all at once.

- **Real-looking rock:**
  - The Moab rock towers (the obstacles), the sandstone pillars along the canyons and Balanced Rock now share one shape: a tower that tapers in stepped ledges, the way layered sandstone weathers, up to a flat top of darker cap rock. Before, they were stacked cylinders.
  - They're banded red, orange and cream like real Moab rock, with ragged sides.
  - The Sierra's rock (its walls and the tunnel's spur) is banded granite gray.
- **The grand arch:**
  - About 240 units across (it was 150) and about 65 units over the flight line, in layered sandstone.
  - In a deep canyon its feet go into the canyon walls instead of standing on the rims far overhead, so you see it span the canyon as you fly under.
  - Still worth 500 points.
- **Walls to fly over:**
  - A rock wall right across the corridor (a fin of sandstone in Moab, granite in the Sierra), about 20 units over the flight line.
  - Pull up over it: OVER THE WALL! +60.
  - Hit it and it stings like a giant tree, then bumps you up over the top.
  - Only on dry ground.
- **A wall with a gap:**
  - A concrete gang wall across the corridor with one gap in the middle, framed in yellow hazard stripes, and a box in the gap to line you up: THREADED THE GAP! +100.
  - Over water it's a bridge instead: a steel deck on concrete piers, with a box under it: UNDER THE BRIDGE! +100.
  - Hit the wall, the deck or a pier and you get nudged back toward the gap.
- **The tunnel:**
  - A short tunnel through a rock spur: about 1.5 seconds of flying, 46 to 67 units wide and 32 to 46 tall, with lamps along the roof and a box at the mouth.
  - The boxes level out through it, so letting go flies you down the middle: THROUGH THE TUNNEL! +150.
  - Scrape the side and it costs about half a crash and nudges you back to the middle.
  - It goes on the straightest dry stretch in the middle of the run.
- **When they show up (the mix):**
  - **Lake Tahoe:**
    - Missions 1 and 2: only giant trees and rock stacks.
    - Mission 3 adds a wall.
    - Mission 4 adds the tunnel, always: a mission with a tunnel gets a canyon run (the Truckee River Canyon or Donner Lake to Emerald Bay), never a shoreline run over the lake.
    - Missions 5 to 7: a wall and a wall with a gap.
  - **Las Vegas:** a wall and a gap from mission 1, two walls from mission 4, a tunnel in missions 5 and 7, two gaps from mission 6.
  - **The last city:** two walls and two gaps every mission, and a tunnel every other mission.
  - **Patrols around Lake Tahoe:** a wall and a gap, and a tunnel every other one.
  - **The rules:**
    - Walls and gaps take turns.
    - Every run keeps at least one giant tree or rock tower.
    - The total still depends on the run's length (2 to 6 obstacles), so a slow plane's short run gets fewer.
- **What tells you:**
  - **The mission card's "New this mission":**
    - "a wall to fly over" (Lake Tahoe 3)
    - "a short tunnel" (Lake Tahoe 4, the first time only)
    - "a wall with a gap (or a bridge) to fly through" (Lake Tahoe 5)
    - "two walls to fly over" (Las Vegas 4)
    - "two walls with gaps" (Las Vegas 6)
  - **The tower's briefing** names what's on the run, for example "Up ahead: pull up over the wall and stay in the middle of the tunnel."
  - **The warning and the beep** come only when you're lined up to hit it. They look at your height over the boxes and how far off center you are, carried forward to the obstacle, so a pilot already lined up for a gap or a tunnel hears nothing.
  - **The summary** reads "Obstacles cleared: X of Y" and counts every kind.
- **Measured in the headless simulation** (three scripted pilots: a careful one, a careless one with autopilot steering only, and a sloppy one 40 units off center):
  - **Lake Tahoe mission 4** (Truckee River Canyon, L-39):
    - Careful: over the wall and through the tunnel, no damage.
    - Careless: hit the wall (7 hull), bumped over, then through the tunnel (it's centered).
    - Sloppy: hit the wall and scraped the tunnel twice (12 hull).
    - All three finished.
  - **Lake Tahoe patrol** (West Shore): the bridge over the lake. Careful and careless both flew under it (+100). Sloppy flew under the side span (no bonus, no hit).
  - **Las Vegas mission 5** (Colorado River Gorge, F-18): two walls, the tunnel and a gap. Careful cleared all four. Careless hit both walls (8 each) and still made the tunnel and the gap.
  - **Moab mission 7** (Cessna, a short run): a wall, the tunnel and a rock tower. All three pilots finished.
  - **The warning:** in the final pass, only the sloppy pilot heard TUNNEL AHEAD (the careful and careless pilots were already lined up), and all three heard WALL AHEAD.
  - **The arch:** every pilot flew under it on every Moab-canyon run.
  - **Hitting the tunnel's rock face:** just above the mouth you're bumped into the tunnel; high on the spur, up over the top; on the spur's side, up over the side. The rock collides where it's drawn (its rounded top).
  - **Tunnel placement:** tunnels fit on every canyon run the L-39, F-18 and Cessna get, and the climb into one is 14 degrees at most.
  - **The radar:** flying over a wall stays under it (the wall's top is about 20 units up, the radar line 62 or more).
  - **Unchanged:** the campaign flow (mission 1, the assault on Las Vegas, Las Vegas mission 1 and its arch bonus) and the kids' saves (Phoenix's and the Moab test copy).

### Next for obstacles
- Moving obstacles (a swinging crane, a drawbridge), power lines to duck under, and gang graffiti on the gap walls.
- The real canyon floor shows in a corner of some Moab tunnels (it only looks like drifted sand, and you can't hit it in the middle).

## Round 7 (December 8), J and Phoenix: weapons, pickups, radar, realistic explosions and cash
Asked for:
1. **Cannons:** a faster fire rate, 500 of 500 rounds to start with a counter on screen, and tracers that are separate, faster rounds (not a continuous light trail), less yellow and more like real metal fire.
2. **Missiles:** a more realistic rocket, and lock-on that happens by itself from further out, with homing, so you don't have to point straight at the target.
3. **Pickups you fly through,** like grabbing a star in a kart racer: narrow rings for cannon ammo, for a missile reload, and maybe a bonus.
4. **Radar:** longer range, so targets show earlier and lock-on can start sooner.
5. **Kills and targets:** no more big "boom pow" words (each enemy just explodes realistically), a few more targets for now, and crates in various spots that sometimes hold a bonus.
6. **Scoring:** every target worth dollars (the flight bonus), streak bonuses for hits in a row, and end-of-flight bonuses: $10,000 for every major target, and bigger ones for getting every target and for total destruction, crates included ($50,000 and $100,000).

- **The guns:**
  - They fire about twice as fast: about 14 rounds a second from both wings for the Wing Guns, 20 for the .50 cal and 28 for the Vulcan.
  - Every plane with real guns starts with **500 of 500 rounds**. The count is on the FIRE button and under the gunsight (orange at 100 left, a blinking NO AMMO at none, and the button reads EMPTY).
  - Out of rounds, FIRE just clicks and tells you to fly through an AMMO ring. A plane with a laser has nothing to count.
  - The rounds fly 1.6 times as fast. The lead marker knows.
  - **Tracers:** every third round is a short orange-red streak with a white-hot core (real tracers burn red), so the stream reads as separate rounds. The others are plain gray metal. The muzzle flash and the hit sparks are a warmer orange instead of yellow.
- **The missile:**
  - A slim off-white body with a yellow warhead band and a brown motor band, a gray seeker head with a dark glass tip, four small canards, four swept tail fins, a dark nozzle and a white-hot exhaust inside an orange plume. Its smoke trail starts sooner and lasts longer.
  - It turns harder and flies for 7 seconds (was 5).
- **Lock-on, now automatic:**
  - The radar picks a target up to two miles out (two and a half for fast jets) anywhere within about 40 degrees of the nose, big targets first. The reticle builds to a full lock over 3 seconds, as before, and holds while the target stays within about 60 degrees.
  - A missile fired without a lock grabs the first thing in its seeker's cone, out to about 900 units.
- **The radar scope** (top right):
  - Heading up with you in the middle, out to three miles (four for fast jets), a ring every mile and a sweep.
  - It shows the course ahead, the next checkpoint (an arrow on the rim when it's further out), the pickup rings, and the bad guys: red squares on the ground, red triangles in the air, bigger for big targets, a pulsing red diamond for the enemy outpost and a ring on the one you're locking.
  - Tap it to switch to the whole map and back.
  - Bad guys now appear before they reach radar range, and each one the radar sees gets a small red box on screen (a bigger box for big targets).
- **Pickup rings:**
  - Six per run, each just off one side of the boxes and narrow enough that you have to steer for it: two AMMO (orange, fills you back to 500), two MISSILES (blue, fills every rail) and two gold STARS ($2,500 each).
  - They keep clear of the obstacles (with room after each one to drop back down to the boxes), the checkpoints, the arch and the final run in.
  - Fly past one and it shrinks away.
- **Realistic explosions:**
  - Each blast is a quick warm flash, a fireball of flame lobes that boil outward and cool from white-hot to orange to dull red, black smoke that rises and spreads, flying debris and hot sparks. The cartoon shockwave ring is gone.
  - Every kind of bad guy still goes out its own way: a fuel tank mushrooms into a column of black smoke, a truck's fuel goes up a moment after it's hit, a missile launcher's missiles cook off one after another, crates burst into splinters and dust, balloons tear apart.
  - Smoke everywhere (gun smoke, missile trails, burning wrecks, dust) is soft and cloudy instead of gray balls.
- **No comic words:**
  - The status readout just names what you knocked out and what it's worth, for example DRONE +$500 or FUEL TANK +$1,500.
  - Crash messages are plain too, for example YOU HIT THE WALL, MISSED THE GAP and GROUND! PULL UP!
- **More targets:**
  - A **gang fuel depot** on the second and third hops of every plane mission: two fuel tanks, a wooden watchtower and a stack of crates.
  - From the middle of Lake Tahoe on, an **attack helicopter** hovers over it and turns to face you. From Las Vegas on, a **missile launcher truck** guards it. On PILOT and ACE both shoot orbs.
  - **Crates:** wooden supply crates in stacks of two to four by every fort and depot and somewhere along every hop. They don't fight back. About 3 in 10 hold a bonus (AMMO +200 rounds, MISSILES +2 or $2,500 cash, most likely whatever you're short of), which floats up and drifts over to your plane once you're close.
- **Cash scoring on plane runs** (cars and boats still score points):
  - **Every target pays:** drone $500 (armored $750), supply balloon $400, crate $250, barrier and barricade $400, watchtower $600, radar dish $1,000, buggy $1,000, gun truck $1,200, truck, turret and fuel tank $1,500, SUV $2,000, bunker, recon plane and helicopter $3,000, missile launcher $3,500, enemy jet $4,000, the enemy outpost $10,000.
  - **So does flying well:** a box $50, ten boxes in a row $500, a checkpoint $500, a bullseye $1,000, a dodge $250, over a wall $300, a gap or a bridge $500, a tunnel $750, the arch $2,500, a ghost run $5,000.
  - **Streaks:** kills within 4 seconds of each other build a streak, and each kill in a row pays 10 percent more of its value than the one before, up to double. Getting hit ends the streak.
  - The HUD's SCORE is now **BONUS** in dollars.
  - **The end of the flight:** mission pay (as before, by challenge), plus the flight bonus, plus $10,000 for every big target (bunker, enemy jet, recon plane, helicopter, missile launcher and the outpost), plus $50,000 for every target, plus $100,000 more for total destruction (every target and every crate). Then the first discovery and city bonuses.
  - The results show it line by line, with what you missed in gray, and the targets as "X of Y".
  - The mission card says the same: mission pay (about $22,000 on ROOKIE, more on harder challenges), plus each target's cash and the end-of-flight bonuses.
  - **Stars** come from the flight bonus (without streaks) against what the run could pay: three stars at 75 percent, two at 40.
- **Measured in the headless simulation** (a careful scripted pilot that flies the boxes, shoots what's in front of it, fires missiles on a lock and steers for the rings, and a lazy one that never shoots):
  - **Lake Tahoe mission 4, Cessna** (Truckee River Canyon): every ring (6 of 6), 39 of 39 targets, 20 to 23 crates of 22 to 24, missiles 8 to 10 hits from 10 to 12. Cash about $250,000 to $360,000 (round 6: about $84,000 on the same mission). Rounds left at the end: 270 to 470.
  - **Las Vegas mission 5, F-16:** 5 or 6 rings of 6, 40 to 45 of 52 to 57 targets, 6 to 10 crates of 22 to 24. Cash about $250,000 to $270,000 (round 6: about $142,000). The Vulcan ends with 170 to 330 rounds.
  - **Las Vegas mission 2, F-22 (ACE):** 37 of 58 targets, two stars under the new bar. About $215,000 to $255,000.
  - **The lazy pilot,** Cessna: 4 of 39 targets, one star, about $55,000.
  - **Lock-on:** it picks targets up to about 800 units out (two miles) on the Cessna, up to 39 degrees off the nose.
  - **Moab mission 5, F-16 (ACE, Colorado River Gorge):** 22 of 61 targets, 3 of 21 crates, only 2 of 6 rings (the walls and tunnel pulled the pilot off them), so the Vulcan ran dry. One star, about $145,000.
  - **Frame cost** in the software renderer: about 7 to 11 percent more per frame than round 6 (more targets, the soft smoke and the radar), no errors.
  - **Unchanged:** cars and boats (they still score points), and the campaign flow.

### Next for weapons and scoring
- **Rescues at outposts** (the kids' idea, in the spirit of Sky Force Reloaded): people to pick up at the outposts for a bonus.
- The full target rework the kids mentioned (this round only added a few).
- Tune the economy: a great run now pays two to four times what it did. Dial the dollar values or the end bonuses if cash comes too fast.
- A slow plane can wipe out everything on its run, but a fast jet usually can't, so the Cessna earns the total destruction bonus most easily. Maybe scale the end bonuses by plane speed or challenge.
- Ammo upgrades (more rounds, faster reloads) and a lock-time upgrade.

## Round 8 (December 9), J and Phoenix: a realism pass on the light and the air
Asked for (lighting and atmosphere only, no real-world terrain yet):
1. **Distance haze or fog.**
2. **A proper sky with a sun that casts shadows.**
3. **Filmic tone mapping and color,** so things stop looking flat.
4. **A soft glow or bloom** on explosions and tracers.
5. **Light motion blur or speed effects** at high speed, if cheap.
6. Keep it running well on phones and older laptops, and keep the terrain code easy to swap (realistic terrain comes next).

- **The sky:**
  - A real sky dome: deep blue overhead fading to a pale horizon, a warm glow around the sun and a small sun disc. The clouds are unchanged.
  - Each map has its own light. Lake Tahoe is cool and clear. Moab is warmer, with a peach horizon and a lower sun from the other side.
- **Haze:**
  - Distant hills fade into the sky's own color at the horizon, thicker low down and thinner up high, like real air, so far ridges go soft and blue instead of stopping at a hard edge. The edge of the map fades out too.
  - Glowing things (tracers, fire, sparks) fade to nothing in the haze instead of turning gray.
- **The sun and shadows:**
  - Planes, helicopters, buildings, trucks, crates, rock pillars and trees cast real shadows on the ground around you. The shadow area follows you (a patch about 240 to 520 units across, sitting a little ahead of you) and its edges fade out softly.
  - The mountains shade the valleys next to them. That's worked out once when the mission loads and baked into the ground's light, so it costs nothing while flying. Trees standing in a mountain's shadow are darker too.
- **Filmic color:**
  - A gentle filmic curve, so bright skies and sunlit rock no longer burn out to white and shaded slopes keep their color, with slightly warmer highlights and cooler shadows.
  - Shiny planes and cars reflect the actual sky above them and the ground below.
  - The cartoon four-step shading is softened into smoother light.
- **Water:** small moving ripples, more sky reflected at low angles (like a real lake) and a glint of sun.
- **Glow:** a soft glow around every explosion (bigger for big blasts), around tracers, the muzzle flash, missile flames and enemy orbs. Orbs you deflect glow cyan.
- **Speed:** at BOOST or near top speed, faint streaks rush past and the edges of the screen darken a little. Planes only.
- **Fixed along the way:**
  - Whole patches of forest (and some boxes and rock pillars) used to blink out when their middle went off screen. The forest is now split into patches that are each drawn or skipped properly, and patches past the tree distance aren't drawn at all.
  - On car missions the road and its shoulders now face up properly, so the sun's shadows don't draw stripes across them.
- **Graphics quality** (SETTINGS, the GRAPHICS button, which cycles AUTO, HIGH, MEDIUM and LOW and is remembered on each device):
  - **LOW:** no sun shadows (the mountain shading stays), trees out to 3,200 units, and the picture drawn at normal sharpness instead of the screen's full sharpness. The fastest.
  - **MEDIUM:** sun shadows, trees out to 4,200, sharpness up to 1.5 times (the same as before on phones; a little softer than before on big sharp screens).
  - **HIGH:** the crispest shadows (twice the detail), trees out to 5,200 with shadows on the trees too, and the same sharpness as before (up to twice on big screens).
  - **AUTO** (the default): phones, tablets, small screens and computers with 4 or fewer cores start on MEDIUM, everything else on HIGH. If the game drops under about 26 frames a second for 2.5 seconds, it steps down a level, says so in the feed and remembers it on that device. A single hiccup (a new effect being set up) doesn't count. Picking AUTO again in Settings lets it try the top level again.
- **Ready for real terrain:** the land and water meshes are now built in one function (terrainMeshes). It takes the height grid, the map size and the water mask and returns the land and water. Real-world terrain can replace it without touching the rest of the game, which only reads heights through the height grid. The lighting, haze, shadows and baked mountain shading all work on whatever it returns.
- **Measured in the headless simulation** (software rendering, so only the ratios mean anything; two runs each, Lake Tahoe mission 4 in the Cessna):
  - **Frame cost against round 7:** LOW about 42 percent less, MEDIUM about 13 percent less, HIGH about 6 percent less in normal flight. In a burst of six big blasts: LOW about 44 percent less, MEDIUM and HIGH about 2 percent more. The savings come from skipping forest patches past the tree distance (about 40 to 50 percent fewer triangles per frame), which pays for the shadows and the haze.
  - Draw calls are up about 18 to 36 percent (the shadow pass and the glow), something to watch on phones.
  - **Gameplay unchanged:** the scripted pilot finishes Lake Tahoe mission 4 (Cessna) and Moab mission 5 (F-16) on both versions with the same spread of results, no errors. Tahoe: 39 of 39 targets and three stars on both. Moab: 21 to 25 of 59 targets on both; the outpost went down in all three runs on the old version and two of three on the new one (the miss came with a missed checkpoint, and both repeats were clean). The missions are laid out a little differently on every run of either version, so only the spread can be compared.
  - The GRAPHICS button cycles and saves correctly. No errors in any screenshot run on any level.

### Next for graphics
- **Realistic terrain at little or no cost** (the next round): real elevation for each map from free public data, finer detail near the plane and real ground colors, dropped in through terrainMeshes.
- A real check on phones and older laptops (the numbers above come from software rendering, not a real graphics chip), then tune the levels and the AUTO rule.
- Maybe: soft shadows from the clouds, a sunset or night version of each map, and heat shimmer behind jets.

## Round 9 (December 23), J and Phoenix: the map as the launch screen, and step upgrades
Asked for (a small first pass):
1. **Merge the Hangar map with mission progression, Sky Force style.** Launching from the Hangar shows a map of the mission path, each town a node that unlocks when the one before is cleared, and launching flies you to that spot.
2. **Capture after a win.** J floated a team going in to capture the base after you fly in. It was open at first, so capture was automatic. John's answer later the same day: "the ground team is separate", so it is now its own step after the flight (below).
3. **Step upgrades like Sky Force and Metal Storm:** level separate parts of each plane or vehicle in small steps (armor, engine, gun damage and fire rate, missiles and so on) with rising costs paid in mission cash. Per vehicle, which John confirmed: "each vehicle has its own upgrade".

- **The map is the launch screen for plane missions:**
  - In the Hangar, LAUNCH MISSION on a plane now opens the road map instead of the mission card. A bar along the bottom shows the next mission ("Mission 3 of 7, Yerington"), its difficulty, what's new in it, the seven progress dots, BRIEFING (the old mission card, unchanged) and FLY.
  - FLY: your plane flies across the map from your last town (or your base) to the next town in about two seconds, the map scrolling along with it, then the mission loads. LAUNCH MISSION on the briefing card does the same.
  - The towns were already nodes that unlock in order (round 6) and only the next one can be flown. That stays: taken towns show your marker, the next town pulses with the gang's picture, later ones are numbered.
  - It works on every city: the home road, the road from Las Vegas (the second map page) and the last city's ring of towns. When a city is cleared, the bar offers a patrol plus a FLY FROM button for the next city, which switches base and shows that city's first mission.
  - Cars and boats, and the homes with no road map yet (Atlantis, Sky Vegas), still open the mission card. The MAP button on the main screen opens the map as before, without the launch bar.
- **The ground team takes the town, a separate step after the flight:**
  - The win rule for the flight is unchanged: knock out the outpost. That now leaves the town marked "outpost down" (ringed in red on the map), and the campaign waits there. The town only becomes yours, and the next one only unlocks, when you send the ground team in.
  - SEND THE GROUND TEAM is on the results screen, on the map's launch bar (SEND TEAM in place of FLY), on the town's card when you tap it on the map, and on the mission card. You can send the team straight away or come back to it later.
  - On the map a YOUR TEAM marker drives in from the last town, the town flips to yours with a CAPTURED! stamp, and the next town lights up, about two and a half seconds. The bonus for clearing a city is paid at that moment, not at the end of the flight. Where there's no road map yet (Atlantis, Sky Vegas), the button takes the town at once.
  - Each city keeps its own waiting town, so switching base cities never loses one, and a plane can't fly past a waiting town: launching sends the team instead.
  - A simple first version: there's no fight and nothing to lose yet. The step is in two functions (teamGo, which picks where it plays, and teamTake, which hands over the town), so a playable capture can drop in later.
  - The results screen also has UPGRADE THE (plane), which goes straight to its upgrades, after a loss too.
- **Step upgrades** (the vehicle's page in the Hangar):
  - Each vehicle levels its own parts in small steps, paid with mission cash. Each step costs 40 percent more than the one before, so the tenth costs about 20 times the first. No Hangar level is needed any more (it was Level 4).
  - **Armor,** 10 steps: 9 percent less damage at step 1, half damage at step 10.
  - **Engine,** 10 steps: 2 percent more top speed (and climb power) per step, 20 percent at step 10.
  - **Gun damage,** 10 steps: 10 percent more per hit, double at step 10. Missiles are not affected.
  - **Fire rate,** 10 steps: 5 percent faster per step, 50 percent at step 10 (beam weapons too).
  - **Missiles** (planes), 6 steps: one more missile per step, so an F-16 goes from 8 to 14.
  - **Ammo** (planes with guns), 10 steps: 50 more rounds per step, 500 up to 1,000.
  - Cars get Armor, Engine, Gun damage and Fire rate.
  - **Prices** (first step, then tenth): $5,000 to $105,000 for the cheap ones (Cessna, L-39, cars, boats), $18,000 to $370,000 on an F-16, $32,500 to $670,000 on an F-22, with $40,000 as the top first step. Ten steps of one part: about $350,000 on a Cessna and $1.25 million on an F-16. Every part maxed: about $1.8 million on a Cessna and $6.5 million on an F-16. For scale, the test missions paid about $110,000 to $260,000 each.
  - Each button shows the part's name where it has one (the same names as before), the step bars, what you have now, what the next step gives and its price. The heading shows your cash. Buttons you can't afford are greyed out.
  - Old saves keep what they bought: old Engine and Armor stages 2 to 5 become steps 3, 5, 8 and 10 (about the same speed and armor). Weapon installs are unchanged.
  - Selling gives back half of what the steps cost. (The old rule paid a share of the plane's price per stage, which with cheap steps would have let you upgrade, sell and make a profit.) Upgrades still raise the vehicle's power for raids.
- **Measured in the headless simulation:**
  - What a mission gets: a stock F-16 starts with normal damage, 8 missiles and 500 rounds. Maxed, it takes half damage, its guns do double, fire 1.5 times as fast (12 shots against 8 or 9 in the same 0.8 seconds of held trigger, frame steps blur the exact ratio), it carries 14 missiles and 1,000 rounds, and its top speed is 1.2 times. One gun hit on the outpost: 1 stock, 1.5 at step 5, 2 at step 10.
  - Flows checked with no errors: launch from the Hangar, BRIEFING, FLY from the map and from the briefing, the flight across the map, a won mission, the town waiting for the team, sending it from each of its four buttons (a second tap while it drives does nothing), the Las Vegas assault paying its bonus when the team takes it, the plain MAP button, a car launch, all three city pages, the cleared city button, Atlantis (falls back to the mission card), buying steps, a broke player, an old save, and phone screens in landscape and portrait.
  - **Stock planes fly the same as before:** the scripted pilot flew Lake Tahoe mission 4 (Cessna) and Moab mission 3 (F-16) on round 8's build and this one. Tahoe: 39 of 39 targets and three stars on both. Moab, four runs on each build: 19 to 22 of 36 targets on round 8's and 17 to 20 on this one, the outpost down every time, about $110,000 to $140,000 a run and 58 to 88 seconds on both. The layout changes a little on every run of either build, so only the spread compares.
  - **Maxed F-16** (three runs): about 55 seconds every time (the faster engine), 18 to 22 targets, $121,000 to $145,000, and 680 to 785 of its 1,000 rounds left over. The scripted pilot dodges well, so the armor never came into it.

### Next for the map and upgrades
- **Answered by John:** upgrades stay per vehicle, and the ground team is its own step (done in its simple form).
- **Open for J and Phoenix:** what the ground team should be next: picked from your crew, driving a vehicle from the Hangar, a short fight it can lose, or a few seconds of flying cover while it goes in. Also whether taken towns can be replayed (today only patrols, once a city is cleared).
- **Prices after real play:** how many missions a step should take. These are a first guess.
- Maybe: a short sound for the capture, a dotted flight path drawn ahead of the plane, and an UPGRADES button on the launch bar.

## Round 10 (December 24), J and Phoenix: bad guys that run for their base, more kinds of bad guys, and a giant defender at every gang base
Asked for on a voice call, as a first pass:
1. **Bad guys travel away from you, toward their base,** on the ground and in the air, so they're easier to shoot, and every one has a gun facing backward that shoots at you.
2. **More variety than drones:** other airplanes and other things.
3. **Phoenix: it's a recon mission,** so you shouldn't have to destroy the base with the cannons. Each base has ground targets or planes, and a giant end boss right before the final outpost: a tank, a giant robot or a huge airplane.
4. **Room to circle back:** if you fly past the boss you have to come around and fly at it again, so the out-of-bounds should open up a little at the base.
5. **John's answers:** a bad guy that escapes costs "reward money probably", and "they defend the base when you get there, so maybe it makes it harder because you have more people there".

- **Bad guys run for their base** (plane missions only; cars and boats are unchanged):
  - Drones, jets (in pairs), the recon plane and the new helicopters and bomber fly away from you along the course toward the gang base, low and weaving. The gang convoy drives away from you on the road (it used to come at you).
  - Each one has a gun aimed back at you: a little twin gun under the drone's camera, a tail gun on the jets, the recon plane and the helicopters, a gunner's glass turret on the bomber's tail (it fires bursts of three), and a gun on the back of every gang truck, buggy and SUV that swings toward you.
  - They only fire while you're behind them, within about 450 units and inside their rear cone, once every 2 to 4.6 seconds depending on the kind. A quarter slower on the first city, and slower again for slow planes, so a Cessna isn't swamped.
  - **Enemy shots can hit now.** Before this round they never did: the headless test counted zero hits in two whole missions, because shots were aimed where the plane was and a fast plane slipped between two frames. Now a shot aims where the plane will be, the hit test covers the whole frame, and for its first two seconds a shot bends gently toward you while it's still in front of you. A hit costs 1.5 hull points on the first city, 2 in the middle and 2.5 on the hardest missions. Turrets and forts hit for at most one point more.
- **New bad guys:**
  - **Attack helicopters** (olive green, tail gun): one on the first hop of every run. From mission 5 of the first city on, two there and two more on the last hop. The depot's helicopter now takes off and runs for the base once you get close.
  - **The gang bomber** (gray, four engines, twin tail, a gunner on the tail): slow, big and worth $6,000, on the middle hop of every run, and on the last hop too from the second city on.
  - **Armed gang trucks, buggies and SUVs,** and at each base two **parked gang jets** ($2,500 each) and two gun turrets.
- **Getting away costs reward money, and the base gets more guards** (John's answers):
  - A bad guy that reaches its base, or that you fly past without knocking out, gets away: you lose what it would have paid for shooting it (a drone $500, a truck $1,500, the bomber $6,000), and a red line in the feed says so ("TRUCK GOT AWAY, -$1,500, it went to guard its base").
  - Every one that got away is waiting at the base when you get there, as a guard: flyers circle the base and trucks park, and all of them shoot at you. At most six at once, and all the guards together fire at most one shot every 0.7 seconds.
  - The results screen has a new line, "Got away to their base", with the count and the money lost. It never takes more than half of what the flight earned.
- **The gang base and its giant defender (the recon win):**
  - Every plane mission now ends at a gang base: the outpost, two parked jets, two gun turrets and a giant defender. The outpost isn't a target any more. Knock out the defender ($25,000), then fly over the outpost to scout it (within about 260 units, or on its own 25 seconds after the defender goes down): OUTPOST SCOUTED!, a camera flash and a $5,000 scouting bonus.
  - **Three defenders, taking turns mission by mission:** the **Titan Tank** (patrols back and forth, its turret tracks you, a twin main gun and anti-air guns), the **Mega Robot** (a giant walking robot that turns to face you, arm guns and a head cannon) and the **Sky Fortress** (a giant bomber circling the base with turrets all over). The assault missions on a gang city always get the Sky Fortress, and so does a base with no dry ground for a tank or robot.
  - Its name and armor bar sit at the top of the screen, with the seconds left in the last 30. It smokes under two thirds, burns under one third and fires faster under half. It goes down in a long chain of blasts (the robot topples) and its wreck keeps burning.
  - **Its armor fits the plane:** about six seconds of every round hitting, or 22 percent of the plane's ammo if that's less, doubled for the heavy weapons (rockets and the railgun), plus 10 percent for each step of difficulty. A missile knocks off 8 percent.
  - **Room to come around:** the fight happens in a circle around the base, 900 to 1,400 units across depending on the plane's speed (about six seconds of flying). Fly past the defender and the plane keeps going straight for a moment, then COME AROUND! In Starfighter mode (the default) the plane swings back around on its own for another pass. Past the edge of the circle: BACK TO THE BASE!
  - Over the base the plane holds a safe height over the hills, trees and rock pillars, and dips to attack height when the defender is in front of it. In Starfighter mode your rounds also bend toward the defender from further off its line (it's huge).
  - **Supply drop:** when the fight starts, a crate that fills your ammo and one that fills your missiles, if you're short on either. If you run completely dry with the defender still up, another drop every 10 seconds, so the fight can always be won.
  - You can't ram the defender: it hurts and bounces you up and away, but it can't knock you out.
  - **If you lose:** after 90 seconds (up to about two and a half minutes for slow planes), or if you fly far out of the circle, THE DEFENDER HELD THE BASE. The flight still pays, but the town isn't scouted, the ground team can't go in, and the mission card says "The defender at Green River held the base: fly mission 1 again to beat it."
- **Words:** the tower briefing, the mission card, the town card and map sheet ("Outpost scouted"), the objective line ("Knock out the Titan Tank guarding the base at Green River (80% left)", then "Fly over the outpost to scout it") and the results screen all match the recon win now. The ground team step from round 9 is unchanged: it goes in once the outpost is scouted. A full refill from a supply drop says MISSILES FULL instead of BONUS MISSILES.
- **Measured in the headless simulation** (the game's own autopilot flying, firing whenever something is ahead, Starfighter mode):
  - 22 full missions on three random seeds: every one beat the defender and scouted the outpost, with no page errors.
  - First city (16 runs: F-16, Cessna, L-39, hover jet, airship, rocket plane, the F-16 with rockets, beam and railgun, and a Cessna on Lake Tahoe): 76 to 100 percent hull left, defender fights of 7 to 31 seconds.
  - Second city (2 runs): 62 and 80 percent hull left, fights of 23 and 32 seconds. Third city (4 runs): 31 to 68 percent hull left, fights of 23 to 36 seconds.
  - Enemy hits per run: 7 to 25, the most on the hardest missions. Got away: 0 to 8 per run, costing $0 to $19,700.
  - The other endings: the defender holding the base when time runs out, flying out of the fight area, and the outpost scouting itself 25 seconds after the defender goes down. Each gives the right banner, results text and map state, with no errors.
  - Cars and boats: a Mustang and a tank on Moab, and the speedboat on Lake Tahoe (old and new builds side by side), drove for two minutes with no errors and none of the new behavior.
  - Close-up renders of every new model checked: the drone's guns, jets, recon plane, helicopter, bomber, the armed trucks and the three defenders.

### Next for bad guys and bosses
- **Open for J and Phoenix:** should getting away cost more than money (John said "reward money probably", so that's all it does now)? Should the defender fit the town (a tank in the desert, the Sky Fortress over the lake) instead of taking turns? Should a lost defender fight cost anything beyond flying the mission again? Car and boat missions still play the old way (bad guys come at you): should they run too?
- **Tuning after real play:** the damage, the armor and the 90-second clock are tuned against the autopilot, which flies better than a kid on a phone. The dials are in one place (REAR_, BOSS_ and DEF_ near the top of the bad guys' code).
- Rough edges: in the other flying modes the come-around is all yours (the game only warns). The defenders are built from simple blocks like the rest of the game, and the guards don't dodge.
- Maybe: a short camera swing to the defender when the fight starts, its own sounds, and a ground-team mission that uses the scouting photos.

## Round 11 (December 29), J and Phoenix: going inside the enemy base after a won raid
Asked for on a voice call, Fallout Shelter style: after you win the raid on an enemy base's outside, you go into that base. Every room has bad guys. Tap a room to send your troops there, and clearing a room drops prize money. Clear every room, and the last one is the commander's office with the toughest boss ("the best bad guy"). The first pass was approved as: three rooms plus the commander's office, the squad pulls out if it loses a room fight, and the outside raid win still counts.

- **The way in:** win a raid (Battle Ready, then ATTACK A BASE) and the result screen now has ENTER THE BASE and LATER. The outside loot, tech and squad XP are paid as before.
- **Inside the base:** a cutaway of the enemy base, drawn like your own rooms but in a darker, redder light: the Barracks, the Armory, the Med Bay and the Commander's Office, in a two by two grid.
  - Each room shows its bad guys (from that gang: the Badlands Gang has raiders, thieves, rogues and coyotes; the Clone Syndicate has clone bears, rogues and mercs; the Raider Kings have mercs, raiders, gators and black bears), the real odds (% WIN, green, gold or red) and its prize money.
  - Your squad (the three who won the raid) sits above the grid with health bars, plus tags for the firepower bonus and the loot taken from inside so far.
- **A room fight:** tap a room and the fight plays in that room: one long room in its own art, your squad walking in from the left, the bad guys on the right, tracers both ways, health bars dropping and knocked-out fighters going gray. SKIP jumps to the end. (Since "The bad guys fight back" below, every room fight is a real battle played blow by blow, not a rolled result.)
  - **The Armory:** +25 percent firepower for the rest of this base. **The Med Bay:** +50 health each, and anyone knocked out is back up. (Since the follow-up below, every room is dark until you go in, so you find out which room is which as you go.)
- **The Commander's Office:** locked (CLEAR 3 ROOMS) until the other three are clear. The boss is bigger, glows gold and wears a crown: the Gang Boss for the Badlands Gang, the Clone Commander (a clone bear) for the Clone Syndicate, the Raider King for the Raider Kings, and a Warlord at the strongest bases. One guard joins it at stronger bases (enemy power 85 and up), and two at the strongest (240 and up), where every other room also gets one more bad guy. Beating it pays the biggest prize, tech and 60 squad XP: BASE CLEARED!
- **Prize money:** the four rooms together pay three quarters of the base's loot again (Barracks 15 percent, Armory and Med Bay 10 percent each, the office 40 percent, with the same level bonus as the raid). At the Badlands Gang Outpost that's $7,400, $4,900, $4,900 and $19,600, so $36,800 on top of about $52,000 from outside.
- **Losing a room fight:** YOUR SQUAD PULLED OUT. The money from cleared rooms is kept, and the raid win still counts. (Who gets knocked out, and the rescue, are in the sections below.)
- **Coming and going:**
  - LEAVE THE BASE (under the grid, or in Battle Ready) keeps the loot so far, and the raid win still counts.
  - The squad stays inside until you finish or leave, even if you close the game. Closing the inside view gives a reminder: "Your squad is waiting inside the ... Open Battle Ready, then ATTACK A BASE, to go back in." There, GO BACK IN or LEAVE THE BASE.
  - No new raid while the squad is inside. While inside they're away from their rooms and guard posts, the same as on a raid trip.
- **Balance, measured in the real game code** (300 runs each, the starting squad of three):
  - An easy base (99 percent outside): 97 percent clear every room.
  - An even match (48 percent outside): 44 percent clear everything going room by room in order, 54 percent with the Armory first, 38 percent with the Med Bay first. About three rooms of four on average.
  - A lucky outside win against a much stronger base (29 percent outside): 4 to 16 percent clear everything, depending on the order; most clear one or two rooms and pull out with that loot.
- **Tested in the headless browser** on a desktop screen, a phone held upright and a phone sideways: ENTER THE BASE, all four rooms with the Armory and Med Bay effects, the office unlocking, a boss win, a forced loss (pulled out, two knocked out, loot kept), LATER and closing with the reminder, GO BACK IN from Battle Ready, LEAVE THE BASE with the loot, a page reload in the middle, and new raids blocked while inside. No page errors.

### Round 11 follow-up (December 29, same call): all kinds of bad guys, and dark rooms
J asked on the call: "all types of different bad guys in the raid rooms ... different guys in different rooms and different monsters in different rooms also", and "when you don't go in the room, it's the room's pitch black, so you can't see the rooms that you haven't tapped on."

- **A different kind of bad guy and a different monster in every room.** Each room gets its own kind of person (raiders, boy thieves, girl thieves or mercs, the gang's own kinds first) mixed with its own kind of monster, and no two rooms share either. The Commander's Office guard is usually the one kind of person not used in the other rooms.
  - The monsters get scarier at stronger bases: ravens, coyotes, rabid skunks and feral boars at the first camps; black bears, glow gators and clone bears join in the middle; giant grizzlies join at enemy power 200; and at the strongest bases (enemy power 240 and up) a T. rex in one room and a dragon (or the other way round) guarding the boss as its pet.
  - The fight's caption says who is in the room ("a raider and a feral boar", "the Warlord, a boy thief and a T. rex"). Big monsters stand behind the others so they don't hide them.
- **Pitch black until your squad goes in.** Rooms you haven't been in are black, labeled DARK ROOM, with only glowing eyes in the dark (one pair per bad guy, up to four; the boss's eyes are red). No room art, no odds, no prize until you go in. The three rooms are shuffled each time, so you can't learn where the Armory is. The Commander's Office keeps its name and lock, but it's dark too, with the boss's red eyes.
  - Going in: the fight starts in the dark and the lights flicker on as the squad walks in. After a win the room stays lit, with its real name and CLEARED.
  - An interior started before this update keeps its bad guys; its rooms that aren't cleared yet show dark.
- **Balance:** with the rooms hidden and shuffled, the order is luck: at an even match 43 to 51 percent clear everything (300 runs each), and a lucky win against a much stronger base clears everything about 12 percent of the time.
- Phoenix's two ideas from the same call (a knocked-out squad you pay to rescue, and gear from the boss) waited for J's OK; J approved them, see the next section.

### Phoenix's two ideas (December 29, approved by J): rescue the knocked out, and the boss's gear
J approved both: "When the squad loses a raid room fight, the knocked-out fighters lie on the ground with cartoon X eyes (unconscious, not dead), and J pays money to get them back. Rescue cost scales with the squad: a lot for very good, upgraded troops, not much for weak ones." And: "Beating the Commander's Office boss gives prize money plus extra armor, equipment or weapons."

**Knocked out and left behind**
- When the squad loses a room fight inside, about half of them go down: they fall flat on their backs with cartoon X eyes and dizzy stars, while the rest run out. The ones who went down stay behind, out cold (not hurt for good), until you pay to bring them home.
- The rule the game already had for a lost base defense holds here too: the Commander and anyone in Ninja Plate or better armor never get knocked out, so they never get left behind (Ninja Plate's own description promises this).
- **The rescue price grows with how good the fighter is:** about $400 plus 90 times their fighting power to the power 1.25, plus 15 percent of their weapon and armor's value (upgrade levels included), times 1.3 for Rare and 1.6 for Legendary, rounded to $100. It's set when they go down and stays the same until you pay. Examples: a new recruit about $1,600 to $2,000; a fighter with a Level 3 M4A1 and a Level 2 Kevlar Vest about $12,000 ($16,300 if Rare); a maxed-out Legendary with a Level 5 Gauss Rifle about $428,000 (but in Level 5 Nano armor they'd never go down).
- **Where to pay:** right on the "YOUR SQUAD PULLED OUT" card (a RESCUE button for each one, or LATER), any time after in Battle Ready, ATTACK A BASE (a Left behind list at the top), and on their crew card (tag LEFT BEHIND). The crew list says "Left behind at the (base)". Rescued fighters come home and need a short rest, like anyone knocked out (faster with a Med Bay).
- While they're left behind they don't work, guard or go on raids, and it survives a reload. Not enough money: the button says how much more you need.
- **There's no free way back:** a fighter stays left behind until you pay. Flights always earn money, so it's never stuck for good, but J may want them to wake up and walk home on their own after a long while. Not built; say if wanted.
- Odds check (300 runs each, starting squad): at an even match about 1.2 fighters get left behind per run, and the average rescue bill is about $3,800 against $56,000 to $89,000 of loot from inside. Against a much stronger base it's about 1.7 left behind and $5,600.

**The boss's gear**
- Beating the Commander's Office boss pays the prize money and the boss's own gear: a weapon (about 45 percent of the time), armor (35 percent) or an outfit (20 percent, the "equipment"). Stronger bases drop better gear: the two best items that cost up to $500 times the base's enemy power.
  - First camps (power 18): a Katana or an M17 Pistol, a Kevlar or Padded Vest, a Lab Coat or Flight Jacket.
  - Power 40 to 85: an M24 Sniper Rifle, Katana or M4A1 Carbine, Ninja Plate or a Kevlar Vest, Tactical Gear or a Flight Jacket.
  - Power 160 to 240: an M249 SAW or Directed-Energy Rifle, Power Armor or Ninja Plate, Tactical Gear or the Billionaire Suit.
  - The Warlord Citadel (320): a Directed-Energy Rifle or Plasma Projector, Power Armor or a Nano Suit, Tactical Gear or the Billionaire Suit.
- It goes to the squad member it helps most, who puts it on right away; their old weapon or armor goes on the Armory rack, or sells for its trade-in value (half price, more if it was upgraded) if there's no Armory or the rack is full. An old outfit is just swapped out, like in the store. If nobody in the squad needs it, it goes on the rack, or sells. The BASE CLEARED card shows the gear's picture, what it does and who got it.
- Boss gear skips the store's level and tech requirements: it's a prize.

### Pet pictures (December 29): not in yet
- J asked whether the ChatGPT pet pictures made it in. They haven't: the pet store still shows emoji, with "Placeholder pictures for now".
- The pictures are in Drive (BASED Art, Pets), but they were saved as ChatGPT web pages, not image files. Each page only links to the picture on chatgpt.com, which this cloud session's network can't reach, so the game can't use them yet.
- What's there (ten pictures in twelve files): five German Shepherds (two alert, a futuristic K9, a cyberpunk armored one, and a cyber knight saved as "Commanders dog fully upgraded"), two golden retrievers (a snarling "wild golden" and a golden werewolf saved as "Mutant golden"), and three tabby cats (fierce, futuristic, futuristic knight). No fox, hawk, wolf, crow or dragon.
- J's plan once the pictures are in: the Guard Dog and Base Cat get real pictures (the armored ones on their armor levels, the cyber knight dog as the Commander's Dog), and the pets without a picture (Clever Fox, Scout Hawk, Dire Wolf, Base Crow, Juvenile Dragon) leave the store until they get one, easy to add back. Anyone who already owns one keeps it. The snarling golden and the golden werewolf could fight as monsters in the base rooms.
- To unblock: re-save each picture as an image file in the same Drive folder (the download arrow on the picture in ChatGPT, or press and hold it on a phone and save it), or let this session reach chatgpt.com to pull them from the saved links.

### The bad guys fight back (December 29, J)
J watched the room fights and asked: "can you get attacked by the bad guys when you enter the base? that is what should happen", and "the whole point is that each room including the commander room they attack you so that it is more even."

- **Every room fight is a real two-sided battle now, the Commander's Office too.** Before, the result was rolled when you tapped and the fight was a show. Now the game works out an actual battle, hit by hit, when your squad goes in, and plays exactly that battle.
- **The bad guys strike first.** The moment the squad walks in, the monsters charge across the room and the armed bad guys step out of the dark and open fire, before your squad gets a shot off.
  - Monsters run up to whoever is in front and bite and claw (three red slashes on whoever got hit). The T. rex stomps and shakes the whole room. The dragon stops short and breathes a stream of fire. Raven and coyote are quick; bears and gators lumber.
  - Raiders, thieves, mercs and the bosses with guns shoot red tracers at anyone in your squad. The Clone Commander is a giant clone bear, so it charges across the room at your squad.
  - Every hit shows: whoever is hit flashes (red on your squad, white on a bad guy) and shakes, a damage number pops up (red for hits on your squad), and the health bar drops by exactly that much.
- **Your squad's line:** the strongest fighter leads, in front where the monsters hit first, but anyone under 30 health drops to the back. Your squad shoots the closest bad guy.
- **How a fight ends:** your squad wins when every bad guy is down. It pulls out once half of it is down (two of three). The Commander and anyone in Ninja Plate or better never get knocked out: at the end of their health they're dazed (dizzy stars) and out of that fight, and walk out with the rest. In a very long standoff, whoever has more fight left takes the room; if that's your squad, the last bad guys turn and run.
- **What decides it:** your squad's power against the room's strength, how hurt your squad already is (health still carries from room to room), and some luck. Every bad guy you take down or wear down makes the room hit back softer.
- **The win chance on a room** is now that same battle run 120 times with your squad as it is right now, so it's the real chance. It's worked out the same way every time you look (it doesn't wobble), and takes about 10 to 30 thousandths of a second for the whole map on a computer.
- **Balance kept from before** (tuned with 250 to 300 runs per setting in the real game code, starting squad of three):
  - A fresh squad's chance in one room: 15 to 18 percent at seven tenths of the room's strength, 49 to 53 percent at even strength, 77 to 82 percent at 1.3 times, 88 to 93 percent at 1.5 times, 98 to 99 percent at double (the old rolled odds were 23, 50, 77, 88 and 98).
  - Health lost by the squad (three fighters, 300 in all) in a won room: about 95 to 110 at 1.5 times the room's strength, 65 to 80 at double, 45 to 60 at triple (before: 93, 67 and 47).
  - Whole raids: at an even match (48 percent outside) 39 to 50 percent clear every room depending on the order (before 41 to 45), with $53,000 to $91,000 of loot from inside (before $56,000 to $89,000). A lucky win against a much stronger base (29 percent outside): 18 percent clear everything (before 10). About 0.6 to 0.9 fighters left behind per run (before about 1.2), since the Commander gets dazed instead.
  - Damage numbers grow with how far your squad outclasses a room: an easy room melts in one volley of big numbers, and a room that's too strong for you shows your squad doing 1s and 2s.
- **Tested in the headless browser** on a desktop and a phone screen: easy and even rooms, the dragon and T. rex rooms at the Warlord Citadel, the Clone Commander charging, wins, losses (left behind with X eyes, the Commander dazed and walking out), the standoff with the last bad guy running off, SKIP part way, a reload, the rescue flow, the boss gear, and the full flows from before. No page errors.
- The dials are in one place (IN_DS, IN_DF, IN_H, IN_G, IN_LUCK and IN_MCN, right after the room list), with the test scripts that tuned them.

### Next for the base interior
- **Open for J and Phoenix:** should you pick a different team for inside, or swap someone hurt out? More rooms at bigger bases (a vault, a hangar with a vehicle to steal, a cell with a prisoner to free as a recruit)? Should a loss inside cost more than getting knocked out? Should you control the fight (tap bad guys to target them) instead of watching it play out?
- **Tuning after real play:** the dials are in one place (IN_ROOMS, IN_BOSS, IN_FIRE and IN_HEAL, right after the raid code, and the battle's own dials after the room list).
- Rough edges: you watch the battle rather than steer it (no picking targets yet). Katana fighters "shoot" a tracer like everyone else instead of running in to slash. The squad can stay inside forever, so a forgetful player runs the base without their best three until they go back.

### Still to come
- Story missions per location (a short story, a cutscene, a boss), an automated takeoff in the intro, and a look-around in the cockpit during the briefing.
- Recorded voice lines and music (the sound effects are code-made for now).
- More obstacles from the roster (comms towers, power cables) placed along the courses.
