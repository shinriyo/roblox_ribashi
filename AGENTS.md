# Ribashi (璃芭士) — Agent Guidelines

You are working on a Roblox game project named **Ribashi** (璃芭士).

## Project Stack

- **Roblox**
- **Rojo** (`default.project.json`)
- **Git**
- Local development first
- **Luau** language

## Architecture Rules

- **Server-authoritative design**: Server owns game state and rules.
- **No game rules on client**: Validation and rules live only on server.
- **Shared logic** → `src/shared`
- **Server logic** → `src/server`
- **Client UI & input** → `src/client`

## Game Concept

- **Reversi (Othello) + Action**
- Pieces are **NOT** humanoid avatars; they are **pure board tokens**.
- **Fixed top-down camera**
- **Smartphone-first controls**
- No jump, no default Roblox combat
- **PvP**: 1v1, 2v2
- Human + CPU mixed battles allowed
- **Cosmetic-only monetization**; no pay-to-win mechanics
- **Stage voting** before match

## Folder Structure

```
src/
  shared/   # Shared types, config, pure logic
  server/   # Game rules, simulation, match logic
  client/   # UI, input, camera, presentation only
```

## Never Do

- Put rule validation in client code
- Use default Roblox character movement
- Use pay-to-win mechanics

## Code Style

- Use **modular structure**
- **Return tables** from modules (no globals)
- **Clear naming**
- Keep simulation **deterministic**

## First Priority

Implement a **minimal 6×6 board engine** (server-side only).
