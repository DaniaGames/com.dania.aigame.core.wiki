# AI Game - Complete Quick Reference Guide

This is the definitive reference for all public APIs, methods, properties, events, and enums that students can use in their AI implementations.

---

## 🎯 BaseAI - Your Main Class

**What you extend**: `public class MyAI : BaseAI`

### Required Methods (Must Override)
```csharp
protected override void ConfigureStats()     // Allocate your 20 stat points
protected override void StartAI()           // Initialize and subscribe to events
protected override void ExecuteAI()         // Main AI logic (called every 0.5s)
```

### Optional Methods (Can Override)
```csharp
protected override string SetName()         // Set custom AI name (default: random name)
```

### Core Properties
```csharp
// Your capabilities
float VisionRange { get; }               // How far you can see
float ProjectileRange { get; }           // How far you can throw

// Current state
bool IsAlive                            // Are you alive?
bool HasTarget                          // Do you have an enemy targeted?
bool IsDodging                          // Are you currently dodging?
bool IsReloading                        // Are you reloading?
bool IsThrowing                         // Are you throwing?

// Your identity
string MyName { get; set; }             // Your AI's name
Detectable MyDetectable                 // Your team info
FlagCarrier MyFlagCarrier               // Your flag carrying component
NavMeshAgent NavMeshAgent               // Your movement component

// Static access
static IReadOnlyList<BaseAI> All        // All AI agents in game
```

---

## 👁️ Perception - What You Can See

### Get Snapshots
```csharp
var enemies = GetVisibleEnemiesSnapshot();      // Enemy agents
var allies = GetVisibleAlliesSnapshot();       // Friendly agents
var powerUps = GetVisiblePowerUpsSnapshot();   // Power-ups
var flags = GetVisibleFlagsSnapShot();         // Flags

// Check if you can see specific objects
bool CanSeeTarget(Detectable target);
```

### Perception Data Types
```csharp
// PerceivedAgent (enemies/allies)
public readonly struct PerceivedAgent
{
    public readonly int Id;           // Unique ID
    public readonly Vector3 Position; // World position
    public readonly int Frame;        // When data was captured
}

// PerceivedPowerUp
public readonly struct PerceivedPowerUp
{
    public readonly int Id;           // Unique ID for consumption
    public readonly Vector3 Position; // World position
    public readonly int Frame;        // When data was captured
}

// PerceivedFlag
public readonly struct PerceivedFlag
{
    public readonly Vector3 Position; // World position
    public readonly Team Team;        // Which team owns it
    public readonly int Frame;        // When data was captured
}
```

---

## 🎯 Targeting System

### Target Management
```csharp
RefreshOrAcquireTarget();                    // Find/update target automatically
bool TryGetTarget(out PerceivedAgent target) // Get current target safely
void RemoveTarget()                          // Clear current target
bool TrySetTargetById(int id)               // Target specific enemy by ID
bool RefreshTarget()                         // Update existing target
```

---

## 🚶 Movement & Navigation

### Basic Movement
```csharp
MoveTo(Vector3 destination)         // Navigate to position
StrafeTo(Vector3 destination)       // Move while keeping current facing
StopMoving()                        // Stop all movement
FaceTarget(Vector3 worldPosition)   // Turn to face position
```

### Dodge System
```csharp
StartDodge(Vector3 direction)       // Dodge in direction
bool CanDodge()                     // Check if dodge available
```

### Check Movement Status
```csharp
// Check if you've reached destination
if (!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f)
{
    // Arrived at destination
}
```

---

## ⚔️ Combat System

### Throwing/Attacking
```csharp
bool ThrowBallAt(PerceivedAgent target)     // Attack target
```

### Ball Information
```csharp
public class Ball
{
    public bool Armed { get; }              // Is ball dangerous?
    public Detectable Parent { get; }       // Who threw it?
}
```

---

## 📊 Stats System

