# Tutorial 3: Server-Authoritative Combat Systems

## Learning Objectives

By the end of this tutorial, you will understand:
- How modern FPS combat works (raycasting vs. projectiles)
- Server-client architecture for combat (preventing cheating)
- Health and damage management systems
- Weapon balancing through math (TTK, DPS, fire rate)
- Elimination and respawn flows
- How to prevent common exploits (aimbot, teleportation, infinite health)

---

## Part 1: Combat Fundamentals

### Why Combat Matters in This Game

**Our game is NOT a pure shooter**, but combat serves critical functions:
- **Creates risk** for Rogue heists (Guardians can stop them)
- **Rewards skill** (good aim = more eliminations = more Tokens)
- **Enables counterplay** (Rogues can fight back, not just run)

**Design goal:** Combat should feel fair, responsive, and skill-based—even in a heist-focused game.

---

## Part 2: Raycasting vs. Projectile Physics

### Two Approaches to "Shooting"

#### Option A: Projectile Physics
**How it works:**
- Spawn a physical Part (the bullet)
- Apply BodyVelocity to make it fly forward
- Detect when it touches another player

**Pros:**
- Visually realistic (you see the bullet travel)
- Works with gravity (bullet drop)

**Cons:**
- **Laggy:** Bullet position desyncs between client and server
- **Exploitable:** Players can delete bullets mid-flight
- **Performance:** 10 players shooting = 100+ Parts flying around

#### Option B: Raycasting (Recommended)
**How it works:**
- Cast an invisible ray from the gun muzzle forward
- Instantly check what the ray hit
- If it hit a player, apply damage

**Pros:**
- **Instant hit detection** (no travel time)
- **Accurate** (no desync issues)
- **Performant** (just math, no physical objects)

