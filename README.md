# Shapey Tower

A small pixel-art game about climbing a tower that keeps getting faster. Written in C++17 with raylib.

![Gameplay](docs/screenshots/game.png)

Download for Windows: [Releases](https://github.com/al3ksh/Shapey-Tower/releases)

## Controls

- `A` / `D` - move
- `Space` - jump, wall jump
- `Esc` - pause

Keys can be changed in the menu. Gamepad works too.

## Build

Needs CMake, a C++17 compiler and raylib 5.

```bash
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release
cmake --build build
```

## Status

Finished, no longer developed.

All rights reserved, see [LICENSE](LICENSE).
