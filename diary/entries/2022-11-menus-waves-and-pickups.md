---
title: "Menus, more waves and pickups"
date: 2022-11-02
summary: "Main menu, game over, music toggle, a pile of new waves and enemies, and power-ups that refill your health."
tags: ["project"]
status: "published"
period:
  from: 2022-11-01
  to: 2022-11-02
commits:
  from: "273bfde"
  to: "767ac38"
  count: 9
reconstructed: true
generated: true
---
Here the game stops being a level and becomes a game. The scene splits into a main menu, the game itself and a game over screen, the music gets a toggle, and the audio goes through a singleton. A round of "fixes" follows right away, as always when you cut one scene into three.

Then it's content time. More waves, more enemies, a bunch of new paths. I also prepare the project for GitHub (a deploy setup, a build template) and ship the built game inside the project folder, twice, which tells you something about how excited I was.

The particles are a big step: lots of new effects, including a player explosion, which makes losing a lot more dramatic. And right after that come the power-ups. The code is almost embarrassingly small: touch the pill, and if the thing you touched has health, fill it up and make the pill disappear.

```ts
onBeginContact(selfCollider: Collider2D, otherCollider: Collider2D) {
  const health = otherCollider.getComponent(Health);

  if (health != null) {
    health.fillHealth();
    setTimeout(() => {
      this.node.destroy();
    }, 0);
  }
}
```

That `setTimeout` with zero milliseconds is the kind of line you only write after the engine has complained about destroying a node in the middle of a physics callback. I won't pretend I remember the exact error.
