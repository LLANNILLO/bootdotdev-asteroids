# Beyond boot.dev: Asteroids Enhancements

This is the continuation of the boot.dev "Build Asteroids" course (`CH4: Asteroids`, L1-L7),
written in the same lesson/assignment format so you have a real spec to build against instead
of guessing requirements as you go.

Base state assumed for every lesson below (verify before starting each chapter — if you've
already implemented a later lesson, some assumptions may no longer hold):

- `CircleShape` (`circleshape.py`): base sprite, has `position`, `velocity`, `radius`, `collides_with`.
- `Player` (`player.py`): circle hitbox, WASD movement (direct position set, no acceleration),
  `shoot()` with cooldown via `PLAYER_SHOOT_COOLDOWN_SECONDS`.
- `Asteroid` (`asteroid.py`): drawn as a perfect circle, `split()` kills self and spawns two
  children unless `radius <= ASTEROID_MIN_RADIUS`.
- `AsteroidField` (`asteroidfield.py`): spawns asteroids at screen edges on a timer.
- `Shot` (`shot.py`): circle bullet, straight-line velocity.
- `main.py`: owns the sprite groups (`updatable`, `drawable`, `asteroids`, `shots`) and the
  collision loop; on player-asteroid collision it currently does `print("Game Over!")` +
  `sys.exit()`.
- `constants.py`: all tunable values live here, `SCREAMING_SNAKE_CASE`.

Order of chapters matters — later ones assume earlier ones exist (e.g. bosses assume a health
system exists). You don't have to do every lesson, but do them in chapter order.

---

## CH5: Game Feel

Small mechanical changes that make the game *feel* right before you add more systems on top of it.

### L1: Screen Wrap

Right now nothing stops the player or asteroids from flying off into `(-∞, ∞)` — asteroids just
drift away unseen and the player can fly off-screen forever. Classic Asteroids wraps everything
back around the opposite edge.

**Assignment**

- [ ] Add a `wrap_position()` method to `CircleShape` in `circleshape.py`. It should check
      `self.position.x` and `self.position.y` against `SCREEN_WIDTH`/`SCREEN_HEIGHT`, offset by
      `self.radius` so objects fully disappear before reappearing on the opposite edge, and wrap
      using modulo arithmetic (not a hard teleport check — modulo handles objects moving fast
      enough to skip past the edge in one frame).
- [ ] Call `self.wrap_position()` at the end of `update()` in `Player` and `Asteroid`.
- [ ] Decide what `Shot` should do. Wrapping bullets is technically consistent but can produce
      surprising hits from off-screen. Recommended: give `Shot` its own `update()` behavior that
      calls `self.kill()` once it's fully off-screen (check position against screen bounds ±
      radius) instead of wrapping. Either is defensible — pick one and be consistent.
- [ ] Run the game, fly to every edge, confirm the player and asteroids reappear on the opposite
      side without visual popping.

### L2: Acceleration for Player Movement

`Player.move()` currently sets position directly: `self.position += forward * PLAYER_SPEED * dt`.
There's no inertia — the ship stops the instant you release W. Real thrust-based movement uses
the `velocity` field `CircleShape` already gives you (currently unused by `Player`), with
acceleration on input and friction/drag when idle.

**Assignment**

- [ ] Add three constants: `PLAYER_ACCELERATION` (e.g. `300`), `PLAYER_FRICTION` (e.g. `0.98`,
      a per-second velocity multiplier — not a flat subtraction, or deceleration will feel wrong
      at different speeds), `PLAYER_MAX_SPEED` (e.g. `400`).
- [ ] Rewrite `Player.move(dt)` to add to `self.velocity` instead of `self.position`:
      `self.velocity += forward * PLAYER_ACCELERATION * dt`, then clamp its length to
      `PLAYER_MAX_SPEED` (`pygame.Vector2` has no built-in clamp — check
      `if self.velocity.length() > PLAYER_MAX_SPEED` and rescale).
