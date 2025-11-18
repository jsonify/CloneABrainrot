# Tutorial 2: Understanding the Core Game Loop

## Learning Objectives

By the end of this tutorial, you will understand:
- What a "game loop" is and why it's the most important system in your game
- How to design item pickup/drop mechanics
- Server-client architecture (the foundation of multiplayer games)
- Game balance through speed debuffs
- Economy design (how players earn and spend resources)
- The drop-on-death mechanic and its strategic implications

---

## Part 1: What is a Core Game Loop?

### Definition

A **game loop** is the repeatable sequence of actions that players perform over and over. It's the fundamental "gameplay cycle."

**Examples from popular games:**
- **Minecraft:** Mine resources → Craft tools → Build structures → Repeat
- **Fortnite:** Land → Loot → Fight → (Win or die and queue again) → Repeat
- **Cookie Clicker:** Click cookie → Buy upgrade → Generate more cookies → Repeat

### Our Game's Core Loop

**For Rogues:**
```
Spawn at HQ →
Travel to Vault →
Grab Brainrot (risky!) →
Evade/Fight Guardians →
Deliver to Drop-off →
Earn Tokens →
Buy Upgrades →
Repeat (with better gear)
```

**For Guardians:**
```
Spawn at HQ →
Patrol Vault area →
Detect Rogue heist →
Chase/Combat Rogue →
Eliminate them OR recover dropped Brainrot →
Earn Tokens →
Buy Upgrades →
Repeat (better equipped to defend)
```

### Why This Loop Works

