# Tutorial 1: Map Building & Environment Design

## Learning Objectives

By the end of this tutorial, you will understand:
- How to plan a multiplayer game map with strategic flow
- The relationship between map design and gameplay balance
- Zone-based level design principles
- How spatial design affects player behavior
- Basic Roblox Studio tools for environment creation

---

## Part 1: Understanding Map Design Principles

### Why Map Design Matters

In multiplayer games, your map is not just decoration—it's a core gameplay system. The layout determines:
- **How long gameplay loops take** (distance from Vault → Drop-off)
- **Strategic depth** (number of routes = number of tactical choices)
- **Encounter frequency** (open spaces = more combat, tight corridors = ambushes)
- **Team balance** (is one team favored by the environment?)

### The Three-Zone Philosophy

Most asymmetric multiplayer games follow this pattern:
1. **Safe Zones** - Team spawns, no combat allowed (your HQs)
2. **Objective Zones** - High-risk areas with critical objectives (the Vault)
3. **Transit Zones** - Where most encounters happen (the City)

**Why this works:**
- Safe zones let players regroup and plan
- Objective zones create natural "hotspots" where conflict is guaranteed
- Transit zones provide the journey—the tense middle part of the heist

For our game, we add two more specialized zones:
4. **Cash-In Zone** - The vulnerable final step (Drop-off Site)
5. **Neutral Zone** - Open battleground connecting everything (the City, expanded)

---

## Part 2: Planning Your 500x500 Stud Map

### Step 1: Choose Your Map Size Philosophy

