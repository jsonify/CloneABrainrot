# Steal a Brainrot: Complete MVP Implementation Guide

## Overview
This guide completes the original tutorial by filling in the critical missing systems needed for a fully playable MVP. Use this alongside the original tutorial to build a complete, balanced game.

---

## Phase 2.5: Combat System (CRITICAL - Missing from Original)

### Health & Damage Foundation

**What You Need:**
- Server-authoritative health system (prevents hacking)
- Damage calculation that works across all weapons
- Visual feedback for hits
- Death/respawn flow

**Implementation Approach:**

1. **Player Health Setup (Server)**
   - When player spawns, set `Humanoid.MaxHealth = 100`
   - Store original spawn position as an attribute on the character
   - Add a `DamageHandler` script to ServerScriptService

2. **Weapon System Architecture**
   - All weapons are Tools with a server-side script
   - Use **Raycasting** for hit detection (client initiates, server validates)
   - Weapons fire RemoteEvents to server with: `{Origin, Direction, Timestamp}`
   - Server validates: distance from player, rate of fire, line of sight

3. **Damage Validation (Server-Side)**
   ```
   When weapon RemoteEvent fires:
   1. Check if player has weapon equipped
   2. Check if cooldown is respected (prevent spam)
   3. Perform raycast from server-side position
   4. If raycast hits enemy character:
      - Apply damage to their Humanoid.Health
      - Send hit confirmation back to shooter (for visual feedback)
   5. If Humanoid.Health <= 0:
      - Trigger elimination sequence
   ```

4. **Elimination Flow**
   ```
   When player's health reaches 0:
   1. Check if they're holding Brainrot Item
      - If YES: Drop the item at death position (see Phase 2.6)
   2. Increment killer's elimination stat
   3. Award small Token bonus to killer (5-10 Tokens)
   4. Disable player character (Humanoid.PlatformStand = true)
   5. Wait 5 seconds
   6. Respawn player at their team's HQ spawn point
   7. Reset health to 100
   8. Clear any equipped items
   ```

5. **Weapon Specifications for MVP**
   
   **Rogue Pistol:**
   - Damage: 25 per hit (4 shots to eliminate)
   - Fire rate: 1 shot per 0.5 seconds
   - Range: 100 studs
   - Ammo: Infinite (this is MVP, keep it simple)
   
   **Guardian SMG:**
   - Damage: 15 per hit (7 shots to eliminate)
   - Fire rate: 1 shot per 0.2 seconds (faster, but weaker)
   - Range: 80 studs
   - Ammo: Infinite

**Why This Balance:**
- Rogues have stronger weapon = they can fight back, not helpless
- Guardians have faster fire rate = better for chasing/pressure
- Both can eliminate in ~2-3 seconds of sustained fire = skill matters

---

## Phase 2.6: Brainrot Drop & Recovery (CRITICAL - Missing from Original)

### The Problem
Original tutorial doesn't explain what happens when a Rogue dies while holding Brainrot, or how Guardians recover it.

### The Solution

**When Rogue is Eliminated While Holding Brainrot:**

```
In the elimination sequence (Phase 2.5):

1. Check: Is BrainrotItem in player's character/backpack?
2. If YES:
   a. Get the death position (character.HumanoidRootPart.Position)
   b. Clone the original BrainrotItem Part (the physical model)
   c. Place it at death position
   d. Destroy the Tool from player's inventory
   e. Fire RemoteEvent to all Guardians: "Brainrot Dropped at [position]"
   f. Add a beacon/highlight to the dropped item (Highlight instance)
```

**Guardian Recovery System:**

```
Create a ProximityPrompt on the dropped Brainrot Part:

Prompt Settings:
- ObjectText = "Recover Brainrot"
- ActionText = "Press E"
- RequiresLineOfSight = false
- MaxActivationDistance = 10 studs

When Guardian triggers the prompt:
1. Validate player is on Guardian team
2. Destroy the dropped Brainrot Part
3. Award Guardian recovery bonus (25 Tokens - makes it worth it!)
4. Fire RemoteEvent to all players: "Brainrot Recovered"
5. Wait 15 seconds, then respawn new Brainrot in Vault
```

**Visual Feedback:**
- Dropped Brainrot should have a bright beam/particle effect pointing upward
- Show minimap marker for Guardians only
- Play audio cue when dropped/recovered

---

## Phase 2.7: Guardian Economy & Motivation (CRITICAL - Missing from Original)