**Tension and release:**
- **Tension:** Holding Brainrot (you're vulnerable, valuable target)
- **Release:** Successfully delivering it (dopamine hit, reward)

**Skill progression:**
- New players complete the loop slowly (die a lot)
- Experienced players complete it efficiently (better routes, combat skills)

**Economic growth:**
- Each loop completion = Tokens
- Tokens = permanent upgrades
- Upgrades = better chance of completing loop next time

---

## Part 2: The Brainrot Item (Objective Object)

### Conceptual Foundation

**The Brainrot is not just a prop—it's the game's MacGuffin.**

**Design requirements:**
1. Must be EASY to pick up (no complex interactions)
2. Must be OBVIOUS when someone has it (visual clarity)
3. Must CREATE VULNERABILITY (risk/reward)
4. Must be RECOVERABLE if dropped (keeps gameplay flowing)

### Roblox Concept: Tools vs. Models

**Two approaches to making "items" in Roblox:**

#### Option A: Tool Object
- **What it is:** A Roblox `Tool` that goes into a player's Backpack
- **Pros:**
  - Automatically handles equipping/unequipping
  - Shows up in the player's hotbar
  - Easy to detect if player has it (`Character:FindFirstChildOfClass("Tool")`)
- **Cons:**
  - Players can drop it manually (press Backspace)—need to disable this
  - Looks like a weapon (might confuse players)

#### Option B: Model with Weld
- **What it is:** A Model that attaches to the player's character using a `Weld`
- **Pros:**
  - Full control over attachment position (e.g., appears above player's head)
  - Can't be dropped accidentally
- **Cons:**
  - More complex scripting (you handle everything manually)
  - Harder to detect ownership

**For learning: Use Option A (Tool).** It's simpler and teaches you Roblox's built-in inventory system.

### Your Learning Exercise: Proximity Interaction

**Challenge:** How do you let players pick up the Brainrot when they're near it?

**Roblox Solution: ProximityPrompt**
- A UI element that appears when a player is close to an object
- Shows "Press E to Pick Up" (or custom text)
- Fires an event when the player presses the key

**What to research:**
1. How to insert a `ProximityPrompt` into a Part
2. Properties to set:
   - `ObjectText` (what it says, e.g., "Brainrot Item")
   - `ActionText` (what to do, e.g., "Steal")
   - `MaxActivationDistance` (how close you need to be)
   - `RequiresLineOfSight` (can you activate through walls?)

3. How to script the `Triggered` event (what happens when E is pressed)

**Conceptual question to answer:**
"Should the ProximityPrompt work for EVERYONE or only for Rogues?"
- **Answer:** Only Rogues (Guardians shouldn't steal their own vault!)
- **How to check:** In your script, validate `player.Team.Name == "Rogues"` before allowing pickup

---

## Part 3: Server-Authoritative Design (Critical Concept!)

### The Problem: Trust Issues

**In multiplayer games, you CANNOT trust the client (the player's computer).**

**Why?**
- Players can use exploits to modify their client-side code
- They could say "I picked up the Brainrot" without being near it
- They could say "I delivered it" without going to the Drop-off

**Example of what could go wrong:**
```
Bad approach (client-authoritative):
1. Player presses E near Brainrot (on their computer)
2. Their client script says "I have the item now"
3. Their client gives them the speed debuff
4. Their client awards them Tokens when they reach Drop-off

Problem: A hacker could skip steps 2-3 and just award themselves Tokens!
```

### The Solution: Server Authority

**The server (Roblox's game server) is the source of truth.**

**Good approach (server-authoritative):**
```
1. Player presses E (CLIENT-SIDE: triggers ProximityPrompt)
2. Client sends a message to SERVER: "I want to pick up Brainrot"
3. SERVER validates:
   - Is player close enough to Brainrot? (check distance)
   - Is player on Rogues team?
   - Is Brainrot currently available (not already taken)?
4. If valid, SERVER gives player the Tool
5. SERVER applies speed debuff
6. SERVER tells all other clients: "This player has Brainrot now" (so everyone sees it)
```

**Key principle:** The client ASKS for permission, the server DECIDES and EXECUTES.

### Roblox Implementation: RemoteEvents

**What are RemoteEvents?**
- Communication channels between client and server
- Like a walkie-talkie: Client says something, Server hears it (or vice versa)

**Two types:**
1. **RemoteEvent:** Client → Server or Server → Client (one-way message)
2. **RemoteFunction:** Client asks Server a question, Server responds (two-way)

**For this game, use RemoteEvents.**

**Where to put them:**
- Create a `RemoteEvent` in `ReplicatedStorage`
- Name it clearly (e.g., `PickupBrainrotEvent`, `DeliverBrainrotEvent`)

**Your research task:**
1. Look up how to `FireServer()` from a LocalScript (client)
2. Look up how to connect to `OnServerEvent` in a ServerScript
3. Learn how to pass data (e.g., `FireServer(player, itemName)`)

---

## Part 4: Speed Debuff (Balancing the Item)

### The Design Problem

**Without a debuff:**
- Rogue grabs Brainrot → Sprints at full speed → Delivers it in 20 seconds
- Guardians can't catch them (game is too easy for Rogues)

**With a debuff:**
- Rogue grabs Brainrot → Slowed to 60% speed → Takes 40 seconds to deliver
- Guardians can catch up (game is balanced)

### Humanoid.WalkSpeed

**Roblox Concept:**
- Every player character has a `Humanoid` object
- The `WalkSpeed` property controls movement speed (default is 16 studs/second)

**Your experimentation exercise:**
1. In a test game, find your character's Humanoid
2. Set `WalkSpeed = 32` (you run super fast)
3. Set `WalkSpeed = 8` (you move slowly)
4. Find the right value for "slowed but not helpless" (try 10-12)

### Where to Apply the Debuff

**Critical rule:** Apply it on the SERVER, not the client.

**Why?**
- If the client applies it, a hacker can just remove it
- Server-set WalkSpeed overrides client modifications

**When to apply:**
```
When player picks up Brainrot:
1. SERVER gives player the Tool
2. SERVER sets player.Character.Humanoid.WalkSpeed = 10
3. SERVER stores the original speed (usually 16) to restore later

When player delivers/drops Brainrot:
1. SERVER removes the Tool
2. SERVER restores player.Character.Humanoid.WalkSpeed = 16
```

**Your learning challenge:**
- What happens if the player dies while slowed?
- Does the WalkSpeed reset automatically, or do you need to reset it manually?
- Test this: Pick up Brainrot → Jump off a building → Respawn → Check your speed

---

## Part 5: Token Economy Design

### What Are Tokens?

**In-game currency that players earn through gameplay and spend on upgrades.**

**NOT real money—this is purely in-game progression.**

### Economic Balance: The Core Question

**"How many Tokens should a player earn per hour of gameplay?"**

**If too high (e.g., 1000/hour):**
- Players buy all upgrades in 1 hour
- Nothing left to work toward
- Game feels "completed" too fast

**If too low (e.g., 10/hour):**
- Players grind for hours for one upgrade
- Frustrating, feels unrewarding

**Sweet spot for this game: 200-300 Tokens per hour** (for an average player)

### Token Sources (How Players Earn)

#### For Rogues:
| Action | Token Reward | Frequency |
|--------|--------------|-----------|
| Deliver Brainrot | 50 Tokens | 1-2 times per 10 minutes (if skilled) |
| Eliminate Guardian | 10 Tokens | Varies (combat-dependent) |

**Math check:**
- 2 deliveries in 10 minutes = 100 Tokens
- 3 eliminations = 30 Tokens
- **Total: 130 Tokens per 10 minutes = 780/hour** (if playing very well)

#### For Guardians:
| Action | Token Reward | Frequency |
|--------|--------------|-----------|
| Recover dropped Brainrot | 25 Tokens | 1-3 times per 10 minutes |
| Eliminate Rogue (normal) | 10 Tokens | 2-4 times per 10 minutes |
| Eliminate Rogue (carrying Brainrot) | 25 Tokens | 1 time per 10 minutes |

**Math check:**
- 2 recoveries = 50 Tokens
- 3 normal eliminations = 30 Tokens
- 1 high-value elimination = 25 Tokens
- **Total: 105 Tokens per 10 minutes = 630/hour** (if playing well)

**Balance goal:** Both teams earn roughly the same when playing effectively.

### Token Sinks (How Players Spend)

**Permanent upgrades (prices should increase with power):**
- Speed Boost +5% → 200 Tokens
- Health Boost +10 HP → 300 Tokens
- Weapon Damage +5% → 400 Tokens

**Consumables (repeatable purchases):**
- Smoke Grenade (x3) → 50 Tokens
- Health Pack → 30 Tokens

**Luxury items (long-term goals):**
- Cosmetic skins → 1,000+ Tokens
- Emotes → 500 Tokens

**Why this structure?**
- New players can afford small upgrades quickly (good early-game feel)
- Veterans have expensive goals to work toward (retention)
- Consumables create interesting spending decisions ("Save for upgrade or buy grenades now?")

---

## Part 6: DataStore (Saving Player Data)

### The Problem: Memory Loss

**Without data persistence:**
- Player earns 500 Tokens
- Player leaves the game
- Player rejoins → They have 0 Tokens (progress lost!)

**With DataStore:**
- Player earns 500 Tokens → Saved to Roblox's cloud
- Player leaves
- Player rejoins → Data loads, they have 500 Tokens

### Roblox Concept: DataStoreService

**What it is:**
- Roblox's built-in database system
- Stores key-value pairs (e.g., `Player_12345 → {Tokens: 500, Upgrades: {...}}`)
- Automatically syncs across servers

**Important limitations:**
- Can only read/write from SERVER scripts (not client)
- Has rate limits (can't save every second)
- Data can take a moment to load (need to handle this)

**Your research topics:**
1. How to `GetAsync()` data (load player's saved data)
2. How to `SetAsync()` data (save player's current data)
3. How to handle new players (they have no saved data yet—need default values)

### Data Structure Design

**What to save:**
```lua
PlayerData = {
    Tokens = 0,
    Upgrades = {
        SpeedBoost = 0,  -- Number of times purchased
        HealthBoost = 0,
        DamageBoost = 0
    },
    Consumables = {
        SmokeGrenades = 0
    },
    Stats = {
        TotalDeliveries = 0,
        TotalEliminations = 0
    }
}
```

**What NOT to save:**
- Current health (resets on rejoin anyway)
- Current position (always spawn at HQ)
- Equipped items (temporary state)

**Why this structure?**
- Easy to add new data fields later
- Clear organization (upgrades vs. consumables vs. stats)
- Small data size (DataStore has size limits)

---

## Part 7: Drop-on-Death Mechanic

### Why It Exists

**Game design principle:** High-value items should be contestable.

**Without drop-on-death:**
- Rogue grabs Brainrot
- Guardian eliminates them
- Brainrot disappears
- Result: No one wins (frustrating for both teams)

**With drop-on-death:**
- Rogue grabs Brainrot
- Guardian eliminates them
- Brainrot drops on the ground
- Guardian can recover it (rewards good play!)
- OR another Rogue can grab it (keeps heist alive)

**This creates emergent gameplay:** Multiple Rogues might coordinate ("You grab it, if you die, I'll pick it up!")

### Implementation Concepts

#### A. Detecting Death

**Roblox Concept: Humanoid.Died event**
- Fires when a player's health reaches 0
- Perfect place to check "were they holding Brainrot?"

**Your learning exercise:**
1. Connect to the `Died` event on a player's Humanoid
2. When it fires, check their Character/Backpack for the Brainrot Tool
3. If found, proceed to drop it

#### B. Spawning the Dropped Item

**What you need to do:**
1. Get the player's death position (`Character.HumanoidRootPart.Position`)
2. Create a new Brainrot Part/Model at that position
3. Add a ProximityPrompt (so it can be picked up again)
4. Add visual effects (glowing, particles) so it's easy to find

**Design decision:**
- Should the dropped Brainrot be visible to everyone or only to Guardians?
- **Recommendation:** Everyone (keeps Rogue teammates engaged—they might try to recover it)

#### C. Recovery vs. Re-pickup

**Two different interactions:**

**Guardian Recovery:**
- Guardian activates ProximityPrompt
- Brainrot is destroyed (not picked up)
- Guardian earns 25 Tokens
- New Brainrot spawns in Vault after 15 seconds

**Rogue Re-pickup:**
- Rogue activates ProximityPrompt
- Rogue picks up the dropped Brainrot (continues the heist)
- Speed debuff re-applies
- No Token reward (they're continuing an existing heist)

**Your implementation challenge:**
- How do you differentiate these two interactions?
- Hint: Check `player.Team` when ProximityPrompt is triggered
- If Guardian → Recovery logic
- If Rogue → Re-pickup logic

---

## Part 8: Delivery System (Cash-In Point)

### The Final Step

**Delivery is the "win condition" of each loop iteration.**

**What needs to happen:**
1. Player with Brainrot reaches the Drop-off Site
2. Activates the Drop-off interaction (ProximityPrompt)
3. Server validates they have the Brainrot Tool
4. Server removes the Brainrot from player
5. Server awards 50 Tokens
6. Server removes speed debuff
7. Server spawns new Brainrot in Vault after 15 seconds
8. Server notifies all players ("Brainrot Delivered!")

### Validation (Anti-Exploit)

**Checks to perform on the server:**

```
When player triggers Drop-off ProximityPrompt:
1. Is player on Rogues team? (Guardians can't deliver)
2. Does player currently have the Brainrot Tool equipped OR in backpack?
3. Is player's character within 10 studs of the Drop-off object? (prevent teleport exploits)

If all checks pass:
- Execute delivery
Otherwise:
- Ignore the request (potential exploit attempt)
```

**Why distance validation matters:**
- A hacker could fire the RemoteEvent from across the map
- Server must verify they're actually at the Drop-off location

**Your learning exercise:**
- Research `Vector3.Magnitude` (how to calculate distance between two positions)
- Practice checking if `(PlayerPosition - DropoffPosition).Magnitude < 10`

---

## Part 9: Respawning the Brainrot

### The Respawn Cycle

**After Brainrot is delivered or recovered, it needs to come back.**

**Design decision: How long to wait?**
- **Too short (5 seconds):** Constant chaos, no breathing room
- **Too long (60 seconds):** Boring downtime, players AFK
- **Sweet spot: 15 seconds** (Gives Guardians time to reposition, Rogues time to plan next heist)

### Implementation Approach

**Conceptual flow:**
```
1. Brainrot is delivered/recovered
2. The original Brainrot object is destroyed
3. Server starts a timer (wait 15 seconds)
4. Server creates a NEW Brainrot at the Vault spawn point
5. Server notifies all players ("Brainrot has respawned!")
```

**Your scripting challenge:**
- How do you store the original spawn position?
- Hint: Use a variable to store the Vault's Brainrot pedestal position
- When respawning, clone the original Brainrot model and place it at that position

### Visual Feedback

**Players need to KNOW when Brainrot respawns.**

**Feedback methods:**
1. **Sound effect** (plays for all players, loud alert)
2. **UI notification** ("Brainrot Available!")
3. **Visual effect** (beam of light at Vault, visible from a distance)
4. **Minimap marker** (red dot appears at Vault location)

**Why multiple feedback types?**
- Audio: Alerts players who aren't looking at screen
- Visual: Shows EXACTLY where it spawned (for new players)
- UI: Confirms the event even if you're far away

---

## Part 10: Testing Your Core Loop

### Playtesting Checklist

**Solo Testing (before friends join):**

1. **Pick up test:**
   - [ ] Can you activate the Brainrot ProximityPrompt?
   - [ ] Does the Tool appear in your inventory?
   - [ ] Does your speed decrease?

2. **Delivery test:**
   - [ ] Can you reach the Drop-off Site while slowed?
   - [ ] Does the Drop-off ProximityPrompt activate?
   - [ ] Do you receive Tokens? (check your data)

3. **Death test:**
   - [ ] Grab Brainrot, then jump off a building (eliminate yourself)
   - [ ] Does the Brainrot drop where you died?
   - [ ] Can you pick it back up?

4. **Respawn test:**
   - [ ] After delivering, does a new Brainrot appear in the Vault?
   - [ ] Does it appear after exactly 15 seconds?

**Multiplayer Testing (with 1-2 friends):**

5. **Team lock test:**
   - [ ] Guardian tries to pick up Brainrot from Vault → Should FAIL
   - [ ] Rogue picks it up → Should SUCCEED

6. **Recovery test:**
   - [ ] Rogue grabs Brainrot
   - [ ] Guardian eliminates Rogue
   - [ ] Guardian activates recovery prompt → Earns Tokens?
   - [ ] New Brainrot spawns after 15s?

7. **Competition test:**
   - [ ] Two Rogues run to Vault at the same time
   - [ ] Only one should be able to pick it up (first one wins)
   - [ ] The second player's prompt should disappear

---

## Part 11: Common Mistakes and Solutions

### Mistake 1: Client-Side Item Giving

**Symptom:**
- You wrote code in a `LocalScript` that gives the player the Brainrot Tool
- It works in Studio, but exploiters can duplicate items

**Fix:**
- Move the Tool-giving logic to a `ServerScript`
- Client sends a RemoteEvent request
- Server validates and gives the Tool

### Mistake 2: Forgetting to Reset Speed

**Symptom:**
- Player delivers Brainrot but stays slow forever
- OR player dies and respawns still slow

**Fix:**
- Always reset `WalkSpeed` to 16 when:
  - Brainrot is delivered
  - Brainrot is dropped on death
  - Player respawns (connect to CharacterAdded event)

### Mistake 3: No Feedback on Failed Actions

**Symptom:**
- Guardian tries to pick up Brainrot (invalid action)
- Nothing happens—no message, no sound
- Guardian is confused ("Is this broken?")

**Fix:**
- When validation fails, send a message to the player
- Use a RemoteEvent to show UI notification ("Only Rogues can steal Brainrot!")

### Mistake 4: Not Handling Edge Cases

**Example edge cases:**
- What if two players activate the ProximityPrompt at the EXACT same time?
- What if a player leaves the game while holding Brainrot?
- What if the Vault spawn point is deleted by accident?

**Fix:**
- Use Debounce (prevent rapid-fire activations)
- Connect to `PlayerRemoving` event (drop Brainrot if they leave)
- Always check if objects exist before using them (`if Brainrot then ...`)

---

## Part 12: Skills You're Learning

### Programming Concepts:
- **Client-Server architecture** (multiplayer fundamentals)
- **Event-driven programming** (responding to player actions)
- **State management** (tracking who has the item)
- **Data validation** (checking if actions are legal)

### Roblox-Specific Skills:
- Tool creation and manipulation
- ProximityPrompt implementation
- RemoteEvent communication
- DataStore usage (saving/loading)
- Humanoid property modification

### Game Design Skills:
- **Loop design** (creating repeatable fun)
- **Risk/reward balance** (speed debuff creates tension)
- **Economic systems** (Token earning/spending)
- **Feedback design** (letting players know what happened)

---

## Part 13: Your Assignment

### Build the Full Core Loop (Week 2 Goal)

**What to deliver:**

1. **Brainrot pickup system:**
   - ProximityPrompt at Vault
   - Server-authoritative Tool giving
   - Speed debuff applies when picked up
   - Visual indicator (player glows, item visible on character)

2. **Delivery system:**
   - ProximityPrompt at Drop-off Site
   - Server validation (right team, has item, in range)
   - 50 Tokens awarded
   - Speed reset

3. **Drop-on-death system:**
   - Brainrot drops at death position
   - Both teams can interact (different outcomes)
   - Guardian recovery awards 25 Tokens

4. **Respawn system:**
   - 15-second delay after delivery/recovery
   - New Brainrot spawns at Vault
   - Players are notified

5. **Basic Token tracking:**
   - DataStore saves Tokens
   - Loads on player join
   - Updates when earned

**Testing criteria:**
- You can complete the full Rogue loop 3 times in a row without errors
- A Guardian friend can recover a dropped Brainrot and earn Tokens
- Tokens persist across server rejoins

### Bonus Challenges:

1. **Add a scoreboard:**
   - Show total Brainrot deliveries (all Rogues combined)
   - Show total recoveries (all Guardians combined)
   - Updates in real-time

2. **Add particle effects:**
   - Brainrot emits glowing particles when held
   - Drop-off Site has a beam pointing skyward
   - Dropped Brainrot has a smoke trail

3. **Implement a cooldown:**
   - After delivering, Rogue can't pick up Brainrot again for 5 seconds
   - Prevents one player from monopolizing the objective

---

## Resources for Deeper Learning

### Roblox API References:
- **Tools:** How they work, events, properties
- **ProximityPrompt:** All configuration options
- **RemoteEvent:** FireServer, OnServerEvent, FireAllClients
- **DataStoreService:** Best practices, error handling

### Game Design Reading:
- **"The Art of Game Design" by Jesse Schell** (Chapter on loops)
- **"Game Feel" by Steve Swink** (Why feedback matters)

### YouTube Tutorials:
- "Roblox RemoteEvents Explained"
- "How to Save Data in Roblox"
- "Creating Tools in Roblox Studio"

---

## Next Tutorial Preview

In **Tutorial 3: Server-Authoritative Combat Systems**, you'll learn:
- How raycasting works (simulating bullets)
- Damage calculation and health management
- Elimination and respawn flows
- Weapon balancing (damage, fire rate, range)
- Preventing combat exploits (aimbot, teleport hacks)

**Before starting Tutorial 3:**
- Your core loop should be fully functional
- You should understand RemoteEvents deeply
- Test your loop with at least one other person

---

## Final Thoughts

**The core loop IS your game.** Everything else (combat, abilities, UI) exists to make this loop feel better or add depth.

**If this loop isn't fun to repeat 50+ times, the game won't succeed.** Spend time polishing it:
- Does grabbing Brainrot feel risky? (Add sound effects, visual tension)
- Does delivering feel rewarding? (Big celebration effect, satisfying sound)
- Does the economy feel fair? (Can you afford an upgrade after 4-5 deliveries?)

**Get feedback early.** Have friends playtest this week's build. Ask:
- "Does the loop feel satisfying?"
- "Is the speed debuff too harsh or too lenient?"
- "Do you feel motivated to earn more Tokens?"

Great work on getting this far! The core loop is the hardest part conceptually. Once you understand server authority and economic balance, the rest is "just" implementation. 🎮⚙️