**Cons:**
- Less realistic (hitscan = no bullet drop)
- Harder to implement (you're doing math instead of relying on physics)

**For this game: Use Raycasting.** It's the industry standard for responsive combat.

---

## Part 3: Understanding Raycasting

### What Is a Ray?

**Mathematical definition:**
- A ray is an origin point + a direction vector
- It extends infinitely in that direction (until it hits something)

**In Roblox:**
- `Origin` = Where the ray starts (gun muzzle position)
- `Direction` = Which way it's pointing (where the player is aiming)

### Roblox API: Workspace:Raycast()

**The function:**
```lua
workspace:Raycast(origin, direction, raycastParams)
```

**Your learning exercise:**
1. Research `RaycastParams` (what is it? why do you need it?)
2. Look up how to create a `RaycastParams` object
3. Learn how to filter out certain objects (e.g., ignore your own character)

**What it returns:**
- A `RaycastResult` object containing:
  - `Instance` (what you hit—a Part, a character, etc.)
  - `Position` (exact 3D coordinates of the hit point)
  - `Normal` (the surface angle—useful for bullet decals)

---

## Part 4: Client-Side Shooting (The First Half)

### Why Start on the Client?

**Responsive feedback:** Players need INSTANT visual/audio feedback when they shoot.

**If you did everything server-side:**
- Player clicks → Server processes (50-100ms delay) → Visual feedback
- Feels sluggish, unresponsive

**The solution: Hybrid approach**
1. **Client:** Handle visuals, sounds, animations IMMEDIATELY
2. **Server:** Validate the hit and apply damage

### What Happens on the Client

**When player clicks to shoot:**
```
1. Play muzzle flash effect (ParticleEmitter)
2. Play gunshot sound
3. Play weapon animation (recoil)
4. Cast a ray from the camera's aim point
5. If ray hits something, show a visual hit marker
6. Send hit data to SERVER via RemoteEvent
```

**Key point:** The client does NOT apply damage. It only shows feedback.

### Your Implementation Tasks

**Research topics:**
1. **How to detect mouse clicks on a Tool:**
   - Look up `Tool.Activated` event
   - Understand when it fires

2. **How to get the player's camera aim point:**
   - Research `Camera.CFrame`
   - Learn how to get the "look direction" from the camera

3. **How to create visual effects:**
   - Add a `ParticleEmitter` to the gun barrel
   - Set `Enabled = false` by default
   - Emit a burst when shooting (`:Emit(10)`)

---

## Part 5: Server-Side Validation (The Critical Half)

### Why Server Validation Is Non-Negotiable

**Without it:**
- Hacker modifies client code → Says "I hit the enemy" when they didn't
- Server trusts the client → Applies damage
- Result: Aimbot, wallhacks, infinite eliminations

**With it:**
- Client says "I shot at this position, in this direction"
- **Server re-performs the raycast** (from the SERVER's perspective)
- Server checks: "Does this match what the client said?"
- Only if valid → Apply damage

### The Validation Checklist

**When server receives "PlayerShot" RemoteEvent:**

```
1. Check: Does player have the weapon equipped?
   - If not equipped, ignore (exploit attempt)

2. Check: Is the shot origin close to player's actual position?
   - Calculate distance: (ReportedOrigin - ServerPlayerPosition)
   - If > 5 studs, ignore (teleport hack)

3. Check: Has enough time passed since last shot? (Fire rate)
   - Store timestamp of last shot
   - If (CurrentTime - LastShot) < Cooldown, ignore (rapid-fire exploit)

4. Perform server-side raycast:
   - Use the player's SERVER position as origin (don't trust client)
   - Use the direction the client reported
   - Check what the ray hit

5. Validate the hit:
   - Did it hit an enemy character's Humanoid?
   - Is the enemy currently alive? (Health > 0)
   - If yes, apply damage
```

### Your Learning Challenge: Debounce and Cooldowns

**Problem:** Without cooldowns, players can spam RemoteEvents.

**Research topics:**
1. **What is debouncing?** (preventing rapid-fire function calls)
2. **How to store timestamps:** Use `tick()` or `os.clock()`
3. **How to calculate elapsed time:** `CurrentTime - LastTime`

**Example check:**
```lua
if currentTime - lastShotTime < fireRateCooldown then
    return -- Too soon, ignore this shot
end
```

---

## Part 6: Health and Damage System

### Roblox's Humanoid Health

**Built-in system:**
- Every character has a `Humanoid` object
- `Humanoid.Health` (current HP)
- `Humanoid.MaxHealth` (maximum HP, usually 100)

**When Health reaches 0:**
- `Humanoid.Died` event fires
- Character ragdolls
- Player sees death screen

### Applying Damage (Server-Side)

**Simple approach:**
```lua
-- After validating the hit
local enemyHumanoid = hitCharacter:FindFirstChild("Humanoid")
if enemyHumanoid then
    enemyHumanoid.Health = enemyHumanoid.Health - damageAmount
end
```

**Why this works:**
- Humanoid.Health is a server-replicated property
- Clients see the updated value automatically
- Built-in death handling (no extra code needed)

### Weapon Damage Balancing

**The key metric: Time To Kill (TTK)**

**Formula:**
```
TTK = (Enemy Health) / (Damage Per Second)

DPS = (Damage Per Shot) × (Fire Rate)
```

**For our two weapons:**

**Rogue Pistol:**
- Damage: 25 per shot
- Fire Rate: 2 shots/second (1 shot every 0.5s)
- DPS = 25 × 2 = 50
- TTK = 100 / 50 = **2 seconds**

**Guardian SMG:**
- Damage: 15 per shot
- Fire Rate: 5 shots/second (1 shot every 0.2s)
- DPS = 15 × 5 = 75
- TTK = 100 / 75 = **1.33 seconds**

**Design insight:**
- SMG kills FASTER (Guardian advantage)
- BUT: Pistol is more forgiving (fewer shots needed, easier to track target)
- Balance: Guardians win equal-skill fights, but Rogues can outplay

### Your Balancing Exercise

**Experiment with these values:**
1. Set Pistol damage to 50 (2-shot kill)
   - Test with a friend: How does it feel?
   - Too overpowered? Too easy for Rogues?

2. Set SMG fire rate to 0.1s (10 shots/second)
   - Does it feel like a "spray and pray" weapon?
   - Is it too dominant at close range?

3. Find the sweet spot where:
   - Skilled players win fights consistently
   - Bad aim is punished (you miss, you lose)
   - Combat lasts 2-4 seconds (not instant, not dragged out)

---

## Part 7: Visual Hit Feedback

### Why Feedback Matters

**Without hit feedback:**
- Player shoots → Enemy doesn't react → Did I hit them?
- Feels broken, unsatisfying

**With feedback:**
- Player shoots → Hit marker appears → Damage number floats → Enemy flinches
- Feels responsive, satisfying

### Types of Feedback

#### A. Hit Marker (Client-Side UI)
**What:** Small X or crosshair flash in the center of screen

**When to show:** Client's raycast hits a character

**How to implement:**
- Create an `ImageLabel` in ScreenGui (normally hidden)
- On hit, make it visible for 0.1 seconds
- Fade it out (use TweenService)

#### B. Damage Numbers (Floating Text)
**What:** "25" appears above enemy's head

**When to show:** After server confirms damage

**How to implement:**
- Server fires a RemoteEvent to all clients: `ShowDamageNumber(position, amount)`
- Clients create a `BillboardGui` at that position
- Animate it upward and fade out

#### C. Blood/Impact Effects (Particles)
**What:** Red particles spray from the hit point

**When to show:** Immediately on client hit (for responsiveness)

**How to implement:**
- At the raycast hit position, create a ParticleEmitter
- Emit a burst of particles
- Destroy the emitter after 1 second

### Your Visual Design Task

**Experiment with different feedback styles:**
1. Minimal (just a small dot)
2. Moderate (hit marker + sound)
3. Intense (hit marker + damage number + particles + screen shake)

**Ask yourself:**
- Does it match the game's tone? (Heist game = maybe not ultra-gory)
- Is it clear without being distracting?
- Can you still see the game world during combat?

---

## Part 8: Elimination and Respawn Flow

### What Happens When Health Reaches 0?

**The Humanoid.Died event fires.** This is your hook for custom logic.

### Your Elimination Sequence

**When a player dies, the server should:**

```
1. Check: Were they holding Brainrot?
   - If YES: Drop it at death position (see Tutorial 2)

2. Award Tokens to the killer:
   - Find who dealt the damage (store this in a "LastDamagedBy" attribute)
   - Give them 10 Tokens (or 25 if victim had Brainrot)

3. Increment stats:
   - Killer's "Eliminations" count +1
   - Victim's "Deaths" count +1

4. Disable the character:
   - Option A: Destroy the character immediately
   - Option B: Ragdoll for 2 seconds (more dramatic), THEN destroy

5. Wait (respawn delay):
   - 5 seconds (gives players time to reflect on what happened)

6. Respawn the player:
   - Use LoadCharacter() to create a new character
   - Spawn them at their team's HQ
   - Reset Health to 100
   - Give them their default weapon
```

### Learning Topic: Character Respawning

**Roblox's built-in system:**
- `player:LoadCharacter()` creates a new character at a SpawnLocation

**Custom respawning:**
- Call `player:LoadCharacter()`
- The player will spawn at a random SpawnLocation matching their team
- Their Backpack is cleared (Tools removed)

**Your task:**
- Research how to re-equip weapons after respawn
- Hint: Clone the weapon from ServerStorage → Put in player.Backpack

---

## Part 9: Tracking "Who Killed Who"

### The Attribution Problem

**Challenge:** When Health reaches 0, how does the server know WHO caused it?

**Solution: Damage Attribution**

### Implementation Approach

**Store the "last damager" on the character:**

```
When damage is applied:
1. Find the victim's character
2. Set an Attribute: character:SetAttribute("LastDamagedBy", attackerUserId)
3. Store a timestamp: character:SetAttribute("LastDamageTime", tick())

When Humanoid.Died fires:
1. Check: Was damage dealt in the last 10 seconds?
   - If (CurrentTime - LastDamageTime) > 10, consider it a suicide (fall damage, etc.)
2. If recent, retrieve LastDamagedBy
3. Find the player with that UserId
4. Award them kill credit
```

**Why the 10-second window?**
- If you shoot someone, they run away and fall off a cliff 30 seconds later, you shouldn't get credit
- 10 seconds is a fair "combat engagement" window

### Your Learning Exercise: Attributes

**Roblox Attributes** are like custom properties you can add to any Instance.

**Research:**
1. How to use `:SetAttribute()` and `:GetAttribute()`
2. When to use Attributes vs. Values (StringValue, IntValue, etc.)
3. Do Attributes replicate to clients? (Yes, but should you rely on that for security?)

---

## Part 10: Weapon Tool Creation

### The Tool Object

**What it is:**
- A Roblox `Tool` is an equippable item that goes in the player's Backpack
- Contains a `Handle` Part (the visible model)
- Fires `Activated` when the player clicks

### Building a Weapon Tool

**Step-by-step structure:**

```
WeaponTool (Tool object)
├─ Handle (Part) ← The visible gun model
├─ FireSound (Sound) ← Gunshot audio
├─ MuzzleFlash (ParticleEmitter) ← Visual effect
├─ LocalScript ← Handles client-side shooting
└─ ServerScript ← Handles damage validation
```

### Your Creation Tasks

**1. Model the weapon (or use a free model):**
- Simple approach: Use a rectangular Part as the gun
- Advanced: Build a detailed model with multiple Parts, then Union them
- Pro tip: Add a small Part at the barrel end named "MuzzlePoint" (raycast origin)

**2. Add the Handle:**
- Every Tool needs a Part named "Handle"
- This is what the player holds

**3. Insert scripts:**
- LocalScript goes inside the Tool (client-side shooting)
- ServerScript in ServerScriptService listens for the RemoteEvent

**4. Configure Tool properties:**
- `RequiresHandle = true`
- `CanBeDropped = false` (players shouldn't drop weapons)
- `ManualActivationOnly = false` (clicking activates it)

---

## Part 11: Anti-Exploit Measures for Combat

### Common Exploits and How to Prevent Them

#### Exploit 1: Position Spoofing (Teleport Hacks)

**How it works:**
- Hacker modifies client → Says "I shot from position X" (behind enemy)
- Server trusts client → Applies damage

**Prevention:**
```
When server receives shot RemoteEvent:
1. Get player's actual server-side position
2. Compare to the reported shot origin
3. If distance > 5 studs, reject (they're lying about position)
```

**Why 5 studs?**
- Accounts for minor lag (client/server position desync)
- Small enough to prevent meaningful teleport abuse

#### Exploit 2: Rapid Fire (Bypassing Cooldowns)

**How it works:**
- Hacker spams RemoteEvent 100 times/second
- Server applies damage 100 times/second (instant kill)

**Prevention:**
```
Store last shot timestamp PER PLAYER:
lastShotTimes = {} -- Table storing userId → timestamp

When RemoteEvent fires:
    if (currentTime - lastShotTimes[userId]) < fireRateCooldown then
        return -- Ignore
    end
    lastShotTimes[userId] = currentTime
```

#### Exploit 3: Infinite Health

**How it works:**
- Hacker modifies local Health value on client
- Client shows 100 HP, but server shows 0 HP (they're actually dead)

**Prevention:**
- **Don't trust client health values EVER**
- Server is the source of truth for Health
- Only server can modify Humanoid.Health

**Good news:** Roblox's Humanoid.Health is server-authoritative by default. You don't need to do anything special—just never let clients modify it.

#### Exploit 4: Wallhacks (Shooting Through Walls)

**How it works:**
- Client removes walls locally (or uses ESP)
- Shoots at players through walls
- Sends hit data to server

**Prevention:**
```
When server re-performs the raycast:
1. Use RaycastParams to NOT filter out walls
2. Check what the ray hit first
3. If it hit a wall BEFORE hitting the player, reject
```

**Why this works:**
- Server's raycast sees walls (even if client deleted them)
- Physics is server-authoritative

---

## Part 12: Weapon Balance Testing

### Playtesting Questions

**After implementing combat, test with friends:**

1. **Does the Pistol (Rogue weapon) feel fair?**
   - Can you eliminate a Guardian in 4 hits?
   - Is it easy to track moving targets?
   - Does it feel too weak or too strong?

2. **Does the SMG (Guardian weapon) feel distinct?**
   - Is the faster fire rate noticeable?
   - Do you prefer it at close range vs. long range?
   - Does it feel balanced against the Pistol?

3. **Is combat skill-based?**
   - Do better-aiming players win consistently?
   - Or does luck dominate (random spray wins)?

4. **How long do fights last?**
   - Ideal: 2-4 seconds of sustained fire
   - Too short: Feels like insta-death (frustrating)
   - Too long: Feels like bullet sponge (boring)

### Tuning Variables

**If combat feels off, adjust these:**

| Problem | Solution |
|---------|----------|
| Fights end too quickly | Reduce damage OR increase fire rate cooldown |
| Fights drag on too long | Increase damage OR decrease fire rate cooldown |
| Pistol dominates | Nerf damage OR increase cooldown |
| SMG dominates | Reduce fire rate OR reduce damage |
| No one dies | Check your damage code—is it applying? |

---

## Part 13: Respawn System Design

### Respawn Delay: Why Wait?

**Design reasons for a 5-second delay:**

1. **Punishment for dying:**
   - No delay = players suicide repeatedly (no consequence)
   - 5 seconds = you lose time, opportunity to earn Tokens

2. **Tactical window:**
   - Guardians eliminate Rogue → Have 5 seconds to recover Brainrot uncontested

3. **Pacing:**
   - Prevents instant chaos (dying → respawning instantly → running back)
   - Gives players a moment to breathe

### Customizing the Death Experience

**Optional enhancements:**

1. **Death Camera:**
   - Instead of black screen, show a spectator view
   - Follow the player who eliminated you
   - Teaches new players: "Oh, they shot me from that angle"

2. **Elimination Recap:**
   - Show UI: "Eliminated by [PlayerName] with [Weapon]"
   - Display your stats: "You dealt 60 damage before dying"

3. **Respawn Countdown:**
   - Show a timer: "Respawning in 5... 4... 3..."
   - Gives players a mental reset

### Your Implementation Task

**Research:**
- How to change a player's `Camera.CameraSubject` (for spectating)
- How to create a countdown UI (use a loop with `wait(1)`)
- How to prevent player input during death (disable controls)

---

## Part 14: Skills You're Learning

### Programming Concepts:
- **Raycasting math** (3D geometry, vectors)
- **Time-based systems** (cooldowns, timestamps)
- **State management** (is player alive? holding weapon? on cooldown?)
- **Event attribution** (tracking cause and effect)

### Roblox-Specific Skills:
- Tool creation and scripting
- Humanoid health manipulation
- Raycast API usage
- RemoteEvent validation patterns

### Game Design Skills:
- **Weapon balancing** (TTK, DPS calculations)
- **Feedback design** (making combat feel responsive)
- **Anti-exploit thinking** (assuming players will cheat)
- **Respawn psychology** (how death feels to the player)

---

## Part 15: Your Assignment

### Build a Complete Combat System (Week 3 Goal)

**What to deliver:**

1. **Two functional weapons:**
   - Rogue Pistol (25 damage, 0.5s cooldown)
   - Guardian SMG (15 damage, 0.2s cooldown)
   - Both use raycasting
   - Server validates all hits

2. **Health and damage:**
   - Players spawn with 100 HP
   - Damage reduces health
   - Health reaches 0 → Humanoid.Died fires

3. **Elimination flow:**
   - Brainrot drops if held (from Tutorial 2)
   - Killer earns 10 Tokens (25 if victim had Brainrot)
   - 5-second death screen
   - Respawn at team HQ with full health

4. **Visual feedback:**
   - Hit marker on client
   - Damage numbers (optional but recommended)
   - Muzzle flash and gunshot sound

5. **Anti-exploit validation:**
   - Position check (within 5 studs of server position)
   - Fire rate cooldown enforcement
   - Server re-performs raycasts (don't trust client)

**Testing criteria:**
- Two players can eliminate each other reliably
- Pistol takes 4 hits, SMG takes 7 hits (to kill 100 HP)
- No rapid-fire exploits (cooldown enforced)
- Brainrot drops when carrier is eliminated

### Bonus Challenges:

1. **Add weapon recoil:**
   - After shooting, nudge the camera upward slightly
   - Rewards controlled firing (don't spam)

2. **Implement headshot multipliers:**
   - Check if raycast hit a Part named "Head"
   - Apply 1.5× damage (Pistol: 37.5, SMG: 22.5)

3. **Create a combat log:**
   - Show last 5 eliminations in a UI feed
   - "[PlayerA] eliminated [PlayerB]"

---

## Resources for Deeper Learning

### Roblox API Documentation:
- **Workspace:Raycast()** - Complete reference
- **RaycastParams** - Filtering options
- **Tool** - Properties and events
- **Humanoid.Died** - Death detection

### Game Design Reading:
- **"Designing Multiplayer FPS Combat" by Bungie** (Halo postmortems)
- **"Weapon Balance in Team Fortress 2"** (GDC talk)

### YouTube Tutorials:
- "How to Make a Gun in Roblox Studio"
- "Raycasting Explained for Beginners"
- "Server-Sided Damage Systems"

---

## Next Tutorial Preview

In **Tutorial 4: Implementing Abilities & Cooldown Systems**, you'll learn:
- How to create timed abilities (Dash, Taser, Drone)
- Cooldown UI and player feedback
- Consumable items (Smoke Grenades)
- Balancing ability power vs. cooldown length
- Preventing ability spam exploits

**Before starting Tutorial 4:**
- Combat should feel responsive and fair
- Weapons should be balanced (similar TTK)
- Elimination/respawn flow should work smoothly

---

## Final Thoughts

**Combat is the highest-stakes system in your game.** If it feels unfair, laggy, or exploitable, players will quit.

**Spend extra time on validation.** Every RemoteEvent is a potential exploit vector. Think like a hacker: "How would I cheat this system?" Then prevent it.

**Balance through iteration.** You won't get weapon values perfect on the first try. Playtest, collect feedback, adjust damage/cooldowns, repeat.

**Remember the game's focus:** This is a heist game with combat, not a combat game with heists. Combat should be skill-based but not dominate the experience. The Brainrot heist is the star—combat is the obstacle.

Great work getting this far! Combat systems are complex, but you're learning the foundations that power every multiplayer shooter. 🎯🔫