- [ ] In `Player.update(dt)`, apply friction every frame regardless of input:
      `self.velocity *= PLAYER_FRICTION ** dt` (exponent by `dt`, not a flat multiply, so the
      decay rate is frame-rate independent), then `self.position += self.velocity * dt`.
- [ ] Remove the direct `self.position +=` line from the old `move()` — position updates should
      happen once per frame from velocity, not from both places.
- [ ] Test: tap W and release — you should keep drifting and gradually slow down instead of
      stopping instantly.

### L3: Asteroid Explosion Effect

Asteroids currently `kill()` silently — no feedback when one is destroyed for good (i.e. `split()`
is called and `self.radius <= ASTEROID_MIN_RADIUS`).

**Assignment**

- [ ] Create `explosion.py` with an `Explosion` class. It doesn't need to inherit from
      `CircleShape` since it never collides with anything — just needs `position`, a `timer`
      (lifetime in seconds), and enough particle data to draw an expanding/fading burst (a simple
      version: a handful of `pygame.Vector2` particles with random outward velocities, drawn as
      shrinking or fading dots; a cheaper version: a single circle whose radius grows and whose
      color fades to black over the lifetime).
- [ ] Give it `draw(screen)` and `update(dt)` like every other entity, and call `self.kill()` once
      `self.timer` reaches zero.
- [ ] Add an `explosions` group in `main.py`, set `Explosion.containers = (updatable, drawable)`.
- [ ] Spawn an `Explosion(asteroid.position.x, asteroid.position.y)` at the point in
      `Asteroid.split()` where `radius <= ASTEROID_MIN_RADIUS` (the true-destruction case).
      Optional: spawn a smaller one on every split too, for hit feedback even when the asteroid
      survives as two children.

### L4: Background Image

**Assignment**

- [ ] Create an `assets/` folder in the project root, drop a background image in it (e.g.
      `assets/background.png`).
- [ ] In `main.py`, load it once **before** the game loop with
      `background = pygame.image.load("assets/background.png").convert()` — `.convert()` matters,
      it matches the surface's pixel format to the display so `blit` doesn't re-convert every
      frame.
- [ ] Scale it to screen size once: `pygame.transform.scale(background, (SCREEN_WIDTH, SCREEN_HEIGHT))`.
- [ ] Replace `screen.fill("black")` with `screen.blit(background, (0, 0))` in the render section
      of the loop.

---

## CH6: Survival Loop

The systems that turn "fly around and shoot circles" into an actual game with stakes.

### L1: Triangular Player Hit Box

The player is drawn as a triangle (`Player.triangle()` already exists) but collides as a circle,
inherited from `CircleShape.collides_with`. This is the biggest silent bug risk in this chapter,
read carefully.

**Assignment**

- [ ] In `Player`, add a method `collides_with_circle(self, other: CircleShape) -> bool` that
      checks a **circle-vs-triangle** intersection using the three points from `self.triangle()`:
      for each edge of the triangle, find the closest point on that segment to `other.position`
      (standard point-to-segment projection, clamped to `[0, 1]`), and if the distance from
      `other.position` to any of those closest points is less than `other.radius`, it's a hit.
      Also check if `other.position` is inside the triangle outright (fast barycentric or
      sign-of-cross-product test across the three edges), for the case where the asteroid's
      center has already passed inside the hull.
- [ ] **Critical detail**: in `main.py` the collision check is currently
      `asteroid.collides_with(player)`. That calls `CircleShape.collides_with` — a plain
      circle-circle check — because Python dispatches on the object the method is called *on*,
      and `asteroid` is a `CircleShape`, not a `Player`. Overriding a method on `Player` does
      nothing if you keep calling it from the asteroid's side. Change the call site to
      `player.collides_with_circle(asteroid)` instead.
- [ ] Test at the triangle's corners and along its edges specifically — a bounding-circle-only
      test will pass even where the real hitbox misses, so eyeball the tip and the two back
      corners against a slow-moving asteroid.

### L2: Lumpy Asteroids

