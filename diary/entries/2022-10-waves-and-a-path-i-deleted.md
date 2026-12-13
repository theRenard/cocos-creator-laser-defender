---
title: "Waves, and a path I deleted"
date: 2022-10-23
summary: "A course project starts with a giant drop of files, and the first thing I do is throw away the script I just wrote."
tags: ["project"]
status: "published"
period:
  from: 2022-10-23
  to: 2022-10-23
commits:
  from: "d4918bb"
  to: "8c0815f"
  count: 2
reconstructed: true
generated: true
---
This one is a clone of the Laser Defender game from a GameDev.tv course, redone in Cocos Creator instead of Unity. It starts the lazy way: 639 files arrive in one go, a scene, prefabs for the player and for paths, and all the course assets.

The first idea for moving enemies is a `Pathfinder` script. It takes a list of waypoints and chains a tween between each pair, destroying the enemy when it reaches the last one:

```ts
followPath() {
  const pathAnimation = tween(this.node);
  for (let i = 1; i < this.waypoints.length; i++) {
    pathAnimation.to(
      this.waveConfig.getDuration(),
      { position: this.waypoints[i].position },
      {
        onComplete: () => {
          if (i === this.waypoints.length - 1) {
            this.node.destroy();
          }
        },
      }
    );
  }
  pathAnimation.start();
}
```

It works, and then I delete it. The next round adds "loops" and `Pathfinder.ts` is gone: the wave configuration and the spawner take over, and the net result is about 130 fewer lines. I like this kind of progress, the one where the code gets shorter.

The idea that stays is the wave as a prefab. Later this turns into a small generator that hands out one wave after another, and starts over if looping is on:

```ts
*factory() {
  for (const wavePrefab of this.wavePrefabs) {
    yield instantiate(wavePrefab);
  }
}
```

A generator to spawn enemies. Completely unnecessary, and I'm very happy with it.
