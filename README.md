# lenore-fps

A first-person camera that only goes where the mouse sends it feels like a tripod. One carried by a body walks, leans, lags a turn, drifts in an unsteady hand and kicks when a shot goes off, and the weapon in that hand points where the hand points, not where the screen's centre is. `lenore-fps` is that body and that hand, as small state machines stepped by elapsed time, with no engine type in them.

It is part of [Lenore](https://github.com/lenore-engine/lenore) as a genre module. The engine does not import it. It is re-exported to games that want it, and a game that does not import it never compiles it. Its siblings are `lenore-scene` and `lenore-resources`, and it is tested without a device.

---

## Stepped by time, not by frames

Every piece advances by the caller's delta, whether that is a fixed tick or a frame's elapsed time. Behaviour does not depend on which:

- **Springs are stepped exactly.** The step is the closed-form solution of the damped oscillator over the interval, not an integration of it. A weapon settles the same way at 30 updates a second as at 240, and a stiff spring cannot blow up on a long frame the way an explicit integrator does.
- **The rate of fire is the weapon's.** `Action.advance` takes elapsed nanoseconds and carries the time a shot owes into the next one, so a caller ticking at 60 Hz and one advancing per frame fire at the same cyclic rate.
- **Noise is a function, not a stream.** Hand drift and shake read a smooth curve through hashed integers, so the same moment gives the same value however often it is sampled.

---

## The pieces

| Type | What it does to the view or the weapon |
| --- | --- |
| `Walk`, `Lean` | the swing of walking: down onto each heel, side to side over the loaded foot, a roll toward it. Driven only by the body's actual speed, so it starts, stops and changes pace with no sequencing from the caller |
| `Aim` | the view arrives where the input points with a short exponential approach, rounding every turn's start and end without delaying a turn in progress |
| `Handheld`, `Shake` | the wander of an unsteady hand, and the knock of each footfall, which keeps a walk from being exactly periodic: the swing repeats and the kick on top of it does not |
| `Handling` | where the weapon is held relative to the eye: trailing the view's turn, swinging with the walk, wandering with the hand. Raising the sights brings the barrel onto the line of sight and quiets all of it |
| `Recoil` | two springs per shot, one for the view and one for the weapon in the hand. What the view does not recover by itself is returned to the caller as climb, so a string of fast shots walks upward and a single one only twitches |
| `Action` | fire control (semi, burst, auto), the chamber, the magazine and the magazines on the body, reloads |
| `Round`, `Crossing`, `Hit` | a shot as a straight line from the muzzle, charged against what it crosses |

There is no crosshair in this model. The shot leaves along the barrel, so everything that moves the weapon moves the shot, and aiming is what makes the two agree.

---

## The world stays the caller's

Ballistics does not know what the world is made of. The caller finds what the shot's line crosses, in whatever structure its world uses, and hands the crossings over as distances along the line, each tagged with a `Material`. The module walks them in order and charges each against what the round has left. A round that can afford a wall goes through with less remaining; one that cannot stops inside it.

---

## Building

Zig 0.17.1. No C dependency.

```sh
zig build test
```

As a dependency:

```sh
zig fetch --save git+https://github.com/lenore-engine/lenore-fps
```

```zig
const fps = b.dependency("lenore_fps", .{ .target = target, .optimize = optimize });
module.addImport("lenore-fps", fps.module("lenore-fps"));
```

## Licence

BSD-3-Clause; see [`LICENSE`](LICENSE).