### The Problem
Original tutorial gives Guardians no way to earn Tokens. This kills player motivation.

### Guardian Token Earning Methods

**1. Elimination Rewards:**
- Eliminate a Rogue: **10 Tokens**
- Eliminate a Rogue carrying Brainrot: **25 Tokens** (high-value target)

**2. Brainrot Recovery:**
- Recover dropped Brainrot: **25 Tokens**

**3. Round Completion Bonus:**
- If Rogues fail to deliver any Brainrot for 5 minutes straight: **All Guardians get 50 Token bonus**

**4. Killstreak Bonuses (Optional but recommended):**
- 3 eliminations without dying: +15 Tokens
- 5 eliminations without dying: +30 Tokens

### Implementation
```
Modify your DataHandler script:

Add function: AwardTokens(player, amount, reason)
  1. Load player's current token data
  2. Add amount to their total
  3. Save to DataStore
  4. Fire RemoteEvent to update their UI
  5. Show notification: "+[amount] Tokens - [reason]"

Call this function from:
- Elimination sequence (Phase 2.5)
- Brainrot recovery (Phase 2.6)
- Drop-off success (already in original tutorial)
```

**Balance Goal:** Guardians should be able to earn roughly the same Tokens/hour as Rogues when playing well.

---

## Phase 3.4: Smoke Grenade (Missing Ability)

### Implementation Overview

**What It Does:**
- Rogue throws a grenade that creates a temporary vision-blocking cloud
- Breaks Guardian line of sight for 5 seconds
- Consumable item (must purchase from shop with Tokens)

**How to Build It:**

```
1. Create SmokeGrenade Tool:
   - Add a small sphere Part as the handle (grenade model)
   - Attach a server-side script

2. When Activated (player clicks):
   Server validates:
   - Player is a Rogue
   - Player owns grenades (check DataStore)
   
   If valid:
   - Spawn a Part at throw position (8 studs in front of player)
   - Add a ParticleEmitter to the Part (smoke effect)
   - Set Part.Transparency = 0.8, CanCollide = false, Size = 15,15,15
   - Wait 5 seconds
   - Destroy the smoke Part
   - Decrement player's grenade count in DataStore

3. Purchase System:
   In the Rogue shop:
   - Item: "Smoke Grenade (x3)"
   - Cost: 50 Tokens
   - Adds 3 grenades to player's inventory data
```

