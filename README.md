# nea-survival-game
2D top‑down survival game in Python (Pygame) featuring Reverse A*, procedural generation with Perlin noise, chunk‑based rendering, and image caching.

![Hero screenshot](docs/hero.png)


## ✨ Features
- Reverse A* pathfinding (target→source expansion to reduce re-compute)
- Chunk‑based tile renderer with culling
- Animation frame caching for sprites
- Upgrade application logic (player stats & items)


## 🎮 Quickstart
```bash
python -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt
python -m src.main
