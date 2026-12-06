# Engine Room

You are the chief engineer of a starship. Keep the reactor's power flowing to Shields, Weapons, Life support, Engines and Repair until the jump drive is ready.

Open `index.html` in a browser to play. No build step.

- Set each system's power from the power strip under the two views, wherever you are on the ship: each system has its own − / + buttons, or press 1–5 to pick one, Z/C to lower or raise it and R to match the load. The strip's header warns when the ship needs more than the reactor gives.
- Walk the deck (WASD/arrows, click, or click a room on the deck map): Engineering opens onto a corridor leading to Storage, the Med bay, the Bridge and Weapons. Every station can be run by hand:
- Take the helm on the Bridge to fly the ship on the external camera (W/S or mouse). During evasive maneuvers, gravity wells and asteroid fields, staying inside the course band halves the alert's engine demand and, held long enough, ends it early. Asteroids that reach the hull damage it unless shields are up.
- Treat injured crew in the Med bay. Hull hits, sustained damage, thin air and the fleet's waves injure the five crew; while one is hurt their post suffers (more engine demand, a worse auto-turret, slower hull repair, shorter warnings, or faster breaker trips). Injuries often come several at once (hull breaches, fleet waves). At a bed, stabilize (G: instant, freezes their decline for 30 s, once per patient) or treat (E: takes time, returns them to duty) before their condition runs out, or lose them for the rest of the shift.
- Take the guns in the Weapons room: the external camera becomes your sight (aim with the mouse or WASD, click or E to fire). Weapons power sets how fast the turret recharges. Each fighter or drone destroyed lowers that alert's power demand and clearing them ends it early; enemy fire damages the hull (strong shields absorb most of it) and torpedoes hit it unless shot down; from the fleet's second wave the cruiser can be destroyed to end the battle. Unmanned, the turret fires on its own, slowly and with poor aim.
- Too much power for a few seconds trips that system's breaker; reset it at the breaker panel in Engineering.
- A power bank stores the reactor's spare output (up to 8 MW, 240 MJ) and covers shortfalls (up to 12 MW). B switches it between AUTO (charge and discharge) and SAVE (charge only), so quiet stretches become preparation: fill it, save it for the fleet, then spend it.
- Pause (Space; also P, Esc or the Pause buttons) to see a situation report: threats and countdowns, power needed against output, short systems, injured crew, ship state and a suggested to-do list. Power can still be changed while paused.
- Too little power damages the ship. The reactor is tight (80 / 66 / 65 MW by difficulty), so big alerts force trade-offs; the stations are how you claw power back, and on Engineer and Chief you won't survive on power management alone.
- Fresh fuel rods and coolant are in Storage. Swap them at the reactor; the spent one is ejected and the reactor re-primes for a few seconds.
- Cadet keeps the Bridge and Med bay sealed so new players learn power, refuelling, repairs and the guns first; Engineer and Chief open the whole deck.
- Every shift is graded S to F (hull, crew kept, kills and flying, discipline, the cruiser), and your best per difficulty is kept on the start screen.
- Alerts start as unknown contacts on long-range sensors, then get identified with a countdown, so there is time to plan.
- Each shift has a shape: a calm first minute, routine alerts, a hush before an enemy fleet attacks in three waves (spotted long before it arrives), a breather, then the jump drive spool, when the engines need extra power and the drive only charges as fast as they get it.
- Alerts can damage a shield emitter, the turret or a thruster (only 65% of that system's power gets through). The part comes down the cargo lift. Carry it to the repair bay, which takes a fixed 12 MW of reactor output while it works, then send it back up the lift.

## Sound
Everything is synthesized with Web Audio. Ambient sound follows the ship: the reactor hum tracks load, vents follow life support, a buzz warns of a breaker about to trip, welding crackles in the repair bay, and the jump drive spools up over the last 45 seconds. Sonar pings mark unknown contacts, and a klaxon sounds when the hull is below 40%.

## Feedback
Kills explode with a shockwave and pop-up text (with double and triple kill streaks), the cruiser goes down in a chain of blasts and a white flash, and clearing a wave, flying a course, saving a crew member or installing a repaired part each get a big callout on the camera and a sound sting. Manual shots show hit markers or MISS.

## Screen
Split screen: the room you are in, in a 3/4 view, on the left, and an external camera of the ship on the right. The ship view shows what your power choices do: shield bubble strength, turret fire, engine flame, cabin lights, hull scorch marks, repair drones, and the threats from each bridge alert (fighters, asteroids, torpedoes, solar flares, boarding drones, gravity wells, hull breaches).
