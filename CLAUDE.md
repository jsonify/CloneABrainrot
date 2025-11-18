# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

**Steal a Brainrot** - A Roblox multiplayer heist game where Rogues attempt to steal "Brainrot" items from a Vault and deliver them to a drop-off point, while Guardians try to stop them.

**Current Status**: Empty repository - implementation not started. Only documentation exists.

## Game Design Summary

### Core Gameplay Loop
1. Rogues infiltrate the Vault, grab the Brainrot item (slows movement)
2. Navigate through the city while evading/fighting Guardians
3. Deliver Brainrot to drop-off site for Token rewards
4. Use Tokens to purchase upgrades and abilities

### Teams & Roles
- **Rogues**: Offensive team, steal Brainrot, have Pistol (25 dmg) + Dash ability
- **Guardians**: Defensive team, prevent heists, have SMG (15 dmg) + Taser + Search Drone

### Critical Systems (from MVP Guide)
- Server-authoritative combat with raycasting
- Health system (100 HP base, 4-hit elimination with Pistol, 7-hit with SMG)
- Brainrot drop-on-death mechanic (Guardians can recover for 25 Tokens)
- Token economy for both teams (Guardians: eliminations + recovery, Rogues: deliveries)
- Speed debuff when holding Brainrot
- Cooldown-based abilities (Dash: 10s, Taser: 5s, Drone: 30s)

## Map Architecture

### 5 Core Zones (500x500 stud map)
1. **Rogue HQ** (SW corner, 50x50): Safe spawn zone with shop, team-locked barriers
2. **Guardian HQ** (NE corner, 50x50): Safe spawn zone with armory, team-locked barriers
3. **The City** (Center, 300x300): Multi-story buildings, parkour routes, combat zones
4. **The Vault** (NW section, 60x60): High-risk maze with Brainrot spawn, Guardian advantage
5. **Drop-off Site** (Near Rogue HQ, 15x15): Exposed cash-in point, minimal cover

## Development Approach

### Server-Authoritative Pattern
All critical game logic MUST run server-side:
- Health/damage calculations
- Token transactions (DataStore writes)
- Ability cooldown validation
- Position validation for combat (prevent teleport exploits)
- Team barrier enforcement

### RemoteEvent Architecture
- Client initiates actions (weapon fire, ability use)
- Server validates (cooldown, position, team, resources)
- Server executes authoritative logic
- Server broadcasts results to clients (visual feedback only)

## Implementation Sequence (from MVP Guide)

1. **Week 1**: Map building (all 5 zones with spawn points)
2. **Week 2**: Core loop (Brainrot pickup, speed debuff, drop-off, drop-on-death)
3. **Week 3**: Combat system (weapons, health, elimination, respawn, Guardian Token rewards)
4. **Week 4**: Abilities (Dash, Taser, Search Drone, Smoke Grenade)
5. **Week 5**: UI/UX (HUD, shop, notifications, minimap)
6. **Week 6**: Testing & balancing

## Key Design Constraints

### Balance Requirements
- Both teams should earn ~same Tokens/hour when playing well
- Rogues: 50 Tokens per delivery, 10 per elimination
- Guardians: 25 Tokens per recovery, 10-25 per elimination, killstreak bonuses
- Speed debuff makes Brainrot carrier catchable but not helpless
- Weapon TTK ~2-3 seconds of sustained fire (skill-based combat)

### Anti-Exploit Measures
- Server validates shot origin within 5 studs of player position
- Server-side cooldown timestamps (prevent ability spam)
- Server applies speed debuff (client can't override WalkSpeed)
- All Token changes server-authoritative (never trust client)
- Team barriers use server-side `.Touched` events

### MVP Scope Limits
DO NOT implement before launch:
- Round-based game modes
- Ranked matchmaking
- Advanced cosmetics beyond basic shop items
- Additional abilities beyond Dash/Taser/Drone/Smoke
- Vault variations
- Trading systems

## Technical Stack

### Roblox Services
- **DataStoreService**: Player Token persistence
- **Teams**: Rogue/Guardian team assignment with auto-balance
- **ReplicatedStorage**: RemoteEvents, shared modules
- **ServerScriptService**: Game logic (DamageHandler, ability validation)
- **StarterGui**: HUD, shop, minimap, notifications

### Critical Components to Build
- `DamageHandler` (ServerScriptService): Centralized combat validation
- `TokenManager` (ServerScriptService): DataStore wrapper with `AwardTokens(player, amount, reason)`
- `BrainrotItem` (Tool): Pickup/drop system with speed debuff
- `Weapon` tools: Server-validated raycasting
- `AbilityHandler` (ServerScriptService): Cooldown validation for Dash/Taser/Drone

## Testing Checklist

Before considering MVP complete, validate:
- [ ] Full core loop completion (join → heist → deliver → earn → upgrade)
- [ ] Both teams earning similar Tokens/hour
- [ ] 3+ distinct routes from Vault to Drop-off
- [ ] Speed debuff applies when holding Brainrot
- [ ] Brainrot drops on death and is recoverable
- [ ] Abilities respect cooldowns (no spam)
- [ ] Token values can't be modified client-side
- [ ] Weapons eliminate in expected hit counts (Pistol: 4, SMG: 7)

## Reference Documentation

Primary implementation guide: [docs/steal-a-brainrot-complete-mvp-guide.md](docs/steal-a-brainrot-complete-mvp-guide.md)

This document contains:
- Complete combat system implementation
- Brainrot drop/recovery mechanics
- Guardian Token economy design
- Detailed map building instructions
- UI/UX requirements
- Anti-exploit patterns
- MVP definition and testing procedures