### Stat Types & Effects
```csharp
public enum StatType
{
    Speed,          // Movement speed (max 10 points, 1 point = 1 m/s)
    VisionRange,    // Vision distance (1 point = 10 meters)
    ProjectileRange,// Attack range (1 point = 10 meters)
    ReloadSpeed,    // Shooting speed (1 point = 0.1s faster reload)
    DodgeCooldown   // Dodge frequency (1 point = 1s less cooldown, max 5)
}

// Allocate stats in ConfigureStats()
protected bool AllocateStat(StatType stat, float value);
```

### Example Stat Builds
```csharp
// Speed Runner (20 points)
AllocateStat(StatType.Speed, 10);           // Max speed
AllocateStat(StatType.VisionRange, 6);      // Good vision
AllocateStat(StatType.DodgeCooldown, 4);    // Frequent dodging

// Sniper (20 points)
AllocateStat(StatType.ProjectileRange, 8);  // Long range attacks
AllocateStat(StatType.VisionRange, 8);      // Long vision
AllocateStat(StatType.ReloadSpeed, 4);      // Fast shooting

// Balanced Fighter (20 points)
AllocateStat(StatType.Speed, 5);            // Decent speed
AllocateStat(StatType.VisionRange, 5);      // Decent vision
AllocateStat(StatType.ProjectileRange, 5);  // Decent range
AllocateStat(StatType.ReloadSpeed, 3);      // Faster reload
AllocateStat(StatType.DodgeCooldown, 2);    // Better dodging
```

---

## 🔔 Events - Subscribe in StartAI()

### Vision Events
```csharp
EnemyEnterVision += OnEnemySpotted;         // Enemy comes into view
EnemyExitVision += OnEnemyLost;             // Enemy leaves view
FriendlyEnterVision += OnAllySpotted;       // Ally comes into view
FriendlyExitVision += OnAllyLost;           // Ally leaves view
PowerUpEnterVision += OnPowerUpSpotted;     // Power-up spotted
PowerUpExitVision += OnPowerUpLost;         // Power-up lost
```

### Combat Events
```csharp
BallDetected += OnIncomingBall;             // Ball heading towards you
VisibleFriendlyDeath += OnAllyDied;         // Ally was killed
DodgeComplete += OnDodgeFinished;           // Dodge maneuver finished
```

### Flag Events (CTF Mode)
```csharp
FlagEnter += OnFlagSpotted;                 // Flag spotted (takes Team param)
FlagExit += OnFlagLost;                     // Flag lost from view (takes Team param)
```

### Lifecycle Events
```csharp
Death += OnDeath;                           // You died
Respawned += OnRespawned;                   // You respawned
StartSpectate += OnStartSpectating;         // Started spectating
EndSpectate += OnEndSpectating;             // Stopped spectating
```

### Game Events
```csharp
GameManager.Instance.SuddenDeathActivated += OnSuddenDeath; // Sudden death started
```

---

## 💊 Power-ups & Buffs

### Managing Buffs
```csharp
var buffs = GetActiveBuffs();               // See current buffs
bool TryConsumePowerup(int powerUpId);      // Consume power-up by ID

// Example usage
var powerUps = GetVisiblePowerUpsSnapshot();
if (powerUps.Count > 0)
{
    var closest = powerUps[0];
    MoveTo(closest.Position);

    if (Vector3.Distance(transform.position, closest.Position) < 2f)
    {
        TryConsumePowerup(closest.Id);
    }
}
```

### Buff Information
```csharp
public class Buff
{
    public float lifeTime { get; }          // Total buff duration
    public string BuffName { get; }         // Name of buff
    public float GetTimeRemaining()         // Time left on buff
}
```

---

## 🏴 Capture The Flag

### CTF System Access
```csharp
CaptureTheFlag.Instance                     // Singleton access

// Get flag positions
Vector3? GetDiscoverableEnemyFlagPosition(BaseAI requestingAgent);
Vector3? GetOwnFlagPosition(BaseAI requestingAgent);
```

