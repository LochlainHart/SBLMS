# SBL Made Simple mascot

Original fitness mascot adapted from the swimmer reference frames: rounded-square head, thick navy outlines,
tan skin, short squared dark hair, black shorts with turquoise side stripes, white training shoes.

## Folders

- `poses/` – full-body poses, ready to drop in: idle_confident, hold_shake_up, drinking, worried_reach,
  point_at_belly, surprised, confused, wave, curl, double_flex, exhausted.
- `parts/` – the rig: torso, shorts, head, 7 faces, upper arms, forearms, hands (fist, open, point),
  thighs, shins, shoes. `_l` is the figure's left side as you look at it, `_r` the right.
- `props/` – protein shake (3 layers: back, liquid, front), trash can and lid, 4 amino acid beads,
  protein chain, muscle fibers, magnifier ring, blood vessel, stomach, clock, dumbbell, plate rack,
  sweat drop, and a 1080 × 1920 gym background.

Every file comes as SVG (sharp at any size) and PNG (exported at 2×).

## Using the rig

`rig.json` lists, for every part, its size, its pivot point inside the file, its parent, and where it
joins its parent. Nest each part inside its parent, place its pivot on the joint, set `transform-origin`
to the pivot and rotate. The root is the centre of the hips.

Draw order, back to front: shoes, shins, thighs, torso, shorts, head, face, then for each arm hand,
forearm, upper arm. When a forearm folds across the chest, move that forearm and hand to the front.

Faces have the same size and pivot as the head, so swap them by changing the image. The three hand
shapes share a pivot too.

The shake's label band is navy so the yellow gram counter can sit on it. Scale `shake_liquid` vertically
from its bottom pivot to make the level drop.