Asteroids currently draw as a perfect `pygame.draw.circle`. Real asteroids are irregular polygons.

**Assignment**

- [ ] In `Asteroid.__init__`, generate a fixed set of vertices once (store them on the instance,
      don't regenerate every frame — the shape must stay stable while the asteroid moves and
      rotates): pick a vertex count (e.g. 8-12), and for each, a random radius multiplier
      (e.g. `random.uniform(0.8, 1.2)`) at an evenly spaced angle around the circle.
- [ ] Change `draw()` to build a point list: for each stored `(angle, multiplier)` pair, compute
      `self.position + pygame.Vector2(0, 1).rotate(angle) * self.radius * multiplier`, and draw
      with `pygame.draw.polygon(screen, "white", points, LINE_WIDTH)` instead of `draw.circle`.
- [ ] **Deliberate tradeoff, know it going in**: keep collision using `self.radius` as a plain
      bounding circle. The lumps will occasionally stick out past the collision circle or dip
      inside it — that's the same simplification classic Asteroids makes, and matching the hitbox
      to the exact lumpy polygon is a lot of geometry for a visual-only feature. If you later want
      exact lumpy collision, that's a natural extension of the polygon math from L5.
- [ ] Optional: split children should each get their own freshly generated lump pattern, not
      inherit the parent's — otherwise every fragment of the same asteroid looks identical.

### L3: Multiple Lives and Respawning

Right now any player-asteroid collision ends the process with `sys.exit()`.

**Assignment**

- [ ] Add `PLAYER_STARTING_LIVES` (e.g. `3`) and `PLAYER_INVULNERABILITY_SECONDS` (e.g. `2.0`)
      to `constants.py`.
- [ ] Add `lives` and `invulnerable_timer` fields to `Player.__init__`.
- [ ] In `Player.update(dt)`, count `invulnerable_timer` down like `shoot_timer` already is.
- [ ] In `main.py`'s collision loop, guard the player-hit branch with
      `if player.invulnerable_timer <= 0`. On a real hit: decrement `player.lives`; if `lives > 0`,
      reset `player.position` to screen center, zero out `player.velocity` and `player.rotation`,
      and set `invulnerable_timer = PLAYER_INVULNERABILITY_SECONDS`. Only call `sys.exit()` when
      `lives` reaches `0`.
- [ ] Give the player visual feedback while invulnerable — cheapest option: skip every other
      frame's draw call (a blink) while `invulnerable_timer > 0`.
- [ ] Test dying twice in a row without touching keys — confirm you don't lose a life to the same
      asteroid instantly after respawning.

### L4: Scoring System

**Assignment**

- [ ] Add a `SCORE_PER_HIT` constant, or better, a dict/function mapping asteroid `radius` (kind)
      to points — smaller, harder-to-hit asteroids should be worth more.
- [ ] Track score somewhere with a clear owner — either a field on `Player` or a plain variable
      in `main()`'s scope (simplest, since `main.py` already owns the collision loop that's the
      only place score changes).
- [ ] Increment it in `main.py` at the same point you already detect
      `asteroid.collides_with(shot)` (or `shot.collides_with(asteroid)` — whichever direction you
      standardized on).
- [ ] Call `pygame.font.init()` once near the top of `main()`, before the loop, and create a
      `pygame.font.Font(None, 36)` once — **not** inside the loop, constructing a `Font` every
      frame is a measurable, pointless cost.
- [ ] Each frame, render the score to a surface with `font.render(f"Score: {score}", True, "white")`
      and `screen.blit()` it in a fixed corner, after the background fill/blit and before
      `pygame.display.flip()`.

---

## CH7: Arsenal

Everything here hangs off `Player.shoot()` and the `Shot` class, plus a new pickup pattern shared
by two lessons.

### L1: Different Weapon Types

**Assignment**

- [ ] Decide on a small, fixed set of weapon types (e.g. `BASIC`, `SPREAD`, `RAPID`) — represent
      them with a `enum.Enum` in a new `weapon.py`, not magic strings.
