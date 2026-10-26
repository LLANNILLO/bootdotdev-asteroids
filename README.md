# Asteroids

A classic Asteroids clone written in Python with [pygame](https://www.pygame.org/), built while
following the [boot.dev](https://www.boot.dev/) "Build Asteroids" course.

You pilot a triangular ship in the middle of the screen, asteroids drift in from the edges, and
you shoot them apart before one of them hits you.

## Features

- **Ship movement**: move forward/backward and rotate with `WASD`.
- **Shooting**: fire shots with `Space`, limited by a cooldown.
- **Asteroid field**: asteroids of three sizes spawn on a timer from random screen edges.
- **Splitting**: a shot asteroid splits into two smaller, faster ones until it reaches the
  minimum size.
- **Game over**: colliding with an asteroid ends the game.
- **Logging**: the first seconds of each run are recorded to `game_state.jsonl` (state
  snapshots) and `game_events.jsonl` (events such as `asteroid_hit` or `player_hit`).

## Controls

| Key     | Action          |
| ------- | --------------- |
| `W`     | Move forward    |
| `S`     | Move backward   |
| `A`     | Rotate left     |
| `D`     | Rotate right    |
| `Space` | Shoot           |

## Requirements

- Python 3.14+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip

## Getting started

```bash
uv sync
uv run main.py
```

Without uv:

```bash
python -m venv .venv
source .venv/bin/activate
pip install pygame==2.6.1
python main.py
```

## Project structure

| File               | Responsibility                                                       |
| ------------------ | -------------------------------------------------------------------- |
| `main.py`          | Game loop: sprite groups, update/draw cycle, collision handling      |
| `circleshape.py`   | `CircleShape` base sprite with position, velocity, radius, collision |
| `player.py`        | `Player` ship: movement, rotation, shooting with cooldown            |
| `asteroid.py`      | `Asteroid`: movement and splitting                                   |
| `asteroidfield.py` | `AsteroidField`: spawns asteroids at screen edges on a timer         |
| `shot.py`          | `Shot`: straight-line projectile                                     |
| `constants.py`     | All tunable values (screen size, speeds, radii, cooldowns)           |
| `logger.py`        | JSONL logging of game state and events                               |

Gameplay tuning lives in `constants.py`: change values there instead of hardcoding them in
classes.

## Roadmap

[`docs/ENHANCEMENTS.md`](docs/ENHANCEMENTS.md) continues the course with lessons written in the
same assignment format, organized by chapter:

- **CH5: Game Feel**
- **CH6: Survival Loop**
- **CH7: Arsenal**
- **CH8: Threats**

Chapters build on each other, so follow them in order.