**MVP Simplification:**
- Don't worry about realistic throwing physics - just spawn at fixed distance
- Don't implement grenade bounce - it spawns and stays in place
- Smoke is purely visual (doesn't actually block raycasts) for MVP

---

## Phase 6: Map Building Guide (CRITICAL - Missing from Original)

### The Problem
Original tutorial has zero guidance on actually building the environment. Here's how to structure your map.

### Map Layout Requirements

**Total Map Size Recommendation:** 
- 500x500 studs (medium-sized map)
- Allows for 8-12 players comfortably

### Zone-by-Zone Building Guide

#### **Zone 1: Rogue HQ (Safe Zone)**

**Location:** Southwest corner of map  
**Size:** 50x50 studs

**Required Elements:**
1. Spawn points (8-10 SpawnLocation parts)
   - Set TeamColor to Rogues team color
   - Neutral = false
   
2. Invisible barrier wall around perimeter
   - Use transparent Parts with CanCollide = true
   - Add script: If player touches AND player.Team = Guardians, then push them back

3. Shop GUI trigger zone
   - Place a Part named "ShopTrigger"
   - Script: When Rogue enters, open shop GUI

4. Visual theming
   - Urban hideout aesthetic
   - Graffiti, dim lighting
   - Cover objects (crates, barriers) for roleplay

---

#### **Zone 2: Guardian HQ (Security Zone)**

**Location:** Northeast corner of map  
**Size:** 50x50 studs

**Required Elements:**
1. Spawn points (8-10 SpawnLocation parts)
   - Set TeamColor to Guardians team color
   - Neutral = false

2. Invisible barrier wall (same as Rogue HQ)
   - Blocks Rogues from entering

3. Armory/Shop trigger

4. Visual theming
   - Police station / security office aesthetic
   - Clean, bright lighting
   - Equipment racks, computers

---

#### **Zone 3: The City / Transit Zone**

**Location:** Center of map  
**Size:** 300x300 studs (the largest zone)

**Required Elements:**

1. **Multi-story buildings (3-5 buildings)**
   - Height: 30-50 studs tall
   - Include stairs, ladders, or jump pads to reach roof
   - Purpose: Vertical gameplay, sniper positions, escape routes

2. **Street-level obstacles**
   - Parked cars (non-colliding or low-collide)
   - Dumpsters, barricades
   - Alleyways between buildings (8-10 studs wide)

3. **Parkour routes**
   - Rooftop-to-rooftop gaps (10-15 studs apart)
   - Window ledges for wall-jumping
   - Fire escapes, scaffolding

4. **Sight-line breakers**
   - Tall walls, billboards
   - Prevents Guardians from sniping across entire map

**Building Tips:**
- Use the Terrain editor to create uneven ground (slight hills)
- Duplicate building templates 3-4 times for consistency
- Leave at least 3 different paths between any two points

---

#### **Zone 4: The Vault (High-Risk Zone)**

**Location:** Northwest section of map (close to Guardian HQ)  
**Size:** 60x60 studs

**Required Elements:**

1. **Exterior shell**
   - Large building (looks like a bank or server farm)
   - 1-2 entrances (doorways Rogues must pass through)
   - Windows for Guardians to see inside

2. **Interior layout - Maze design**
   - Central room with Brainrot spawn point
   - 3-4 hallways branching out
   - Dead ends, corners (creates tension)
   - Minimal cover (just a few pillars)

3. **Brainrot Spawn Point**
   - Place a glowing pedestal or platform
   - Add a ProximityPrompt (as described in original tutorial)
   - Add visual effects (PointLight, Beam, ParticleEmitter)

4. **Guardian Advantage Features**
   - Spawn one Guardian inside Vault permanently, or
   - Place Guardian spawn points near Vault entrance
   - Narrow hallways (makes Rogue Dash less effective)

**Why This Design:**
- Forces Rogues into a chokepoint
- Rewards sneaky Rogues who wait for Guardian to leave
- Creates natural combat encounters

---

#### **Zone 5: Drop-off Site (Cash-In Zone)**

**Location:** Between Rogue HQ and City (20 studs from HQ entrance)  
**Size:** 15x15 studs

**Required Elements:**

1. **The Drop-off Object**
   - A large, obvious model (e.g., giant shredder, black market console, glowing portal)
   - Add a ProximityPrompt (as described in original tutorial)
   - Prompt only activates if player has BrainrotItem equipped

2. **Exposure Design (Critical!)**
   - Place in open area with minimal cover
   - Should be visible from at least 2 directions
   - Forces Rogues to make final risky sprint

3. **Visual feedback**
   - When Brainrot is deposited, play a big effect (explosion, confetti)
   - Increment a public scoreboard showing total Brainrot deposited

---

### Map Testing Checklist

Before you start scripting, walk through this:

- [ ] Can I spawn as a Rogue and walk to the Vault without getting stuck?
- [ ] Are there at least 3 different routes from Vault to Drop-off?
- [ ] Can Guardians reach any point on the map within 15 seconds of spawning?
- [ ] Is the Drop-off Site visible but not right at HQ entrance?
- [ ] Are safe zone barriers actually blocking the enemy team?

---

## Phase 7: UI/UX Polish for MVP

### Required UI Elements (Original Tutorial Only Had Tokens)

#### **1. Role Selection Screen (On Join)**

**What:** ScreenGui that appears when player first joins

**Elements:**
- Background frame (semi-transparent black)
- Two large buttons: "Play as Rogue" and "Play as Guardian"
- Brief description text under each button
- "Balance: 6 Rogues / 4 Guardians" text (to encourage evening out teams)

**Script Logic:**
```
When button clicked:
1. Fire RemoteEvent to server with chosen team
2. Server assigns player.Team
3. Server respawns player at correct HQ
4. Destroy the selection GUI
```

---

#### **2. In-Game HUD (Always Visible)**

**Required Elements:**

**Top-Left Corner:**
- Token count: "🪙 245 Tokens"
- Role indicator: "ROGUE" or "GUARDIAN" with color-coded background

**Top-Right Corner:**
- Team scores:
  - "Rogues: 12 Brainrot Delivered"
  - "Guardians: 8 Brainrot Recovered"

**Bottom-Center:**
- Ability cooldowns (show greyed-out icon + countdown when on cooldown)
  - Dash icon (Rogues only)
  - Taser icon (Guardians only)
  - Drone icon (Guardians only)
  - Smoke grenade count (Rogues only)

**Bottom-Right:**
- Health bar (100 HP)
- Elimination feed (last 3 eliminations):
  - "GuardianPlayer eliminated RoguePlayer"
  - "RoguePlayer delivered Brainrot! +50 Tokens"

---

#### **3. Minimap (Critical for Gameplay)**

**What:** Small map in top-right corner showing:
- Player's current position (blue dot)
- Teammates (green dots)
- Brainrot location (red beacon) - only visible if it's dropped
- Drop-off Site location (yellow marker) - Rogues only
- Vault location (red building outline) - Always visible

**Implementation Approach:**
- Use ViewportFrame with a camera looking down at the map
- OR use a 2D Canvas with ImageLabels representing zones
- Update dot positions every 0.5 seconds

---

#### **4. Shop GUI (Opens in HQ)**

**What:** Frame with purchasable items

**Rogue Shop Items:**
- Speed Upgrade (+5% permanent) - 200 Tokens
- Health Upgrade (+10 HP permanent, max 150) - 300 Tokens
- Smoke Grenade (x3) - 50 Tokens
- Cosmetic: Glowing Trail - 500 Tokens

**Guardian Shop Items:**
- Speed Upgrade (+5% permanent) - 200 Tokens
- Health Upgrade (+10 HP permanent, max 150) - 300 Tokens
- Taser Range Upgrade (+10 studs, permanent) - 250 Tokens
- Cosmetic: Badge Glow - 500 Tokens

**Script Logic:**
```
When "Purchase" button clicked:
1. Check if player has enough Tokens (stored in DataStore)
2. If YES:
   - Deduct Token cost
   - Apply upgrade to player's data
   - If it's a consumable (grenades), add to inventory
   - Show confirmation: "Purchased!"
3. If NO:
   - Show error: "Not enough Tokens"
```

---

#### **5. Notification System**

**What:** Pop-up text that appears mid-screen briefly

**When to Show:**
- "+50 Tokens - Brainrot Delivered!"
- "+25 Tokens - Recovered Brainrot!"
- "+10 Tokens - Eliminated Enemy"
- "Brainrot Stolen!" (all Guardians see this)
- "Brainrot Recovered!" (all players see this)

**Implementation:**
```
Create a TextLabel in the HUD, normally Visible = false

When RemoteEvent fires with notification data:
1. Set TextLabel.Text = notification message
2. Set TextLabel.Visible = true
3. Tween the TextLabel (fade in, wait 2 seconds, fade out)
4. Set Visible = false
```

---

## Phase 8: Server Settings & Anti-Exploit

### Server Configuration

**Player Count:**
- Minimum: 4 players (2v2)
- Maximum: 12 players (6v6)
- Recommended: 8-10 players for best balance

**Respawn Settings:**
- CharacterAutoLoads = false (we handle spawning manually after team selection)
- RespawnTime = 5 seconds (set in elimination flow)

**Team Balance Enforcement:**
```
When player selects a team:
1. Count current Rogues and Guardians
2. If selected team has 2+ more players than other team:
   - Show error: "Team is full, join the other team"
   - Force them to pick again
```

---

### Anti-Exploit Checklist (MVP Essentials)

**1. Server-Authoritative Movement Validation:**
```
In your combat system:
- When client fires weapon RemoteEvent, server checks:
  - Is the shot origin within 5 studs of player's server position?
  - If NO, ignore the shot (player is likely teleporting/speed hacking)
```

**2. Cooldown Validation:**
```
Store last ability use time on the server:

When player uses Dash/Taser/Drone:
1. Check: Has 10/5/30 seconds passed since last use?
2. If NO, ignore the request
3. If YES, execute ability and update timestamp
```

**3. Brainrot Item Protection:**
```
In the BrainrotItem tool script:
- Speed debuff must be applied on SERVER, not client
- When player picks up Brainrot:
  - Server validates they're at the Vault location
  - Server applies the speed debuff
  - Client can't override their own WalkSpeed
```

**4. Token Security:**
```
All Token changes happen on server:
- Never let client say "I have 1000 Tokens now"
- Client can REQUEST to spend Tokens (buy item)
- Server validates and approves/denies
```

**5. Team Barrier Enforcement:**
```
In the HQ barrier scripts:
- Use server-side .Touched events
- Check player.Team on the SERVER
- Teleport them back if they breach (don't trust client)
```

---

## Phase 9: MVP Testing Checklist

Before you consider this done, test these scenarios:

### Core Loop Testing
- [ ] Can a Rogue grab Brainrot, run to Drop-off, and earn Tokens?
- [ ] Does the speed debuff apply when holding Brainrot?
- [ ] Does Dash disable when holding Brainrot?
- [ ] Does Brainrot respawn in Vault after being delivered?

### Combat Testing
- [ ] Can Guardians eliminate Rogues with the SMG?
- [ ] Can Rogues eliminate Guardians with the Pistol?
- [ ] Do players respawn at correct HQ after 5 seconds?
- [ ] Do Tokens get awarded for eliminations?

### Brainrot Recovery Testing
- [ ] When a Rogue dies holding Brainrot, does it drop on the ground?
- [ ] Can a Guardian pick up the dropped Brainrot?
- [ ] Does the Guardian get the 25 Token bonus?
- [ ] Does a new Brainrot respawn in the Vault after recovery?

### Guardian Motivation Testing
- [ ] Play as Guardian for 10 minutes - can you earn 100+ Tokens?
- [ ] Do eliminations feel rewarding?
- [ ] Does recovering Brainrot feel like a big win?

### Map Navigation Testing
- [ ] Are there 3+ distinct routes from Vault to Drop-off?
- [ ] Can you reach the Vault from Guardian HQ in under 20 seconds?
- [ ] Do safe zone barriers work both ways?
- [ ] Is the Drop-off Site exposed enough to be risky?

### UI Testing
- [ ] Does the Token count update when you earn Tokens?
- [ ] Do cooldown indicators show correctly?
- [ ] Does the minimap show your position?
- [ ] Can you buy items from the shop?

### Anti-Exploit Testing
- [ ] Try spamming Dash/Taser - does cooldown prevent spam?
- [ ] Try editing your Token value in the client - does it revert?

---

## MVP Definition: What "Done" Looks Like

Your MVP is complete when:

✅ **Players can complete the core loop:**
- Join → Pick team → Spawn at HQ → Go to Vault → Grab Brainrot → Fight/Evade → Deliver → Earn Tokens → Buy upgrades → Repeat

✅ **Both roles are fun and balanced:**
- Rogues feel tense when holding Brainrot
- Guardians feel powerful when stopping heists
- Both roles earn similar Tokens/hour

✅ **The map facilitates interesting gameplay:**
- Multiple routes create strategic choices
- Vault is high-risk but reachable
- Drop-off Site forces final confrontation

✅ **Systems are secure:**
- No speed hacking
- No infinite ability spam
- No fake Token generation

---

## What to Build AFTER MVP (Don't Do These Yet)

Save these for post-launch updates:

- Round-based game modes with win conditions
- Ranked matchmaking
- Advanced cosmetics (weapon skins, character outfits)
- More abilities (grappling hook, invisibility, etc.)
- Vault variations (different layouts per round)
- Seasonal events and limited-time items
- VIP pass perks
- Trading system between players

---

## Implementation Order (Do It In This Sequence)

1. **Week 1: Map Building** (Phase 6)
   - Block out all 5 zones
   - Test running between zones
   - Add spawn points

2. **Week 2: Core Loop** (Original Tutorial Phase 2 + Phase 2.6)
   - Brainrot pickup
   - Speed debuff
   - Drop-off
   - Drop-on-death

3. **Week 3: Combat** (Phase 2.5)
   - Weapon tools
   - Health/damage
   - Elimination/respawn
   - Guardian Token rewards

4. **Week 4: Abilities** (Original Tutorial Phase 3 + Phase 3.4)
   - Dash
   - Taser
   - Search Drone
   - Smoke Grenade

5. **Week 5: UI & Polish** (Phase 7)
   - HUD elements
   - Shop GUI
   - Notifications
   - Minimap

6. **Week 6: Testing & Balancing** (Phase 9)
   - Playtest with friends
   - Adjust Token values
   - Fix exploits
   - Balance weapon damage

---

## Final Notes

This guide + the original tutorial = 100% of what you need for MVP.

**Don't add features beyond this** until you've launched and gotten player feedback. Every extra feature delays your launch and risks building the wrong thing.

**Focus on making the core loop feel good** - the Brainrot heist should be tense, rewarding, and worth repeating 50+ times in a session.

Good luck! 🎮