**Size affects gameplay:**
- **Small maps (300x300)**: Constant action, less stealth, faster rounds
- **Medium maps (500x500)**: Balanced action/stealth, strategic routing **(we're using this)**
- **Large maps (700x700+)**: Slower pace, more stealth emphasis, complex strategy

**For learning, 500x500 is ideal because:**
- Big enough to feel like a city
- Small enough to build in a week
- Supports 8-10 players comfortably

### Step 2: Sketch Your Layout (Do This First!)

**Before opening Roblox Studio, draw on paper:**

```
[NE Corner]           [Guardian HQ - 50x50]
                            |
                            |
[Vault - 60x60] -------[THE CITY - 300x300]
                            |
                            |
[Drop-off] ----------[Rogue HQ - 50x50]  [SW Corner]
```

**Ask yourself these questions:**
1. Can a Rogue reach the Vault from their spawn in 20-30 seconds of running?
2. Is the Drop-off closer to Rogue HQ or Guardian HQ? (Should be Rogue HQ)
3. Does a Guardian spawning at their HQ have a straight line to the Vault? (Should be YES)
4. Are there obstacles between Vault and Drop-off? (Should be YES—that's where gameplay happens)

---

## Part 3: Building Zone 1 - Rogue HQ (Safe Zone)

### Learning Focus: Safe Zone Design

**What you're building:**
A 50x50 stud area in the southwest corner that serves as:
- Spawn point for all Rogues
- Protected area (Guardians can't enter)
- Shop/upgrade location
- Visual home base for the team

### Concepts to Learn

#### A. Team-Locked Barriers

**The Problem:** How do you stop Guardians from entering Rogue HQ?

**Solutions to explore:**
1. **Invisible walls** - Parts with `Transparency = 1` and `CanCollide = true`
2. **Scripted barriers** - Parts that detect who's touching them
3. **Force fields** - Roblox's built-in `ForceField` object

**Which should you use?**
- For MVP, scripted barriers are best because they can:
  - Check the player's Team
  - Push enemies back instead of just blocking
  - Show visual feedback ("ACCESS DENIED")

**Your research task:**
- Look up how to detect when a player touches a Part
- Research how to check a player's Team property
- Learn how to apply BodyVelocity to push a player backwards

#### B. Spawn Points

**The Problem:** How do you make players spawn ONLY at their team's HQ?

**Roblox Concept: SpawnLocation**
- This is a special Part type in Roblox
- It has properties like `TeamColor` and `Neutral`

**Your learning exercise:**
1. Create 8-10 SpawnLocation parts in your HQ area
2. Research what the `Neutral` property does
3. Set the `TeamColor` to match your Rogue team
4. Test: Do players spawn randomly at one of these points?

#### C. Visual Theming (Art Direction)

**Why it matters:**
Players need to instantly know "this is MY safe space" vs "this is enemy territory"

**Design principles:**
- **Color coding**: Rogues = red/dark tones, Guardians = blue/bright tones
- **Lighting**: Rogues = dim, moody; Guardians = bright, sterile
- **Props**: Rogues = graffiti, crates, urban decay; Guardians = desks, computers, clean

**Your building exercise:**
1. Use Roblox's Part tools to create basic building shells
2. Experiment with `Lighting` settings (Ambient, Brightness)
3. Add detail objects (use the Toolbox for props, or make simple ones with Parts)
4. Walk through as a player—does it FEEL like a hideout?

---

## Part 4: Building Zone 2 - Guardian HQ (Mirror Design)

### Learning Focus: Symmetry and Balance

**What you're building:**
The same 50x50 stud safe zone, but in the NORTHEAST corner.

**Why mirror the Rogue HQ?**
- **Balance**: Both teams should have equal advantages from their spawn
- **Consistency**: Players should understand how safe zones work instantly
- **Fairness**: No team gets a "better base"

### New Concept: Distance to Objective

**Critical design decision:**
- Measure the distance from Guardian HQ to the Vault
- Measure the distance from Rogue HQ to the Vault
- **The Guardian distance should be ~30% shorter**

**Why?**
- Guardians are defenders—they need to reach the objective fast
- Rogues compensate with escape tools (Dash ability)
- This creates natural "territory control" gameplay

**Your measurement exercise:**
1. Place a Part at the center of Guardian HQ
2. Place a Part at the Vault location
3. Use the Move tool to check the stud distance
4. Adjust your HQ positions if needed

---

## Part 5: Building Zone 3 - The City (Transit Zone)

### Learning Focus: Cover, Flow, and Verticality

**What you're building:**
A 300x300 stud urban environment that serves as:
- The main battleground
- Multiple routes between Vault and Drop-off
- Cover for Rogues to hide/escape
- Vantage points for Guardians to patrol

### Core Concepts

#### A. The Three-Route Rule

**Principle:** Players should always have at least 3 different paths to any objective.

**Why?**
- **Strategic depth**: Players make meaningful choices ("Do I go left through alleys or right over rooftops?")
- **Counter-play**: Guardians can't camp one route and shut down all Rogues
- **Replay value**: Different routes = different experiences

**Your design exercise:**
1. Build a simple path from Vault to Drop-off (just Parts as "streets")
2. Mark it Route A (use a colored Part as a marker)
3. Build a second path that shares 0% of the first path's space
4. Build a third path
5. Walk each one—do they feel different? (narrow vs. open, long vs. short)

#### B. Vertical Gameplay (Rooftops and Upper Floors)

**Principle:** Adding height creates more tactical options.

**What verticality adds:**
- **Sniper positions** for Guardians (high ground advantage)
- **Escape routes** for Rogues (jump down to break line of sight)
- **Parkour skill expression** (good players use roofs, new players use streets)

**Your building exercise:**
1. Build a simple 3-story building (use Parts stacked with stairs/ladders)
2. Make the roof accessible
3. Walk on the roof—can you see the Vault from here? The Drop-off?
4. Jump off—do you survive the fall? (Hint: Roblox Humanoid fall damage)

#### C. Cover vs. Concealment

**Concept distinction:**
- **Cover** = Blocks line of sight AND bullets (e.g., thick walls)
- **Concealment** = Blocks line of sight but NOT bullets (e.g., smoke, bushes)

**For this game:**
- Use solid Parts as cover (rogues hide behind them during shootouts)
- Place cover strategically: Every 20-30 studs of open space, add a wall/crate/car

**Design rule:**
- **Too much cover** = Guardians can't stop Rogues (they just hide forever)
- **Too little cover** = Rogues get shot in the open (frustrating, no counterplay)
- **Sweet spot** = Cover positioned so you can move between them, but it's risky

**Your testing exercise:**
1. Build a street with no cover
2. Have a friend chase you—can you survive?
3. Add 3-4 large crates/walls along the street
4. Try again—does it feel better?

---

## Part 6: Building Zone 4 - The Vault (Objective Zone)

### Learning Focus: High-Risk Zone Design

**What you're building:**
A 60x60 stud building that feels:
- Dangerous for Rogues to enter
- Rewarding to escape from
- Tense (you should hear your heartbeat when inside)

### Core Concepts

#### A. Chokepoint Design

**Principle:** Limit entry/exit points to create predictable encounters.

**Why chokepoints?**
- Guardians know "Rogues MUST come through this door"
- Rogues know "I need to check if it's clear before entering"
- Creates natural stealth/timing gameplay

**Your design exercise:**
1. Build the outer walls of the Vault (a big box, 60x60x30 studs tall)
2. Add exactly 2 doorways (10x15 stud openings)
3. Place them on opposite sides (not next to each other)
4. Walk in—does it feel risky?

#### B. Interior Layout: The Maze vs. The Arena

**Two philosophies:**

**Maze design (recommended for MVP):**
- Multiple hallways branching off a central room
- Corners and dead ends
- Forces close-quarters combat
- Rewards map knowledge ("I know a shortcut")

**Arena design (simpler but less interesting):**
- One big open room
- Brainrot in the center
- Sight lines everywhere
- Less tactical depth

**Your learning exercise:**
1. Build the maze version with 3-4 hallways
2. Place a glowing Part in the center (this represents the Brainrot)
3. Walk from entrance → Brainrot → exit
4. Time it: Should take 10-15 seconds minimum (creates tension)

#### C. Guardian Advantage Zones

**Concept:** The Vault should slightly favor Guardians.

**How to create Guardian advantage:**
- Place 1-2 Guardian spawn points near the Vault entrance
- Keep hallways narrow (makes Rogue's Dash ability less effective)
- Add windows for Guardians to see inside from outside
- Minimal cover inside (Rogues can't hide forever)

**Design question to answer:**
"If a Rogue and Guardian enter the Vault at the same time, who should win?"
**Answer:** Guardian (60/40 odds), because they're defending.

---

## Part 7: Building Zone 5 - Drop-off Site (Cash-In Zone)

### Learning Focus: Climax Point Design

**What you're building:**
A 15x15 stud area that serves as the final obstacle.

### Core Principle: Forced Vulnerability

**The Drop-off Site should be:**
- Close to Rogue HQ (but not inside it—maybe 20 studs away)
- Out in the open (minimal cover)
- Visible from multiple angles
- The most dangerous part of the heist

**Why?**
- If the Drop-off is inside the safe zone, Rogues can just sprint in and win (no tension)
- If it's TOO far from Rogue HQ, the journey is too punishing (frustration)
- If it's hidden/protected, there's no climax moment ("Will I make it?!")

### Your design exercise:

1. **Build the Drop-off object** (a large, obvious model):
   - Use bright, contrasting colors (e.g., glowing green)
   - Make it 10-15 studs tall (visible from a distance)
   - Add particle effects or a PointLight (visual beacon)

2. **Position it strategically:**
   - Place it 20 studs outside Rogue HQ
   - Clear away nearby cover (maybe one small crate at most)
   - Make sure Guardians can see it from at least 2 directions

3. **Test the feeling:**
   - Stand at the Drop-off with imaginary Brainrot
   - Look around—do you feel exposed?
   - Can you run to safety (Rogue HQ) quickly? (Answer should be: Yes, in ~3 seconds)

**What this teaches:**
- The Drop-off is a risk/reward decision point
- Rogues must time their approach (wait for Guardians to leave)
- Creates the "rush" feeling when you successfully deliver

---

## Part 8: Testing Your Map Layout

### Pre-Scripting Validation Checklist

Before you write a single line of code, walk through these tests:

#### Test 1: The Core Journey

**Play as a Rogue:**
1. Spawn at Rogue HQ
2. Run to the Vault
3. Imagine grabbing Brainrot
4. Run to the Drop-off Site

**Questions to ask:**
- Did the journey take 45-90 seconds? (Good length for one heist attempt)
- Did you pass through interesting spaces (narrow alleys, open plazas, rooftops)?
- Were there moments where you felt "a Guardian could ambush me here"?

#### Test 2: Route Diversity

**Task:**
- Find 3 completely different routes from Vault → Drop-off
- They should share less than 20% of the same path

**Why this matters:**
- If there's only one route, Guardians just camp it (boring)
- Multiple routes = Rogues can outthink Guardians ("They'll expect me to go left, so I'll go right")

#### Test 3: Guardian Response Time

**Play as a Guardian:**
1. Spawn at Guardian HQ
2. Sprint to the Vault

**Target time:** 15-20 seconds

**If it takes longer:**
- Move Guardian HQ closer, OR
- Add a faster route (maybe a zipline or jump pad)

**Why:** Guardians need to respond to Vault alarms quickly, or Rogues can steal unchallenged.

#### Test 4: Sightlines and Visibility

**Task:**
- Stand in the middle of the City
- Look around—can you see across the entire map?

**Goal:** NO—you should NOT see everything.

**Why:**
- If you can see the whole map, there's no stealth
- Add taller buildings, walls, or terrain elevation to block long sightlines
- Rogues need "dark zones" where they can move unseen

---

## Part 9: Map Decoration vs. Gameplay Geometry

### Understanding the Difference

**Gameplay Geometry:**
- Parts that affect movement (floors, walls, ramps)
- Cover objects (crates, cars, pillars)
- Navigation elements (stairs, ladders, doorways)

**Decoration:**
- Visual-only elements (posters, lights, small props)
- Non-collidable details (particles, decals, beams)
- Atmosphere (sound effects, skybox, fog)

**Rule for MVP:** Build gameplay geometry FIRST, decorate LAST.

**Why?**
- You might redesign the map during testing
- Deleting decorated areas feels wasteful (you spent time on art)
- Gameplay function > visual beauty for MVP

**Your workflow:**
1. **Week 1:** Block out all zones with gray Parts (no textures, no colors)
2. **Week 5 (UI/Polish phase):** Add decorations, lighting, props

---

## Part 10: Common Beginner Mistakes

### Mistake 1: Making the Map Too Complex

**Symptom:**
- 10+ buildings, multi-level Vault, intricate maze
- You spend 3 weeks on the map alone

**Fix:**
- Start with 3-5 buildings max
- Simple Vault (one central room, 3 hallways)
- You can always add complexity AFTER testing

### Mistake 2: Forgetting About Performance

**Symptom:**
- 5,000+ Parts in the game
- Lag when playing with 8+ players

**Fix:**
- Use Roblox's `Unions` to combine multiple Parts
- Use `MeshParts` instead of lots of individual bricks
- Keep Part count under 2,000 for smooth performance

### Mistake 3: No Player Testing During Building

**Symptom:**
- You build the entire map alone
- You test it for the first time in Week 6
- You discover a route is too long/short (requires rebuilding)

**Fix:**
- Test every zone as you build it
- Invite a friend to playtest movement even without scripting
- Iterate: Build → Test → Adjust → Repeat

---

## Part 11: Skills You're Learning

By building this map, you're practicing:

### Technical Skills:
- Roblox Studio navigation (Explorer, Properties, Toolbox)
- Part manipulation (Move, Scale, Rotate tools)
- Workspace organization (using Folders, naming conventions)
- Basic properties (Transparency, CanCollide, Anchored)

### Design Skills:
- Spatial reasoning (distances, line of sight)
- Flow design (how players move through space)
- Risk/reward balance (safe vs. dangerous zones)
- Visual communication (color, lighting, landmarks)

### Game Design Skills:
- Asymmetric multiplayer balance
- Objective-based level design
- Player psychology ("How do I make this feel tense?")

---

## Part 12: Your Assignment

### Build the 5 Zones (Week 1 Goal)

**What to deliver:**
1. Rogue HQ (50x50, SW corner, with 8 spawn points)
2. Guardian HQ (50x50, NE corner, with 8 spawn points)
3. The City (300x300, center, with at least 3 buildings and 3 routes)
4. The Vault (60x60, NW section, with maze interior)
5. Drop-off Site (15x15, near Rogue HQ, exposed)

**Testing criteria:**
- You can walk from any zone to any other zone without getting stuck
- Routes feel distinct (varied environment)
- The map layout matches your paper sketch

### Bonus Challenges (If You Finish Early):

1. **Add a parkour route:**
   - Create a rooftop path that requires jumping between buildings
   - Make it faster than ground routes, but riskier (you can fall)

2. **Design a "neutral landmark":**
   - A large structure in the center of the City (e.g., a fountain, statue, or plaza)
   - Makes it easier for players to communicate ("Meet me at the fountain")

3. **Experiment with elevation:**
   - Use Terrain tools to create hills or a river
   - See how height changes affect gameplay

---

## Resources for Learning

### Roblox Documentation:
- **BasePart Properties:** Learn about Transparency, CanCollide, Anchored
- **SpawnLocation:** Understand how spawning works
- **Folder Organization:** Keep your Workspace clean

### Design Inspiration:
- Study maps from games like:
  - **Counter-Strike:** Notice chokepoint design (bomb sites)
  - **Team Fortress 2:** Observe asymmetric team spawns
  - **Payday 2:** See how heist games design vault/escape routes

### YouTube Tutorials to Watch:
- "Roblox Studio Basics" (official Roblox tutorial)
- "Level Design 101" (game design principles)
- "How to Build a City in Roblox" (environment creation)

---

## Next Tutorial Preview

In **Tutorial 2: Understanding the Core Game Loop**, you'll learn:
- How to make the Brainrot item interactable
- Server-authoritative pickup/drop systems
- Speed debuffs and game balance
- Token economy design
- Drop-on-death mechanics

**Before starting Tutorial 2:**
- Your map should be fully built (all 5 zones)
- You should be able to walk the full Vault → Drop-off journey
- Test movement flow—does it feel good to traverse?

---

## Final Thoughts

**Map building is the foundation of your game.** A well-designed map makes mediocre code feel great. A poorly designed map makes great code feel frustrating.

**Take your time with this phase.** It's okay to spend a full week just on the environment. The better your map, the easier the rest of development will be.

**Remember:** You're not just building a pretty space—you're building a *game board* where two teams will battle. Every wall, doorway, and rooftop is a tactical element.

Good luck, and have fun building! 🎮🏗️