### Flag Carrying
```csharp
MyFlagCarrier.HasFlag                       // Are you carrying a flag?
```

### CTF Events
```csharp
CaptureTheFlag.Instance.FlagPickedUp += OnFlagPickedUp;     // Team picked up flag
CaptureTheFlag.Instance.FlagDropped += OnFlagDropped;       // Team dropped flag
CaptureTheFlag.Instance.FlagCaptured += OnFlagCaptured;     // Team scored
CaptureTheFlag.Instance.FlagReturned += OnFlagReturned;     // Flag returned to base
```

---

## 🎯 Control Point

### Control Point Access
```csharp
ControlPoint.Instance                       // Singleton access

// Key properties
Team CurrentTeam                            // Who's contesting the point
bool OTActive                               // Is overtime active?
float ControlTime                           // Time needed to capture
Dictionary<Team, float> captureProgress     // Capture progress per team
```

### Control Point States
```csharp
public enum CPState
{
    Uncontested,    // No one on point
    Flipping,       // Point changing control
    Controlled,     // Team controls point
    Overtime,       // Overtime mode
    GameOver,       // Game ended
    Deplete,        // Losing control
    Locked          // Point locked
}
```

### Control Point Events
```csharp
ControlPoint.Instance.PointChanged += OnPointStateChanged;  // Point state changed
```

---

## 🎮 Game Manager

### Global Game Access
```csharp
GameManager.Instance                        // Singleton access

// Key properties
GameObject Objective { get; }               // Current game objective (if any)

// Events
event System.Action SuddenDeathActivated    // Sudden death mode started
```

---

## 👥 Teams & Identity

### Team System
```csharp
public enum Team
{
    Red,    // Red team
    Blue,   // Blue team
    None,   // No team (neutral)
    Both    // Both teams (contested)
}

// Your team
Team myTeam = MyDetectable.TeamID;
```

### Detectable System
```csharp
public class Detectable
{
    public Team TeamID { get; }             // Team affiliation
}
```

---

## 📋 Common AI Patterns

### Basic AI Template
```csharp
public class MyAI : BaseAI
{
    protected override void ConfigureStats()
    {
        // Allocate exactly 20 points
        AllocateStat(StatType.Speed, 5);
        AllocateStat(StatType.VisionRange, 8);
        AllocateStat(StatType.ProjectileRange, 4);
        AllocateStat(StatType.ReloadSpeed, 3);
    }

    protected override string SetName()
    {
        return "MyAwesome_AI"; // Custom name
    }

    protected override void StartAI()
    {
        // Subscribe to events
        EnemyEnterVision += OnEnemySpotted;
        BallDetected += OnIncomingBall;
    }

    protected override void ExecuteAI()
    {
        if (!IsAlive) return;

        // Priority 1: Combat
        if (HasTarget && TryGetTarget(out var target))
        {
            float distance = Vector3.Distance(transform.position, target.Position);

            if (distance <= ProjectileRange)
            {
                StopMoving();
                ThrowBallAt(target);
            }
            else
            {
                MoveTo(target.Position);
            }
            return;
        }

        // Priority 2: Find enemies
        RefreshOrAcquireTarget();
        if (HasTarget) return;

        // Priority 3: Collect power-ups
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0 && GetActiveBuffs().Count == 0)
        {
            MoveTo(powerUps[0].Position);
            if (Vector3.Distance(transform.position, powerUps[0].Position) < 2f)
            {
                TryConsumePowerup(powerUps[0].Id);
            }
            return;
        }

        // Priority 4: Patrol
        Patrol();
    }

    private void OnEnemySpotted()
    {
        RefreshOrAcquireTarget();
    }

    private void OnIncomingBall(Ball ball)
    {
        if (CanDodge())
        {
            Vector3 dodgeDir = Vector3.Cross((ball.transform.position - transform.position).normalized, Vector3.up);
            StartDodge(dodgeDir);
        }
    }
}
```