- [ ] For each type, define its own shot count, spread angle, cooldown, and shot speed — either
      as a dict keyed by the enum, or a small dataclass per weapon type. Reuse
      `PLAYER_SHOOT_SPEED`/`PLAYER_SHOOT_COOLDOWN_SECONDS` as the `BASIC` defaults so you don't
      duplicate the existing values.
- [ ] Give `Player` a `current_weapon` field (default `BASIC`).
- [ ] Rewrite `Player.shoot()` to branch on `current_weapon`: for `SPREAD`, spawn N shots with
      velocity vectors rotated by evenly spaced offsets around `self.rotation` instead of one
      straight shot; for `RAPID`, just use a much shorter cooldown constant.
- [ ] Wire a key (e.g. `pygame.K_TAB`) to cycle `current_weapon` to the next enum value, so you
      can test all of them without building the pickup system yet (that comes with L10/L11's
      pattern, if you choose to make weapon switches pickup-based instead of free).

### L2: Shield Power-up

This introduces a generic pickup pattern you'll reuse for L11.

**Assignment**

- [ ] Create `powerup.py` with a `PowerUp` base class (`CircleShape` subclass — it needs a
      position and radius to detect pickup via the existing `collides_with`). Give it a
      `kind` field (e.g. another small `enum.Enum`: `SHIELD`, `SPEED`).
- [ ] Spawn `PowerUp`s periodically at random on-screen positions — mirror the timer pattern
      already in `AsteroidField.update()`, either as a new `PowerUpField` class or logic folded
      into the existing spawner.
- [ ] Add `powerups` group and `PowerUp.containers` in `main.py`.
- [ ] In the collision loop, check `player.collides_with(powerup)` (plain circle check is fine
      here, no triangle precision needed for pickups) — on pickup, `powerup.kill()` and dispatch
      on `powerup.kind`.
- [ ] For `SHIELD`: add `shield_timer` to `Player`, set it to `PLAYER_SHIELD_DURATION_SECONDS` on
      pickup. In the asteroid-collision check, treat `shield_timer > 0` the same way you treat
      `invulnerable_timer > 0` from L7 — no hit registers. Draw a visible ring around the player
      (`pygame.draw.circle` outline at `self.radius + margin`) while active so the player can see
      the shield is up.

### L3: Speed Power-up

**Assignment**

- [ ] Add `SPEED` to the `PowerUp` kind enum from L10 and a `PLAYER_SPEED_BOOST_MULTIPLIER` +
      `PLAYER_SPEED_BOOST_DURATION_SECONDS` constant.
- [ ] Add a `speed_boost_timer` field to `Player`. On pickup, set it to the duration constant.
- [ ] In `Player.update(dt)`, count it down, and while it's active, multiply the acceleration (or
      max speed, pick one and be consistent) from L2 by `PLAYER_SPEED_BOOST_MULTIPLIER` when
      applying thrust.
- [ ] Give it a visual tell too (e.g. a particle trail or a color tint on the ship) — an active
      power-up with no feedback is easy to miss and feels like nothing happened.

### L4: Droppable Bombs

**Assignment**

- [ ] Add a `bomb.py` with a `Bomb` class (`CircleShape` subclass) with a `fuse_timer` counting
      down from `BOMB_FUSE_SECONDS`.
- [ ] Bind a key (e.g. `pygame.K_b`) in `Player.update` to drop a `Bomb` at `self.position` with
      zero velocity (or a small velocity in the facing direction, if you want it thrown instead
      of dropped) — give it its own cooldown constant so it can't be spammed, same pattern as
      `shoot_timer`.
- [ ] In `Bomb.update(dt)`, count `fuse_timer` down; at zero, don't just `kill()` — this is the
      trigger for the explosion, so `main.py`'s loop needs to detect "this bomb just expired" and
      react, or (cleaner) give `Bomb` an `exploded` flag it flips instead of self-killing, and let
      `main.py` check that flag once per frame.
