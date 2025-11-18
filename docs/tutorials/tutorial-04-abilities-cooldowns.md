# Tutorial 4: Implementing Abilities & Cooldown Systems

## Learning Objectives

By the end of this tutorial, you will understand:
- How to design and balance active abilities
- Cooldown systems and why they're critical for game balance
- The difference between instant abilities, duration abilities, and consumables
- User input handling (detecting key presses beyond just clicking)
- Visual and audio feedback for ability usage
- Server-side cooldown validation (preventing ability spam exploits)

---

## Part 1: What Are "Abilities" in Game Design?

### Definition

**An ability** is a special action a player can perform that has:
1. **A specific effect** (speed boost, stun enemy, reveal location, etc.)
2. **A limitation** (cooldown, resource cost, or charges)
3. **Strategic value** (using it at the right time = advantage)

**Examples from popular games:**
- **Overwatch:** Tracer's Blink (teleport forward, 3 charges)
- **League of Legends:** Flash (teleport, 5-minute cooldown)
- **Valorant:** Jett's Dash (quick forward movement, 2 charges that refill on kills)

### Our Game's Abilities

**Rogue Abilities:**
1. **Dash** - Quick forward movement (escape/chase tool)
2. **Smoke Grenade** - Vision-blocking cloud (consumable, purchased with Tokens)

**Guardian Abilities:**
1. **Taser** - Short-range stun (stops Rogue for 2 seconds)
2. **Search Drone** - Reveals nearby Rogues on minimap (intel tool)

### Design Philosophy: Rock-Paper-Scissors

**Ideal ability balance:**
- Rogue Dash counters Guardian Taser (dash away before being tased)
- Guardian Drone counters Rogue Stealth (reveals hiding spots)
- Smoke Grenade counters Drone (blocks vision even if detected)

**Why this matters:**
- Creates counterplay ("They used Drone, so I'll use Smoke")
- Rewards game knowledge ("I know they just dashed, so I can safely chase for 10 seconds")

---

## Part 2: Cooldown Systems Fundamentals

### Why Cooldowns Exist

