# Tutorial 5: UI/UX Design & Player Feedback

## Learning Objectives

By the end of this tutorial, you will understand:
- The difference between UI (User Interface) and UX (User Experience)
- Core HUD design principles (visibility, clarity, non-intrusive)
- How to create responsive GUI elements that work on all devices
- Notification systems and why they're critical for multiplayer games
- Shop GUI implementation with purchase validation
- Minimap design and real-time position tracking
- Visual hierarchy and information architecture

---

## Part 1: UI vs. UX - Understanding the Difference

### User Interface (UI)

**Definition:** The visual elements players interact with (buttons, text, images).

**Examples in our game:**
- Health bar (visual representation of HP)
- Token counter (shows currency amount)
- Shop button (clickable element)
- Ability icons (images representing Dash, Taser, etc.)

**UI is about PRESENTATION:** "What does it look like?"

### User Experience (UX)

**Definition:** How players FEEL when interacting with your game.

**Examples in our game:**
- **Good UX:** Clicking "Buy Speed Boost" → Instant confirmation → Token count updates → Player feels faster immediately
- **Bad UX:** Clicking "Buy Speed Boost" → No feedback → Did it work? → Player confused

**UX is about FEELING:** "How intuitive, satisfying, and frustration-free is the interaction?"

### The Golden Rule

**Great UI + Bad UX = Pretty but frustrating game**
**Bad UI + Great UX = Ugly but satisfying game**
**Great UI + Great UX = Professional, polished game** ← Our goal

---

## Part 2: Core HUD (Heads-Up Display) Design

### What Is a HUD?

**HUD = Information always visible on screen during gameplay.**

**Purpose:**
- Show critical information at a glance (health, Tokens, cooldowns)
- Don't force players to open menus mid-combat
- Enable split-second decisions ("I have 30 HP left, should I retreat?")

### Our Game's Required HUD Elements

**Top-Left Corner:**
1. **Token Counter** - Current Token balance (e.g., "🪙 245")
2. **Role Indicator** - "ROGUE" or "GUARDIAN" with color-coded background

**Top-Right Corner:**
3. **Team Scores** - "Rogues: 12 Delivered | Guardians: 8 Recovered"

**Bottom-Center:**
4. **Ability Cooldowns** - Icons with countdown timers (covered in Tutorial 4)

**Bottom-Right:**
5. **Health Bar** - Visual bar showing 0-100 HP
6. **Elimination Feed** - Scrolling list of recent events ("Player1 eliminated Player2")

**Center Screen (Temporary):**
7. **Notifications** - Pop-up messages ("+50 Tokens - Brainrot Delivered!")

### Design Principles

