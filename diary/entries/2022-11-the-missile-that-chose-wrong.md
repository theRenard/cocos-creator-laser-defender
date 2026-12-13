---
title: "The missile that chose wrong"
date: 2023-01-09
summary: "Homing missiles that first aim at the wrong target, a few fixes, a README with the full syllabus, and a tidy-up of names."
tags: ["project"]
status: "published"
period:
  from: 2022-11-03
  to: 2023-01-09
commits:
  from: "fb7ed10"
  to: "eb511d4"
  count: 8
cover: "assets/laser-defender-preview.png"
reconstructed: true
generated: true
---
Homing missiles are not in the course, which is exactly why I want them. The first version is short: every frame, compute the direction to a target, turn toward it with the cross product, move forward.

The only problem is the target. In the first version it's hard-wired to the player's ship, and I'm fairly sure that wasn't the plan for the missiles I fire:

```ts
acquireTarget() {
  this.target = this.node.scene.getChildByPath('Canvas/ShipBoundaries/Player');
}
```

The fix asks the enemy factory which wave is on screen and picks its first enemy. If that enemy dies, it picks another one, and it needs to slow down its turning (the rotation speed drops from 10 to 1) and speed up its flight (from 300 to 600) so that it doesn't spin in circles:

```ts
acquireTarget() {
  const wave = this.enemyFactory.getCurrentWave();
  this.target = (wave && wave.children && wave.children[0]) || null;
}
```

A couple more fixes follow, one of them for the player explosion, which broke along the way.

![The finished game: waves of enemies on a starfield, a yellow explosion, blue and red shots, a health bar and a score at the bottom.](assets/laser-defender-preview.png)

Then comes the part I like less: the README. It gets a preview image, a fixed link, a fixed typo and a long list of everything the project covers (input, boundaries, spawning, damage, particles, screen shake, parallax, audio, score, scenes, UI). It reads like a syllabus, which makes sense, because it is one.

The last change is a naming pass over the whole project: the spawner becomes a factory, and prefabs get a "Prefab" suffix. 79 files touched for names. That's the price for not naming things properly the first time.
