# Playtest and fix log

Evidence comes from the project conversation and source history. The student designer supplied the feedback below. Codex also ran automated regression checks. Those checks are identified separately from human playtests.

| Cycle | Tester observation or design feedback | One change | Before → after and verification |
|---|---|---|---|
| 1 | Student requested more branching paths. Choosing a lane did little to determine the next choice. | Restrict travel to connected nodes. | The first map connected each level to every next option. The revised map offers 58 distinct entrance-to-guardian routes in a fresh act. The agent checked legal and blocked connections. Commit 074309e. |
| 2 | Student wanted to know the dice and damage type of the upcoming enemy action. | Build the forecast from the action the enemy will resolve. | A move name alone became a forecast containing the attack bonus, damage dice, and damage type. The agent checked 36 encounter cases. Commit 1825976. |
| 3 | Student wanted player rolls to be visible in the center of combat. | Animate the player’s actual rolled faces and total in the arena. | The result had appeared immediately. Now the dice settle and combine with modifiers before control returns. The agent checked hits, misses, spells, and healing. Commit b441915. |
| 4 | Student reported that a successful Parry seemed to miss after rolling damage. | Display the riposte’s outcome at the end of the exchange. | In reproduction, an 8-damage riposte lowered enemy HP from 18 to 10, then flashed “Miss.” The fix displays “Riposte −8 HP.” The agent checked normal, missed, and lethal critical counters. Commit 2cd7965. |

## Second tester — Jalen

Jalen felt the game was too short. His feedback helped motivate the expanded branching routes and relic chests. He also found the combat UI a little clunky. One change in response was moving End Turn under the round number so the player could find the action in the same place each round. These observations were relayed by the student designer.