### Emergency Dodge
```csharp
void OnIncomingBall(Ball ball)
{
    if (CanDodge())
    {
        Vector3 ballDirection = (ball.transform.position - transform.position).normalized;
        Vector3 dodgeDirection = Vector3.Cross(ballDirection, Vector3.up).normalized;
        StartDodge(dodgeDirection);
    }
}
```

### CTF Flag Logic
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team != MyDetectable.TeamID)
        {
            // Enemy flag - capture it
            if (!MyFlagCarrier.HasFlag)
            {
                MoveTo(flag.Position);
            }
        }
        else
        {
            // Our flag
            if (MyFlagCarrier.HasFlag)
            {
                // Return enemy flag to our base
                MoveTo(flag.Position);
            }
        }
    }
}
```

### Control Point Strategy
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    // Overtime = critical priority
    if (controlPoint.OTActive)
    {
        MoveTo(controlPoint.transform.position);
        return;
    }

    // Normal priority based on point status
    Team contestants = controlPoint.CurrentTeam;

    if (contestants == Team.None || contestants != MyDetectable.TeamID)
    {
        // Contest the point
        MoveTo(controlPoint.transform.position);
    }
    else
    {
        // We control it - defend nearby
        float distance = Vector3.Distance(transform.position, controlPoint.transform.position);
        if (distance > 8f)
        {
            MoveTo(controlPoint.transform.position);
        }
    }
}
```

### Event-Driven Behavior
```csharp
protected override void StartAI()
{
    // Subscribe to events for reactive behavior
    EnemyEnterVision += () => {
        Debug.Log("Enemy spotted - switching to combat mode!");
        RefreshOrAcquireTarget();
    };

    GameManager.Instance.SuddenDeathActivated += () => {
        Debug.Log("SUDDEN DEATH - all units to objectives!");
        // Sudden death strategy
    };

    BallDetected += (ball) => {
        if (CanDodge())
        {
            // Emergency dodge
            Vector3 escapeDir = (transform.position - ball.transform.position).normalized;
            StartDodge(escapeDir);
        }
    };
}
```

---

## 🛠️ Debug & Utilities

### Debugging Your AI
```csharp
Debug.Log($"Agent {MyName}: Current target: {(HasTarget ? "Yes" : "No")}");
Debug.DrawLine(transform.position, target.Position, Color.red, 1f);

// Check data freshness
int frameAge = Time.frameCount - target.Frame;
if (frameAge > 30) // Data older than ~0.5 seconds
{
    Debug.Log("Target data is stale!");
}
```

---

## ⚠️ Common Gotchas

### Movement
- Always check `!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f` to detect arrival
- Use `StopMoving()` before precise aiming
- `StrafeTo()` maintains facing direction while moving

### Combat
- Check `!IsReloading && !IsThrowing` before attacking
- Verify target is in range: `Vector3.Distance(transform.position, target.Position) <= ProjectileRange`

### Perception
- Cache snapshots: `var enemies = GetVisibleEnemiesSnapshot();` - don't call multiple times per frame
- Check data age with `Frame` property for stale data detection
- Use `TryGetTarget()` for safe target access

### Power-ups
- Check `GetActiveBuffs().Count == 0` to avoid collecting redundant buffs
- Get within 2 units before calling `TryConsumePowerup()`

### Events
- Always subscribe in `StartAI()`, never in `ExecuteAI()`
- Use lambda expressions or methods for event handlers
- Event handlers should be fast - don't do heavy computation

---

## 🎯 Quick Tips

- **Start Simple**: Basic combat → Add perception → Add objectives → Add coordination
- **Performance**: Cache expensive calls, use efficient algorithms
- **Strategy**: Balance immediate threats with long-term objectives
- **Debugging**: Use Debug.Log and Debug.DrawLine liberally
- **Testing**: Test against different enemy types and scenarios

Remember: The best AI balances reactive behavior (events) with proactive planning (ExecuteAI)!