**1. Visibility Without Obstruction**
- UI should be readable but not block gameplay view
- Keep edges clear (don't put important info in corners players ignore)
- Use transparency for non-critical elements

**2. Consistency**
- All UI uses the same font family
- Similar elements use similar styling (all buttons look like buttons)
- Color coding is consistent (red = danger, green = good, blue = info)

**3. Responsiveness**
- UI updates immediately when values change
- Smooth animations (fade in/out, not instant pop)
- Clickable elements give instant feedback (button press effect)

---

## Part 3: Building the Token Counter

### Why It's the Most Important HUD Element

**Tokens are the progression currency.** Players need to:
- Know how many they have at all times
- See when they earn more (feedback)
- Make spending decisions based on current balance

### Implementation Concepts

#### A. GUI Structure

**Create in StarterGui:**
```
StarterGui
└─ TokenHUD (ScreenGui)
   └─ TokenFrame (Frame) ← Container
      ├─ TokenIcon (ImageLabel) ← Coin image
      └─ TokenText (TextLabel) ← "245"
```

**Layout recommendations:**
- Position: Top-left (first place players look)
- Size: Large enough to read (48-60px font size)
- Background: Semi-transparent dark box (contrast against bright maps)

#### B. Updating the Display (Client-Side)

**Challenge:** How does the client know their current Token count?

**Solution: RemoteEvent from server**

**Flow:**
```
1. Server awards Tokens (e.g., player delivers Brainrot)
2. Server updates DataStore (saves new total)
3. Server fires RemoteEvent to client: UpdateTokens(newAmount)
4. Client LocalScript receives event
5. Client updates TokenText.Text = newAmount
```

**Your learning task:**
- Create a LocalScript in the TokenHUD
- Connect to a RemoteEvent named "UpdateTokenDisplay"
- Update the text when the event fires

#### C. Animated Feedback

**When Tokens increase, show it visually:**

**Approach:**
1. Tween the TokenText size (scale up briefly)
2. Change color temporarily (e.g., green for +Tokens, red for -Tokens)
3. Add a particle burst (coins flying into the counter)

**Example with TweenService:**
```lua
-- In LocalScript
local TweenService = game:GetService("TweenService")

function animateTokenGain(amount)
    -- Flash green
    local originalColor = TokenText.TextColor3
    TokenText.TextColor3 = Color3.fromRGB(0, 255, 0)

    -- Scale up and back down
    local tweenInfo = TweenInfo.new(0.3, Enum.EasingStyle.Elastic)
    local goal = {TextSize = 72}  -- Temporarily bigger
    local tween = TweenService:Create(TokenText, tweenInfo, goal)
    tween:Play()

    -- Return to original
    wait(0.3)
    TokenText.TextColor3 = originalColor
    TokenText.TextSize = 48
end
```

**Your experimentation task:**
- Research TweenService (Roblox's animation system)
- Try different EasingStyles (Bounce, Quad, Elastic)
- Find the animation that feels most satisfying

---

## Part 4: Building the Health Bar

### Visual Representation Approaches

**Option A: Text-Only**
- Display: "HP: 75/100"
- Pros: Simple, clear numbers
- Cons: Not visual (requires reading)

**Option B: Bar Only**
- Display: [████████░░] (80% filled green bar)
- Pros: Instant visual read ("I'm low")
- Cons: No exact number

**Option C: Bar + Text (Recommended)**
- Display: [████████░░] 80/100
- Pros: Best of both worlds
- Cons: Slightly more complex to build

### Implementation Concepts

#### A. The Fill Bar Technique

**How it works:**
- Create a background Frame (full bar width)
- Create a foreground Frame inside it (represents current health)
- Adjust the foreground's Size based on percentage

**Structure:**
```
HealthFrame (Frame, black background, full width)
└─ HealthFill (Frame, green, width = health percentage)
```

**Updating the fill:**
```lua
function updateHealthBar(currentHealth, maxHealth)
    local percentage = currentHealth / maxHealth
    HealthFill.Size = UDim2.new(percentage, 0, 1, 0)
        -- X scale = percentage (0.0 to 1.0)
        -- Y scale = 1 (full height)
end
```

**Example:**
- If health = 50/100 → percentage = 0.5 → HealthFill is 50% of container width
- If health = 100/100 → percentage = 1.0 → HealthFill is 100% width (full)

#### B. Color Coding by Health Level

**Visual communication:**
- **80-100 HP:** Green (healthy)
- **50-79 HP:** Yellow (moderate damage)
- **0-49 HP:** Red (critical)

**Implementation:**
```lua
function getHealthColor(percentage)
    if percentage > 0.8 then
        return Color3.fromRGB(0, 255, 0)  -- Green
    elseif percentage > 0.5 then
        return Color3.fromRGB(255, 255, 0)  -- Yellow
    else
        return Color3.fromRGB(255, 0, 0)  -- Red
    end
end

-- In updateHealthBar function:
HealthFill.BackgroundColor3 = getHealthColor(percentage)
```

#### C. Listening for Health Changes

**How does the UI know health changed?**

**Approach: Listen to Humanoid.HealthChanged event**

```lua
-- In LocalScript
local player = game.Players.LocalPlayer
local character = player.Character or player.CharacterAdded:Wait()
local humanoid = character:WaitForChild("Humanoid")

humanoid.HealthChanged:Connect(function(newHealth)
    updateHealthBar(newHealth, humanoid.MaxHealth)
end)
```

**This is client-safe because:**
- Humanoid.Health is server-replicated (server sets it, clients see it)
- We're only reading the value, not modifying it

---

## Part 5: Building the Notification System

### Why Notifications Matter

**Without notifications:**
- Server awards you 50 Tokens
- Token counter updates from 200 → 250
- You might not notice (you're focused on combat)

**With notifications:**
- Big text appears center-screen: "+50 TOKENS - BRAINROT DELIVERED!"
- Impossible to miss
- Feels rewarding (dopamine hit)

### When to Show Notifications

**Critical events:**
1. You earn Tokens (any amount)
2. You're eliminated
3. You eliminate someone
4. Brainrot is stolen (all Guardians see)
5. Brainrot is delivered (all players see)
6. Brainrot is recovered (all players see)

### Implementation Concepts

#### A. Notification GUI Structure

**Create a reusable notification Frame:**
```
NotificationHUD (ScreenGui)
└─ NotificationFrame (Frame)
   └─ NotificationText (TextLabel)
```

**Default state:**
- Visible = false (hidden until triggered)
- Position = center screen
- Size = flexible (fits text content)

#### B. Display Logic

**When server wants to show a notification:**

```
Server flow:
1. Server fires RemoteEvent: ShowNotification(message, color)
2. Client receives event
3. Client sets NotificationText.Text = message
4. Client sets BackgroundColor = color (green for good, red for bad)
5. Client makes Visible = true
6. Client tweens: fade in → wait 2 seconds → fade out
7. Client sets Visible = false
```

**Your learning task:**
- Research how to tween Transparency (for fade effects)
- Create a function that displays text for a duration, then hides

**Example fade animation:**
```lua
function showNotification(message, duration, color)
    NotificationText.Text = message
    NotificationFrame.BackgroundColor3 = color
    NotificationFrame.BackgroundTransparency = 0  -- Fully visible

    -- Fade in
    local fadeIn = TweenService:Create(NotificationFrame, TweenInfo.new(0.3), {BackgroundTransparency = 0.2})
    fadeIn:Play()
    fadeIn.Completed:Wait()

    -- Wait
    wait(duration or 2)

    -- Fade out
    local fadeOut = TweenService:Create(NotificationFrame, TweenInfo.new(0.5), {BackgroundTransparency = 1})
    fadeOut:Play()
    fadeOut.Completed:Wait()

    NotificationFrame.Visible = false
end
```

#### C. Notification Queue (Advanced)

**Problem:** What if 3 notifications trigger at once?

**Without a queue:**
- All 3 appear on top of each other (unreadable)
- Last one overwrites the others (you miss info)

**With a queue:**
- First notification shows for 2 seconds
- Second waits until first finishes
- Third waits until second finishes

**For MVP:** Don't implement a queue (too complex). Just show the most recent notification.

**For post-MVP:** Research "queue data structures" in Lua.

---

## Part 6: Building the Shop GUI

### Shop Purpose

**What players buy:**
1. **Permanent upgrades** (Speed +5%, Health +10)
2. **Consumables** (Smoke Grenades x3)
3. **Cosmetics** (optional, post-MVP)

**Where it appears:**
- Inside team HQ safe zones
- Opens when player enters a specific area (invisible trigger Part)

### Shop GUI Layout

**Recommended structure:**
```
ShopGUI (ScreenGui, Enabled = false by default)
└─ ShopFrame (Frame, center screen, 50% width/height)
   ├─ TitleText (TextLabel) ← "Rogue Shop"
   ├─ CloseButton (TextButton) ← X button
   ├─ ItemsContainer (ScrollingFrame) ← Holds all items
   │  ├─ Item1Frame (Frame)
   │  │  ├─ ItemName (TextLabel) ← "Speed Boost"
   │  │  ├─ ItemDescription (TextLabel) ← "+5% Movement Speed"
   │  │  ├─ ItemCost (TextLabel) ← "200 Tokens"
   │  │  └─ PurchaseButton (TextButton) ← "Buy"
   │  ├─ Item2Frame (Frame)
   │  └─ ... (more items)
   └─ CurrentTokens (TextLabel) ← "Your Tokens: 450"
```

### Opening/Closing the Shop

**How to detect when player enters HQ shop zone:**

**Approach: Invisible trigger Part**

**Implementation:**
1. Create a Part in the HQ area
2. Name it "ShopTrigger"
3. Set Transparency = 1, CanCollide = false
4. Attach a server script that detects .Touched

**Script logic:**
```lua
-- In ServerScript attached to ShopTrigger Part
ShopTrigger.Touched:Connect(function(hit)
    local character = hit.Parent
    local player = game.Players:GetPlayerFromCharacter(character)

    if player then
        -- Check if player is on correct team
        if player.Team.Name == "Rogues" then  -- Assuming this is in Rogue HQ
            -- Fire RemoteEvent to client: Open shop GUI
            local openShopEvent = game.ReplicatedStorage.OpenShop
            openShopEvent:FireClient(player)
        end
    end
end)
```

**Client-side (LocalScript in ShopGUI):**
```lua
local openShopEvent = game.ReplicatedStorage.OpenShop

openShopEvent.OnClientEvent:Connect(function()
    ShopGUI.Enabled = true  -- Make shop visible
end)

CloseButton.MouseButton1Click:Connect(function()
    ShopGUI.Enabled = false  -- Hide shop
end)
```

### Purchase Validation (Server-Side)

**Critical: All purchases MUST be validated by the server.**

**Exploit scenario without validation:**
```
1. Hacker modifies client LocalScript
2. Changes cost from 200 Tokens to 0 Tokens
3. Buys infinite upgrades for free
```

**Secure purchase flow:**
```
1. Client clicks "Buy Speed Boost" button
2. Client sends RemoteEvent: PurchaseItem("SpeedBoost")
3. SERVER receives event
4. SERVER checks:
   a. Does player have enough Tokens? (load from DataStore)
   b. Is the item actually purchasable? (not a fake item name)
   c. Does player already own max amount? (e.g., can only buy 5 speed boosts)
5. If ALL checks pass:
   a. SERVER deducts Tokens from DataStore
   b. SERVER applies upgrade (increase WalkSpeed, etc.)
   c. SERVER sends success notification to client
6. If any check fails:
   a. SERVER sends error notification ("Not enough Tokens!")
```

**Your learning task:**
- Create a server-side "Shop" module with item definitions
- Each item has: Name, Cost, Effect (function to execute when purchased)
- Validate all purchases server-side

---

## Part 7: Building the Minimap

### Why Minimaps Are Critical in Multiplayer

**Without a minimap:**
- "Where are my teammates?"
- "Which way to the Vault?"
- "Am I going in circles?"

**With a minimap:**
- Instant spatial awareness
- Team coordination (see where allies are)
- Navigation aid (recognize landmarks)

### Minimap Approaches

#### Option A: 2D Top-Down View (Simpler)
**How it works:**
- Create a Frame with a background image (map screenshot from above)
- Add colored dots representing players (ImageLabels)
- Update dot positions every 0.5 seconds

**Pros:**
- Easy to implement (just moving dots)
- Performance-friendly

**Cons:**
- Static map (doesn't show real-time changes like destroyed walls)

#### Option B: ViewportFrame (Realistic but Complex)
**How it works:**
- Use a ViewportFrame (renders 3D scene in 2D)
- Position a camera above the map looking down
- Shows actual game world in minimap

**Pros:**
- Truly accurate (shows everything)
- Looks professional

**Cons:**
- Complex to set up
- Performance hit (rendering additional 3D scene)

**For learning: Use Option A (2D Top-Down)**

### Implementation Concepts

#### A. Creating the Map Background

**Steps:**
1. In Roblox Studio, position camera directly above the center of your map
2. Point camera straight down
3. Take a screenshot
4. Upload image to Roblox as a Decal
5. Use the Decal ID as the minimap background ImageLabel

#### B. Calculating Dot Positions

**The math:**
- Map exists in 3D world (X, Z coordinates)
- Minimap exists in 2D UI (X, Y pixel positions)
- Need to convert: World Position → Minimap Position

**Formula:**
```lua
function worldToMinimapPosition(worldPosition, mapCenterWorld, mapSize, minimapFrame)
    -- Calculate offset from map center
    local offsetX = worldPosition.X - mapCenterWorld.X
    local offsetZ = worldPosition.Z - mapCenterWorld.Z

    -- Normalize to -0.5 to 0.5 range
    local normalizedX = offsetX / mapSize
    local normalizedZ = offsetZ / mapSize

    -- Convert to minimap pixel position (center = 0.5, 0.5 in UDim2 scale)
    local minimapX = 0.5 + normalizedX
    local minimapY = 0.5 + normalizedZ

    -- Clamp to 0-1 (keep dots inside minimap)
    minimapX = math.clamp(minimapX, 0, 1)
    minimapY = math.clamp(minimapY, 0, 1)

    return UDim2.new(minimapX, 0, minimapY, 0)
end
```

**Your learning task:**
- Research UDim2 (Roblox's UI positioning system)
- Understand Scale vs. Offset (Scale = percentage, Offset = pixels)
- Practice converting 3D positions to 2D

#### C. Updating Dot Positions

**Continuous update loop:**
```lua
-- In LocalScript
while true do
    wait(0.5)  -- Update twice per second (balance between smoothness and performance)

    -- Update player's own dot
    local myPosition = player.Character.HumanoidRootPart.Position
    MyDot.Position = worldToMinimapPosition(myPosition, mapCenter, mapSize, MinimapFrame)

    -- Update teammate dots
    for _, teammate in ipairs(game.Players:GetPlayers()) do
        if teammate.Team == player.Team and teammate ~= player then
            local teammatePos = teammate.Character.HumanoidRootPart.Position
            -- Update their dot
        end
    end
end
```

### What to Show on the Minimap

**For Rogues:**
- Your position (blue dot)
- Teammate positions (green dots)
- Drop-off Site (yellow marker, always visible)
- Vault (red building outline, always visible)
- Brainrot location (red beacon, only when dropped)

**For Guardians:**
- Your position (blue dot)
- Teammate positions (green dots)
- Vault (green building outline, always visible)
- Brainrot location (red beacon, when stolen or dropped)
- Revealed Rogues (red dots, when Drone ability is active)

---

## Part 8: Building the Elimination Feed

### What It Shows

**Recent game events in scrolling text format:**
- "PlayerA eliminated PlayerB"
- "PlayerC delivered Brainrot!"
- "PlayerD recovered Brainrot!"

**Why it matters:**
- Awareness (know when teammates die)
- Context (understand what's happening around the map)
- Social proof (see other players succeeding/failing)

### Implementation Concepts

#### A. Feed Structure

**GUI layout:**
```
EliminationFeed (ScreenGui)
└─ FeedFrame (Frame, bottom-right corner)
   ├─ Entry1 (TextLabel) ← Most recent
   ├─ Entry2 (TextLabel) ← 2nd most recent
   ├─ Entry3 (TextLabel) ← 3rd most recent
   └─ Entry4 (TextLabel) ← 4th most recent
```

**Only show last 4-5 entries** (older ones disappear)

#### B. Adding New Entries

**When event occurs (e.g., elimination):**
```
1. Server fires RemoteEvent to ALL clients: AddFeedEntry("Player1 eliminated Player2")
2. All clients receive event
3. Each client:
   a. Shifts existing entries down (Entry1 → Entry2, Entry2 → Entry3, etc.)
   b. Adds new entry as Entry1
   c. Deletes Entry5 (oldest, no longer visible)
   d. Fades in the new Entry1
```

**Your implementation task:**
```lua
function addFeedEntry(message)
    -- Shift entries down
    Entry4.Text = Entry3.Text
    Entry3.Text = Entry2.Text
    Entry2.Text = Entry1.Text

    -- Add new entry
    Entry1.Text = message
    Entry1.TextTransparency = 0  -- Fully visible

    -- Fade out after 5 seconds
    wait(5)
    local fadeTween = TweenService:Create(Entry1, TweenInfo.new(1), {TextTransparency = 1})
    fadeTween:Play()
end
```

#### C. Color Coding

**Make events easy to scan:**
- Eliminations → Red text
- Deliveries → Green text
- Recoveries → Blue text

**Example:**
```lua
if message:find("eliminated") then
    Entry1.TextColor3 = Color3.fromRGB(255, 100, 100)  -- Light red
elseif message:find("delivered") then
    Entry1.TextColor3 = Color3.fromRGB(100, 255, 100)  -- Light green
end
```

---

## Part 9: Responsive Design (PC, Mobile, Console)

### Why It Matters

**Players use different devices:**
- PC (large screen, mouse + keyboard)
- Mobile (small screen, touch controls)
- Console (TV screen, gamepad)

**UI should work on ALL of them.**

### Scaling Considerations

#### A. Use Scale, Not Offset

**Bad approach (breaks on different screen sizes):**
```lua
Frame.Size = UDim2.new(0, 400, 0, 300)  -- 400 pixels wide
    -- On small screens: Takes up whole screen
    -- On large screens: Tiny box
```

**Good approach (responsive):**
```lua
Frame.Size = UDim2.new(0.3, 0, 0.2, 0)  -- 30% of screen width, 20% of screen height
    -- Adapts to any screen size
```

#### B. Mobile-Specific Adjustments

**Challenges on mobile:**
- Smaller screen (need larger buttons)
- Touch controls (buttons need more spacing)
- No keyboard (need on-screen buttons for abilities)

**Solution: Detect platform and adjust**
```lua
local UserInputService = game:GetService("UserInputService")

if UserInputService.TouchEnabled and not UserInputService.KeyboardEnabled then
    -- Player is on mobile
    -- Increase button sizes
    PurchaseButton.Size = UDim2.new(0, 120, 0, 60)  -- Bigger
    -- Add on-screen ability buttons
    MobileAbilitiesFrame.Visible = true
else
    -- Player is on PC/Console
    PurchaseButton.Size = UDim2.new(0, 80, 0, 40)  -- Normal
    MobileAbilitiesFrame.Visible = false
end
```

---

## Part 10: Visual Polish & Juice

### What Is "Game Feel" (Juice)?

**"Juice" = Small visual/audio details that make interactions feel satisfying.**

**Examples:**
- Button wiggles when you hover over it
- Screen shakes slightly when you take damage
- Particles burst when you earn Tokens
- UI elements slide in smoothly (not instant pop)

### Juice Techniques for Our Game

#### A. Button Hover Effects

**Make buttons feel clickable:**
```lua
local button = script.Parent

button.MouseEnter:Connect(function()
    -- Scale up slightly
    button.Size = UDim2.new(button.Size.X.Scale * 1.1, 0, button.Size.Y.Scale * 1.1, 0)
    -- Change color
    button.BackgroundColor3 = Color3.fromRGB(100, 150, 255)
end)

button.MouseLeave:Connect(function()
    -- Return to normal
    button.Size = UDim2.new(button.Size.X.Scale / 1.1, 0, button.Size.Y.Scale / 1.1, 0)
    button.BackgroundColor3 = Color3.fromRGB(70, 120, 200)
end)
```

#### B. Screen Shake on Damage

**When player takes damage:**
```lua
function shakeScreen()
    local camera = workspace.CurrentCamera
    local originalCFrame = camera.CFrame

    -- Shake for 0.2 seconds
    for i = 1, 10 do
        local randomOffset = Vector3.new(
            math.random(-1, 1),
            math.random(-1, 1),
            0
        ) * 0.5  -- Shake intensity

        camera.CFrame = originalCFrame * CFrame.new(randomOffset)
        wait(0.02)
    end

    camera.CFrame = originalCFrame  -- Reset
end
```

#### C. Particle Bursts on Token Gain

**Visual celebration:**
```lua
-- Create a ParticleEmitter in the TokenCounter Frame
local particles = TokenFrame.Particles  -- Assumed to exist

function celebrateTokens()
    particles:Emit(20)  -- Burst of 20 particles
end
```

---

## Part 11: Accessibility Considerations

### Colorblind-Friendly Design

**Problem:** 8% of males have some form of color blindness (red-green most common)

**Solutions:**
1. **Don't rely ONLY on color** (use icons + text + color)
   - Bad: Red health bar (no label)
   - Good: Red health bar + "75 HP" text + heart icon

2. **Use high-contrast color pairs:**
   - Blue vs. Orange (instead of green vs. red)
   - Add patterns/textures (e.g., striped background for enemies)

### Text Readability

**Best practices:**
1. **Font size:** Minimum 24px for body text, 36px for headers
2. **Contrast:** Dark text on light backgrounds (or vice versa), avoid gray-on-gray
3. **Font choice:** Simple, readable fonts (e.g., "Gotham", "SourceSans")

### Customizable UI (Advanced)

**Post-MVP feature:**
- Let players adjust UI scale (80% to 120%)
- Toggle elements on/off (hide minimap if they don't want it)

---

## Part 12: Skills You're Learning

### Programming Concepts:
- **UI state management** (open/closed, visible/hidden)
- **Event-driven updates** (UI reacts to game events)
- **Coordinate conversion** (3D world → 2D UI)
- **Animation timing** (tweens, fades, sequences)

### Roblox-Specific Skills:
- ScreenGui and Frame hierarchy
- UDim2 positioning system
- TweenService for smooth animations
- RemoteEvents for UI updates
- UserInputService for platform detection

### Design Skills:
- **Visual hierarchy** (what should players look at first?)
- **Information architecture** (how to organize data)
- **Feedback design** (making actions feel impactful)
- **Responsive design** (working across devices)

---

## Part 13: Your Assignment

### Build a Complete UI System (Week 5 Goal)

**What to deliver:**

1. **Core HUD:**
   - Token counter (top-left, updates on earn/spend)
   - Role indicator (shows "ROGUE" or "GUARDIAN")
   - Health bar (bottom-right, color-coded, updates in real-time)
   - Team scores (top-right, tracks deliveries/recoveries)

2. **Notification system:**
   - Center-screen pop-ups for major events
   - Fade in/out animations
   - Color-coded (green = good, red = bad, blue = info)

3. **Shop GUI:**
   - Opens in HQ areas
   - Shows at least 3 purchasable items (speed boost, health boost, smoke grenades)
   - Server validates all purchases
   - Updates Token count after purchase

4. **Minimap:**
   - Shows player position (blue dot)
   - Shows teammate positions (green dots)
   - Shows key landmarks (Vault, Drop-off Site)
   - Updates in real-time (every 0.5s)

5. **Elimination feed:**
   - Shows last 4 events
   - Color-coded by event type
   - Fades out after 5 seconds

6. **Visual polish:**
   - Button hover effects
   - Smooth animations (no instant pops)
   - Consistent color scheme across all UI

**Testing criteria:**
- UI works on both PC and mobile (responsive sizing)
- All elements update correctly (no stale data)
- Shop prevents invalid purchases (server-validated)
- Minimap accurately shows positions

### Bonus Challenges:

1. **Add a settings menu:**
   - Music volume slider
   - SFX volume slider
   - UI scale adjustment

2. **Create loading screen:**
   - Shows when player joins
   - Displays game rules/tips
   - Fades out when assets load

3. **Implement kill cam:**
   - When eliminated, show spectator view of killer's perspective
   - Helps players learn from mistakes

---

## Resources for Deeper Learning

### Roblox Documentation:
- **ScreenGui** - Container for all UI
- **TweenService** - Animation system
- **UDim2** - UI positioning
- **ViewportFrame** - Rendering 3D in UI

### Game Design Reading:
- **"The Art of Screenshake" (YouTube)** - Game feel techniques
- **"UI Design in Games" GDC talks** - Professional UI principles

### YouTube Tutorials:
- "How to Make a Shop GUI in Roblox"
- "Creating a Minimap System"
- "Advanced UI Animation with TweenService"

---

## Next Tutorial Preview

In **Tutorial 6: Testing, Balancing & Security**, you'll learn:
- Comprehensive testing methodologies (solo, multiplayer, stress testing)
- Balancing the economy (Token earn rates, upgrade costs)
- Anti-exploit patterns (beyond what we've covered)
- Performance optimization (reducing lag)
- Preparing for MVP launch

**Before starting Tutorial 6:**
- All UI should be functional and polished
- Shop system should work without bugs
- Minimap should accurately track positions
- Game should feel professional (good UX)

---

## Final Thoughts

**UI is the player's window into your game.** Bad UI can make a great game feel broken. Great UI can make an average game feel polished.

**Prioritize clarity over beauty.** It's better to have ugly UI that works perfectly than beautiful UI that confuses players.

**Test on multiple devices.** What looks great on your PC might be unreadable on a phone. Always test mobile before finalizing designs.

**Iterate based on feedback.** Watch someone play your game without instructions. If they don't know where to look or what buttons do, your UI needs improvement.

You're on the final stretch of MVP development! One more tutorial to go. 🎨🖼️