**Without cooldowns:**
- Player spams Dash 100 times → Zooms across map instantly
- Player spams Taser → Enemy permanently stunned (can't play)
- No strategic decision-making ("Just use it always")

**With cooldowns:**
- Each use is precious (save it for critical moments)
- Timing matters ("Do I Dash now or wait for a better opportunity?")
- Counterplay exists ("Their Dash is on cooldown, I can chase now")

### Cooldown Length Balancing

**Short cooldowns (2-5 seconds):**
- Abilities are part of core gameplay loop (used constantly)
- Examples: Mobility skills, basic crowd control
- **Risk:** Can feel spammy if too strong

**Medium cooldowns (10-15 seconds):**
- Abilities are tactical decisions (used 4-6 times per minute)
- Examples: Escape tools, damage abilities
- **Sweet spot for our game**

**Long cooldowns (30+ seconds):**
- Abilities are game-changing (ultimate abilities)
- Examples: Team-wide buffs, area denial
- **Use sparingly** (only for very powerful effects)

**Our ability cooldowns:**
- **Dash:** 10 seconds (use ~6 times/minute)
- **Taser:** 5 seconds (more frequent since it requires close range)
- **Drone:** 30 seconds (powerful intel, rare usage)
- **Smoke Grenade:** No cooldown (consumable, limited by Token cost)

---

## Part 3: Building the Dash Ability (Rogue)

### What It Does

**Effect:** Propels player forward rapidly for 0.3 seconds in their movement direction.

**Why Rogues need it:**
- Escape tool (when Guardian chases)
- Vault infiltration (dash through dangerous hallways)
- Drop-off sprint (last-second delivery under fire)

### Physics Approach

**How to move a player instantly:**

**Option A: Teleport (Bad)**
- Set `HumanoidRootPart.CFrame` to new position
- Pros: Instant
- Cons: Looks glitchy, can clip through walls

**Option B: BodyVelocity (Good)**
- Apply temporary velocity force
- Pros: Smooth movement, respects physics
- Cons: Can be interrupted by obstacles

**Recommendation: Use BodyVelocity** (or its modern equivalent, `LinearVelocity`)

### Implementation Concepts

#### A. Input Detection (Client-Side)

**How do players activate Dash?**

**Options:**
1. Dedicated keybind (e.g., press Q)
2. Double-tap a movement key (e.g., W+W quickly)
3. Mouse button (e.g., right-click)

**For learning: Use a simple keybind (Q key)**

**Roblox API to research:**
- `UserInputService.InputBegan` event
- `Enum.KeyCode.Q` (how to detect specific keys)
- How to check if player is on mobile (use a button instead of keyboard)

#### B. Direction Calculation

**Challenge:** Which direction should the Dash go?

**Options:**
1. **Camera direction** (where you're looking)
2. **Movement direction** (where you're walking—W/A/S/D)
3. **Character forward** (where your character model faces)

**Best for Dash: Movement direction**

**Why?**
- Intuitive (walking forward + Dash = move forward fast)
- Works with strafing (walking sideways + Dash = dodge sideways)

**Your learning task:**
- Research `Humanoid.MoveDirection` (gives a unit vector of current movement)
- Learn how to convert this to a world-space direction

#### C. Applying the Force (Server-Side)

**After client sends "I want to Dash" RemoteEvent:**

```
Server validates:
1. Is player a Rogue? (Guardians can't Dash)
2. Is Dash off cooldown? (check timestamp)
3. Is player alive? (can't Dash while dead)
4. Is player holding Brainrot? (Dash disabled when carrying—design choice)

If valid:
1. Get player's movement direction
2. Create a BodyVelocity (or LinearVelocity) in HumanoidRootPart
3. Set Velocity to (Direction × DashSpeed)
   - DashSpeed = 100 studs/second (tune this)
4. Destroy the BodyVelocity after 0.3 seconds
5. Set cooldown timestamp
6. Send feedback to client (play sound, visual effect)
```

### Balancing Dash

**Key tuning variables:**

| Variable | Low Value | High Value | Sweet Spot |
|----------|-----------|------------|------------|
| **Dash Speed** | 50 studs/s (weak) | 200 studs/s (overpowered) | 80-120 studs/s |
| **Duration** | 0.1s (barely noticeable) | 1s (too long) | 0.3s |
| **Cooldown** | 5s (spammable) | 20s (rarely useful) | 10s |

**Your testing exercise:**
1. Set Dash speed to 50 → Test → Does it feel impactful?
2. Set it to 150 → Test → Is it too strong (escape every time)?
3. Find the value where "Dash helps, but doesn't guarantee escape"

---

## Part 4: Building the Taser Ability (Guardian)

### What It Does

**Effect:** Stuns target Rogue for 2 seconds (freezes movement, disables abilities).

**Why Guardians need it:**
- Stops fleeing Rogues (catch up to them)
- Prevents Dash escape (stun them before they can react)
- Skillful play reward (landing Taser at right moment = elimination)

### Range-Based Abilities

**Unlike Dash (self-targeted), Taser targets another player.**

**Design decision: How to target?**

**Option A: Auto-target (closest enemy)**
- Easy to use (just press button)
- No skill expression (removes aiming challenge)

**Option B: Aimed (raycast from camera)**
- Skill-based (need to aim accurately)
- Can miss (feels bad if you misclick)

**Option C: Range-based (affects whoever is close)**
- Medium skill (need to position yourself near target)
- Forgiving (don't need perfect aim)

**Recommendation: Option C (range-based)**

**Implementation:**
- When Taser activated, check for Rogue players within 10 studs
- If found, apply stun to the closest one

### Stun Mechanic

**How to freeze a player:**

**Approach:**
```
1. Set Humanoid.WalkSpeed = 0 (can't move)
2. Set Humanoid.JumpPower = 0 (can't jump)
3. Store original values (to restore later)
4. Wait 2 seconds
5. Restore original WalkSpeed and JumpPower
```

**Additional polish:**
- Disable their ability inputs (ignore RemoteEvents while stunned)
- Play a visual effect (electricity particles around character)
- Play audio (electric zap sound)

### Server-Side Validation

**When Guardian activates Taser:**

```
Server checks:
1. Is player a Guardian?
2. Is Taser off cooldown?
3. Is player alive?

If valid:
1. Find all Rogue players within 10-stud radius
2. Sort by distance (closest first)
3. Select the closest Rogue
4. Validate: Is Rogue alive? Not already stunned?
5. Apply stun effect
6. Set Taser cooldown
7. Send feedback to both players (zap effect, UI notification)
```

### Counterplay Design

**Without counterplay:**
- Guardian just camps near Vault entrance
- Tases every Rogue who enters
- Game becomes unfun for Rogues

**With counterplay:**
- Rogue can Dash BEFORE being tased (if they react fast)
- Rogue can use Smoke Grenade to hide (Guardian can't find them to Taser)
- Multiple Rogues can coordinate (Guardian can only Taser one)

**Balancing question:**
"If a Guardian and Rogue meet in a hallway, who should win?"

**Answer:** Depends on:
- If Guardian has Taser ready → Guardian wins (60% win rate)
- If Taser on cooldown → Even fight (50/50)
- If Rogue has Dash ready → Rogue escapes (70% escape rate)

---

## Part 5: Building the Search Drone (Guardian)

### What It Does

**Effect:** Reveals Rogue positions on minimap for 5 seconds within a 100-stud radius.

**Why Guardians need it:**
- Intel tool (find hidden Rogues)
- Patrol efficiency (don't have to manually search every room)
- Coordination (team knows where threats are)

### Reveal Mechanic

**How to "reveal" a player:**

**Option A: Make them glow (3D world effect)**
- Add a `Highlight` instance to their character
- Set OutlineColor to red
- Remove after 5 seconds

**Option B: Minimap marker (UI-based)**
- Send their position to all Guardians
- Show a red dot on the minimap
- Update position every 0.5 seconds for 5 seconds

**Recommendation: Both (maximum clarity)**

### Area of Effect (AoE) Abilities

**Concept:** Abilities that affect a circular/spherical area.

**Implementation approach:**

```
When Drone activated:
1. Get Guardian's current position (HumanoidRootPart.Position)
2. Find all Rogue players in the game
3. For each Rogue:
   a. Calculate distance from Guardian
   b. If distance < 100 studs:
      - Add Highlight to their character
      - Send position data to all Guardians (for minimap)
4. Wait 5 seconds
5. Remove all Highlights
6. Set cooldown (30 seconds)
```

**Your learning task:**
- Research how to calculate distance between two 3D points
- Formula: `(Position1 - Position2).Magnitude`

### Balancing a Long-Cooldown Ability

**Why 30 seconds is appropriate:**
- Drone is VERY powerful (wallhack for 5 seconds)
- Should be rare (used ~2 times per minute at most)
- Guardians must choose when to use it ("Do I Drone now or save it for when I hear an alarm?")

**Tuning variables:**

| Variable | Low Value | High Value | Recommended |
|----------|-----------|------------|-------------|
| **Range** | 50 studs (small) | 200 studs (entire map) | 100 studs |
| **Duration** | 2 seconds (barely useful) | 10 seconds (overpowered) | 5 seconds |
| **Cooldown** | 15s (spammable) | 60s (rarely used) | 30s |

---

## Part 6: Building Smoke Grenade (Rogue Consumable)

### What It Does

**Effect:** Creates a vision-blocking cloud for 5 seconds.

**Why it's a consumable (not cooldown-based):**
- Creates economic decision ("Spend 50 Tokens for 3 grenades?")
- More powerful than cooldown abilities (can use 3 in a row if you bought them)
- Risk/reward (waste a grenade = wasted Tokens)

### Consumable vs. Cooldown Design

**Cooldowns:**
- Regenerate automatically over time
- No resource cost
- Example: Dash, Taser, Drone

**Consumables:**
- Must be purchased with Tokens
- Limited quantity (run out after X uses)
- Example: Smoke Grenade, Health Potions

**Design philosophy:**
- Cooldown abilities = core gameplay (everyone has them)
- Consumables = advanced tactics (optional power spike for skilled players)

### Implementation Concepts

#### A. Inventory System

**How to track grenades owned:**

**Store in DataStore:**
```lua
PlayerData = {
    Tokens = 500,
    Consumables = {
        SmokeGrenades = 3  ← Tracks owned grenades
    }
}
```

**When player uses grenade:**
1. Check: Do they have SmokeGrenades > 0?
2. If yes: Spawn smoke effect, decrement count by 1
3. If no: Show error message ("No grenades! Purchase from shop")

#### B. Projectile Spawning

**How to "throw" the grenade:**

**Simple approach (MVP):**
- Don't actually throw it (no physics)
- Just spawn smoke at a position 8 studs in front of player
- Instant spawn (no travel time)

**Advanced approach (post-MVP):**
- Create a Part (the grenade model)
- Apply BodyVelocity (throw arc)
- When it lands, spawn smoke
- More realistic but way more complex

**For learning: Use the simple approach**

#### C. Vision Blocking Effect

**How to create "smoke" visually:**

**Approach:**
1. Create a large Part (15×15×15 studs)
2. Set Material to "ForceField" or "Glass"
3. Set Color to gray/white
4. Set Transparency to 0.7 (semi-transparent)
5. Add a ParticleEmitter (smoke particles rising)
6. Set CanCollide to false (players can walk through)
7. Destroy after 5 seconds

**Does it ACTUALLY block vision?**
- No (Roblox doesn't support true volumetric fog easily)
- It's a visual cue: "You can't see clearly through this"
- Good players will understand: "Don't shoot through smoke, you'll probably miss"

**For MVP:** Visual-only is fine. Post-MVP, you could disable raycasts through smoke (more complex).

---

## Part 7: Cooldown UI Design

### Why Visual Cooldowns Matter

**Without UI:**
- Player presses Q (Dash)
- Nothing happens (still on cooldown)
- Player spam-presses Q ("Is it broken?")
- Frustration

**With UI:**
- Player sees "Dash: 7s" on screen
- Knows exactly when it's available
- Can plan next move ("In 7 seconds I'll Dash to safety")

### UI Elements to Display

**For each ability, show:**

1. **Icon** (image representing the ability)
2. **Cooldown timer** (e.g., "8.5s" counting down)
3. **Visual state:**
   - Available: Full color, glowing
   - On cooldown: Grayed out, timer overlay

**Layout recommendation:**
- Bottom-center of screen (near character)
- Horizontal row of ability icons
- Example: `[Dash: Ready] [Grenade: x3]`

### Implementation Approach (Client-Side)

**Create a ScreenGui:**
```
Structure:
StarterGui
└─ AbilityUI (ScreenGui)
   └─ AbilitiesFrame (Frame)
      ├─ DashButton (ImageButton)
      │  ├─ Icon (ImageLabel)
      │  └─ CooldownText (TextLabel) ← "5.2s"
      └─ GrenadeButton (ImageButton)
         ├─ Icon (ImageLabel)
         └─ CountText (TextLabel) ← "x3"
```

**Updating the UI:**

**When ability is used:**
1. Server sends RemoteEvent to client: `AbilityUsed("Dash", cooldownDuration)`
2. Client LocalScript receives event
3. Sets CooldownText visible and starts countdown

**Countdown logic:**
```
while cooldownRemaining > 0 do
    cooldownText.Text = string.format("%.1f", cooldownRemaining)
    wait(0.1)  -- Update 10 times per second
    cooldownRemaining = cooldownRemaining - 0.1
end
cooldownText.Visible = false  -- Hide when ready
```

**Your learning exercise:**
- Research `string.format()` (how to display numbers with decimals)
- Learn how to create ImageButtons (clickable UI elements)
- Understand the difference between LocalScript (for UI) and Script (for server logic)

---

## Part 8: Server-Side Cooldown Enforcement

### The Security Problem

**Client-side cooldowns are NOT secure:**

**Exploit scenario:**
```
1. Hacker modifies client LocalScript
2. Sets cooldown to 0 seconds
3. Spam-activates ability every 0.1 seconds
4. If server doesn't validate, they get infinite Dashes
```

### The Solution: Server Timestamps

**Store cooldown data on the server:**

```lua
-- In ServerScriptService
local playerCooldowns = {}  -- Table storing userId → {Dash = timestamp, Taser = timestamp, ...}

function canUseAbility(player, abilityName, cooldownDuration)
    local userId = player.UserId

    -- Initialize if new player
    if not playerCooldowns[userId] then
        playerCooldowns[userId] = {}
    end

    -- Get last use time
    local lastUsed = playerCooldowns[userId][abilityName] or 0
    local currentTime = tick()

    -- Check if enough time has passed
    if (currentTime - lastUsed) >= cooldownDuration then
        -- Ability is ready
        playerCooldowns[userId][abilityName] = currentTime  -- Update timestamp
        return true
    else
        -- Still on cooldown
        return false
    end
end
```

**When RemoteEvent fires:**
```lua
RemoteEvent.OnServerEvent:Connect(function(player, abilityName)
    if abilityName == "Dash" then
        if canUseAbility(player, "Dash", 10) then
            -- Execute Dash
        else
            -- Ignore (or send error to client)
        end
    end
end)
```

**Your learning task:**
- Understand Lua tables (how to use them as dictionaries)
- Research `tick()` function (returns current time in seconds)
- Learn about `or` operator for default values (`lastUsed or 0`)

---

## Part 9: Ability Interaction Rules

### Dash + Brainrot Interaction

**Design question:** Should Rogues be able to Dash while holding Brainrot?

**Option A: Yes, allow it**
- Pros: Rogues can escape even when slowed
- Cons: Makes Brainrot delivery too easy (Dash directly to Drop-off)

**Option B: No, disable Dash when holding Brainrot**
- Pros: Forces Rogues to play carefully (can't just Dash away)
- Cons: Feels restrictive ("Why can't I use my ability?")

**Recommended: Option B**

**Why?**
- Brainrot should be high-risk (you're vulnerable)
- Dash would remove most of the risk
- Creates interesting choice: "Drop Brainrot, Dash to safety, then come back for it?"

**Implementation:**
```
In Dash validation:
    if player has BrainrotTool in Character or Backpack then
        return false  -- Can't Dash
    end
```

### Stun + Ability Blocking

**When a Rogue is tased (stunned for 2 seconds):**

**They should NOT be able to:**
- Use Dash
- Use Smoke Grenade
- Shoot weapon

**Implementation:**
- Add a "Stunned" attribute to the character: `character:SetAttribute("Stunned", true)`
- In ALL ability RemoteEvent handlers, check this first:
  ```lua
  if character:GetAttribute("Stunned") then
      return  -- Ignore ability request
  end
  ```

### Layering Multiple Effects

**What if multiple abilities affect the same player?**

**Example scenario:**
1. Rogue is holding Brainrot (WalkSpeed = 10)
2. Rogue gets tased (WalkSpeed = 0)
3. Taser expires after 2 seconds
4. **What should WalkSpeed return to?**

**Answer:** Back to the Brainrot debuff (10), not normal speed (16)

**Implementation strategy:**
- Use a "modifiers stack" (store all active effects)
- When an effect expires, recalculate WalkSpeed based on remaining effects

**For MVP:** Keep it simple—don't allow multiple effects to stack. If Rogue is stunned, they can't be affected by other abilities.

---

## Part 10: Audio and Visual Feedback

### Why Feedback Is Critical

**Abilities should FEEL powerful.**

**Without feedback:**
- Player presses Q (Dash)
- They move forward slightly faster
- "Did it work? I barely noticed"

**With feedback:**
- Player presses Q
- **WHOOSH** sound plays
- Particle trail appears behind them
- Screen shakes slightly
- Camera FOV increases briefly (sense of speed)
- "That felt AWESOME!"

### Layers of Feedback

**For Dash:**

1. **Audio:**
   - Wind whoosh sound (loud, directional)
   - Plays at character position

2. **Visual (on character):**
   - Particle trail (streaks behind them)
   - Brief glow/flash

3. **Visual (camera):**
   - FOV increase from 70 to 80 for 0.3 seconds
   - Slight motion blur (post-MVP)

4. **Haptic (mobile/controller):**
   - Vibration pulse (advanced)

**For Taser:**

1. **Audio:**
   - Electric zap sound (sharp, high-pitched)

2. **Visual (on victim):**
   - Blue electric particles around body
   - Character shakes/jitters

3. **Visual (on attacker):**
   - Taser gun emits blue beam toward target

**Your implementation task:**
- Create Sound objects in the ability Tools/Parts
- Use `:Play()` when ability activates
- Add ParticleEmitters that `:Emit()` bursts on use

---

## Part 11: Testing Your Abilities

### Solo Testing Checklist

**Test each ability alone first:**

1. **Dash:**
   - [ ] Press Q → You move forward quickly
   - [ ] Try dashing 3 times in a row → Should only work once (cooldown blocks)
   - [ ] Grab Brainrot → Try to Dash → Should fail (disabled when holding)

2. **Taser:**
   - [ ] Stand near a dummy NPC (create a test character)
   - [ ] Press E (or assigned key) → Dummy freezes
   - [ ] Wait 2 seconds → Dummy unfreezes

3. **Drone:**
   - [ ] Activate Drone → Look for Highlight on nearby Rogues
   - [ ] Wait 5 seconds → Highlights disappear
   - [ ] Try to use again immediately → Should fail (30s cooldown)

4. **Smoke Grenade:**
   - [ ] Purchase 3 from shop → Check your inventory UI (should show "x3")
   - [ ] Use grenade → Smoke spawns, inventory shows "x2"
   - [ ] Use 3 times total → Inventory shows "x0"
   - [ ] Try to use again → Error message ("No grenades")

### Multiplayer Testing Checklist

**Test with 1-2 friends:**

5. **Dash vs. Taser:**
   - [ ] Guardian tries to Taser a Rogue
   - [ ] Rogue Dashes away at the last moment
   - [ ] Does Rogue escape? (Should be possible with good timing)

6. **Drone reveal:**
   - [ ] Rogue hides in a building
   - [ ] Guardian activates Drone
   - [ ] Does Rogue get Highlighted? Do Guardians see them on minimap?

7. **Smoke blocking:**
   - [ ] Rogue throws Smoke between themselves and Guardian
   - [ ] Guardian tries to shoot through smoke
   - [ ] Does it feel harder to hit? (Visual obstruction test)

---

## Part 12: Balancing Through Playtesting

### Questions to Ask During Testing

**For Dash:**
- Does it feel impactful? (Should feel like a meaningful burst)
- Can you escape from combat reliably? (Should be ~70% success if used well)
- Is the cooldown too punishing? (Should be usable 5-6 times in a 1-minute chase)

**For Taser:**
- Can you land it on moving targets? (Should require positioning skill)
- Is 2-second stun long enough to catch up? (Guardian should close distance significantly)
- Does it feel unfair to Rogues? (Should be counterable with Dash)

**For Drone:**
- Does it reveal too much information? (Should show positions, not give wallhacks forever)
- Is 30-second cooldown appropriate? (Should be a strategic decision, not spammable)

**For Smoke Grenade:**
- Do players actually buy them? (If no one buys, price is too high OR ability is useless)
- Is 50 Tokens a fair price for 3 uses? (Should be affordable after 1 successful heist)

### Tuning Based on Feedback

**Common issues and fixes:**

| Problem | Solution |
|---------|----------|
| "Dash is too weak" | Increase speed (100 → 120) OR reduce cooldown (10s → 8s) |
| "Taser is unfair" | Reduce stun duration (2s → 1.5s) OR increase cooldown (5s → 7s) |
| "Drone is useless" | Increase range (100 → 150 studs) OR increase duration (5s → 8s) |
| "No one uses Smoke" | Reduce price (50 → 30 Tokens) OR increase smoke size |

---

## Part 13: Skills You're Learning

### Programming Concepts:
- **Time-based systems** (cooldowns, durations)
- **Input handling** (detecting keypresses beyond mouse clicks)
- **State machines** (is ability ready? on cooldown? disabled?)
- **Data persistence** (storing consumable counts in DataStore)

### Roblox-Specific Skills:
- BodyVelocity/LinearVelocity (physics manipulation)
- Highlight instances (visual effects)
- UserInputService (keyboard/mobile input)
- Area-of-effect calculations (finding players in radius)

### Game Design Skills:
- **Ability balancing** (power vs. cooldown tradeoffs)
- **Counterplay design** (every ability has a counter)
- **Economic integration** (consumables tie into Token system)
- **Feedback design** (making abilities feel powerful)

---

## Part 14: Your Assignment

### Build All 4 Abilities (Week 4 Goal)

**What to deliver:**

1. **Dash (Rogue ability):**
   - Q key activates (or mobile button)
   - Propels forward using BodyVelocity
   - 10-second cooldown (server-enforced)
   - Disabled when holding Brainrot
   - Visual trail + audio feedback

2. **Taser (Guardian ability):**
   - E key activates
   - Affects closest Rogue within 10 studs
   - Stuns for 2 seconds (freezes movement + blocks abilities)
   - 5-second cooldown
   - Electric particle effect

3. **Search Drone (Guardian ability):**
   - R key activates
   - Reveals Rogues within 100 studs
   - Adds Highlight for 5 seconds
   - Shows on minimap (if you built one in Tutorial 5 early)
   - 30-second cooldown

4. **Smoke Grenade (Rogue consumable):**
   - Purchasable from shop (50 Tokens for 3)
   - G key activates (uses 1 charge)
   - Spawns smoke cloud 8 studs ahead
   - Lasts 5 seconds
   - Inventory UI shows remaining count

5. **Cooldown UI:**
   - Shows all abilities with icons
   - Displays cooldown timers (countdown in seconds)
   - Grays out icons when on cooldown
   - Shows grenade count ("x3")

**Testing criteria:**
- All abilities work in multiplayer (tested with 2+ players)
- Cooldowns prevent spam (server-validated)
- Abilities can counter each other (Dash escapes Taser, Drone finds hidden Rogues, Smoke blocks vision)
- UI accurately reflects ability states

### Bonus Challenges:

1. **Add ability sound effects:**
   - Unique sounds for each ability (whoosh, zap, drone beep, smoke hiss)
   - Volume balancing (not too loud/quiet)

2. **Create ability combos:**
   - Rogue uses Smoke + Dash (escape through smoke)
   - Guardian uses Drone + Taser (find target, then stun)
   - Track "combo bonuses" (award extra Tokens for skillful plays)

3. **Implement ability upgrade shop items:**
   - "Dash Cooldown Reduction" (10s → 8s) for 500 Tokens
   - "Taser Range Increase" (10 → 15 studs) for 400 Tokens

---

## Resources for Deeper Learning

### Roblox API Documentation:
- **UserInputService** - Input handling beyond mouse
- **BodyVelocity** - Applying physics forces
- **Highlight** - Visual emphasis on objects
- **tick()** - Timestamp function

### Game Design Reading:
- **"Designing Cooldowns in MOBAs"** (League of Legends design articles)
- **"Overwatch Ability Design Philosophy"** (GDC talk)

### YouTube Tutorials:
- "How to Make a Dash Ability in Roblox"
- "Creating Cooldown Systems"
- "Advanced Input Handling (Mobile + PC)"

---

## Next Tutorial Preview

In **Tutorial 5: UI/UX Design & Player Feedback**, you'll learn:
- Creating comprehensive HUD elements (health, Tokens, team scores)
- Shop GUI implementation (buying upgrades and consumables)
- Notification system (popups for important events)
- Minimap creation (showing positions and objectives)
- Visual polish (making the game feel professional)

**Before starting Tutorial 5:**
- All 4 abilities should be functional and balanced
- Cooldown UI should be working
- Abilities should feel satisfying to use (good feedback)

---

## Final Thoughts

**Abilities are what separate good games from great games.** They add depth, skill expression, and memorable moments.

**Focus on feel over complexity.** A simple Dash that feels amazing is better than a complex teleport system that feels clunky.

**Balance through iteration.** You won't get cooldown values perfect on the first try. Playtest extensively, watch how players use abilities, and adjust.

**Remember the core loop.** Abilities exist to enhance the heist gameplay, not replace it. If players are just using Dash for fun instead of stealing Brainrot, the abilities are too distracting.

You're 4 weeks into a 6-week MVP plan—keep up the excellent progress! 🚀⚡
