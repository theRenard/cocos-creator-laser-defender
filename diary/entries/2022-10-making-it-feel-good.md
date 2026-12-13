---
title: "Making it feel good"
date: 2022-11-01
summary: "Screen shake, particles, a scrolling starfield, a retro font and a gamepad: the game starts to feel like a game."
tags: ["project"]
status: "published"
period:
  from: 2022-10-29
  to: 2022-11-01
commits:
  from: "845b044"
  to: "30a55da"
  count: 5
reconstructed: true
generated: true
---
Once things move, the fun part begins: making them feel good. Camera shake and particles come first, because an explosion without a shake is just a sticker.

The shake is delightfully dumb. While it's playing, every frame the camera gets a random offset and a tiny random rotation, and when the timer ends everything snaps back to where it started:

```ts
shake() {
  const x = math.randomRange(-this.shakeMagnitude, this.shakeMagnitude);
  const y = math.randomRange(-this.shakeMagnitude, this.shakeMagnitude);
  const rotation = math.randomRange(-this.angleMagnitude, this.angleMagnitude);
  this.node.setPosition(this.initialPosition.x + x, this.initialPosition.y + y);
  this.node.angle = rotation;
}
```

Then the starfield. A parallax background comes first, then a proper scroller. The trick is to clone the background node, stack the copy on top, and when one of them scrolls off the bottom, send it back to the top:

```ts
if (upperNodeNewPosition < this.restartYPosition) {
  this.upperNode.setPosition(new Vec3(0, this.topYPosition, 0));
  this.invertedPosition = false;
}
```

Two background nodes chasing each other forever. I'm told this is how everybody does it.

After that come the small things that make a game look finished: an 8-bit font, a score that finally works (it needed a fix, naturally), and gamepad support, which has nothing to do with the course and everything to do with me wanting to play it with a controller.
