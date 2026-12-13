# Empyrean Challenge | Glossary

- **Cluster**: All the Stellia in one game.
- **Deposit No.**: A number from 1 through 40 identifying a deposit only on its planet.
  Players use this number in orders and normally do not see the internal deposit ID.
- **Entity**: A ship (`SHP`), Open-Air Surface Colony (`OSC`), Enclosed Surface Colony (`ESC`) or Enclosed Orbital Colony (`EOC`).
  A trade station is an `EOC` dedicated to trade.
- **Home system**: A Stellium that contains a home world.
- **Home world**: The planet where a race begins.
  Each race has one home world, and no two home worlds share a Stellium.
- **ID**: A positive, increasing integer unique within an object kind for the life of the game.
  Zero means no value.
  All group types share one game-wide sequence.
  Each Stellium, Star and planet has its own ID.
  Orbits have no ID.
- **Location**: A display address consisting of the Stellium coordinates, followed where applicable by the Star letter (A–E) and the local orbit number.
  Orders use IDs and reports show both IDs and locations.
- **Nation**: One player's polity.
  Orders name a nation as `empire`, as in `empire 7`.
- **Player**: The person who submits orders for one nation.
- **Race**: The people of one home world, numbered from 1.
  A race has at most 25 nations, and its number is the suffix in population codes such as `UEM-14`.
- **Star**: A single star in a Stellium.
- **Star System**: One Star in a Stellium and all of that Star's orbits and planets.
- **Stellium** (plural **Stellia**): A group of 1–5 Stars at a single coordinate.
  This is what the original rules call a “system” or “star system.”
- **Typed ID**: An object type followed by a space and its integer ID, e.g. `planet 437`.
  [Orders](holford-agent-reference.md#2-order-language) use typed IDs except for deposits, which use `deposit` followed by the planet-local number.

**Example**: Stars A and B at `04/12/09` belong to one Stellium in the Cluster.
Orbit 4 around Star A is at `04/12/09/A4` and orbit 4 around Star B is at `04/12/09/B4`.
A report identifies a planet in orbit 4 around Star B as `Planet 437 (04/12/09/B4)`.
Both `empire 7, control, planet 437.` and `planet 437, name, "Haven".` use the same typed ID.