- [ ] On explosion: iterate the `asteroids` group, and for every asteroid where
      `asteroid.position.distance_to(bomb.position) < BOMB_RADIUS`, call `asteroid.split()`
      directly (bypassing the shot-collision path entirely). Reuse the `Explosion` effect from
      L3, scaled up, so the blast radius is visually obvious.

---

## CH8: Threats

Both lessons here need a health/HP concept that nothing in the codebase has yet — everything so
far dies in exactly one hit. Add that first.

### L1: Enemy Ships That Shoot Back

**Assignment**

- [ ] Create `enemy.py` with an `Enemy` class (`CircleShape` subclass) with its own `radius`,
      `speed`, and `shoot_cooldown` constants (add `ENEMY_*` entries to `constants.py`).
- [ ] Give it simple AI in `update(dt)`: compute a vector toward the player
      (`(player.position - self.position).normalize()`) and move along it, optionally offset by a
      slowly changing angle so it doesn't move in a dead-straight line.
- [ ] Give it its own `shoot()` using the same `Shot` class, velocity aimed at the player's
      current position, on its own cooldown timer.
- [ ] **Enemy shots must not share the `shots` group your player's `Shot` uses**, or you can't
      tell friendly fire from enemy fire. Add a second group (`enemy_shots`) and either a second
      `Shot`-like class or a `source` field on `Shot` you branch on in the collision loop.
- [ ] Extend `main.py`'s collision loop: player shots vs. `Enemy` (kills or damages it — see the
      health-system note above), enemy shots vs. `Player` (should respect `invulnerable_timer`
      and `shield_timer` exactly like asteroid collisions do), and decide whether `Enemy` collides
      with `Asteroid` at all (classic games often let enemies get caught in asteroid fields too).
- [ ] Spawn `Enemy`s with a timer-based spawner mirroring `AsteroidField`, gated by score or
      elapsed time so they don't show up in the first five seconds of a fresh game.

### L2: Bosses

**Assignment**

- [ ] Add a `health` field to whatever entities need to survive more than one hit — at minimum
      `Enemy` from L13 and the new `Boss`. Change the shot-collision logic to decrement `health`
      and only `kill()` when it reaches zero, instead of dying on any hit.
- [ ] Create `boss.py` with a `Boss` class (large `radius`, high `health` constant). Give it a
      simple phase state machine — a `phase` field and a `phase_timer`, cycling through a fixed
      list of attack patterns (e.g. `CHASE`, `SPREAD_SHOT`, `CHARGE`) on a timer, each phase
      changing its movement and firing behavior in `update(dt)`.
- [ ] Telegraph phase transitions (a color flash, a brief pause before `CHARGE`) — a boss whose
      attacks are unreadable isn't difficult, it's unfair, and that's a design bug, not a
      difficulty setting.
- [ ] Gate spawning behind a real milestone — a score threshold or a wave counter — not a fixed
      timer, so the player has had time to pick up power-ups and get a feel for enemies first.
- [ ] On death, spawn a guaranteed `PowerUp` (or several) and a large `Explosion`, and treat this
      as a natural point to hook a "you win" or "next wave" state if you want the game to have an
      actual end condition.

---

## Notes for future you

- Every new drawable/updatable entity follows the same three-step pattern established by
  `Asteroid`/`Shot`: define the class inheriting from `CircleShape`, give it `draw()`/`update()`
  overrides, and wire its `containers` tuple in `main.py`. Don't reinvent this per feature.
- Every "timer counts down, does something at zero" field (`shoot_timer`, `invulnerable_timer`,
  `shield_timer`, `fuse_timer`, `phase_timer`...) follows the same shape too — if you're writing
  the fourth one, it's worth asking whether a small `Timer` helper class pays for itself yet.
- `main.py`'s collision loop is already doing double duty (game logic + render prep) and every
  chapter here adds another `for x in group_a: for y in group_b:` block to it. Watch that
  function — if it's unreadable by the end of CH7, that's the moment to extract a
  `check_collisions()` function, not before.
