# BaseAI

This page documents the requested **fields, properties, events, and methods** from `BaseAI`. The page also contains examples of how to use the various fields and methods.

## Stats
Each agent has 5 different stats, these stats decides the agents abilities in game. The stats are set at the beginning of the game, and cannot be changed during gameplay. This means that the stats are allocated when an agent spawns.

An agent has a maximum of 20 statpoints to allocate. These points can be used on the following stats

### Supported Stat Types
| StatType         | Effect (from implementation)                                                                 | Notes |
|------------------|-----------------------------------------------------------------------------------------------|-------|
| `Speed`          | Increases the agent's movement speed | Movement cap enforced at 10 points. 1 point = 1 m/s|
| `VisionRange`    | Increases the agent's range of vision | Makes the vision longer, 1 point = 10 meters|
| `ProjectileRange`| Increases the distance that the agent can throw a ball | Longer throw/attack reach, 1 point = 10 meters |
| `ReloadSpeed`    | Increases the agent's reload speed | The time between throws is reduced, 1 point = 0.1 sec reduction |
| `DodgeCooldown`  | Reduce the agent's dodge cooldown | Lowers the cooldown by 1 second for each point, capped at 5 second (5 points) |

# Fields 

## VisionRange
```csharp
public float VisionRange { get; }
```
Maximum distance this AI can see targets.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    Debug.Log($"My vision range is: {VisionRange} meters");
    
    // Check if something is within vision range
    Vector3 somePosition = new Vector3(10, 0, 5);
    float distance = Vector3.Distance(transform.position, somePosition);
    
    if (distance <= VisionRange)
    {
        Debug.Log("Position is within vision range!");
    }
}
```
**Strategic Application**: VisionRange determines your tactical awareness and engagement distance.

**Key Uses:**
- **Range Checking**: Validate if targets are within detection range before engaging
- **Positioning**: Maintain optimal distance from objectives based on vision capabilities
- **Stat Planning**: Higher vision allows for earlier threat detection and better situational awareness
- **Combat Range**: Coordinate vision range with projectile range for effective combat positioning

**Performance Tip**: Cache this value rather than checking it repeatedly - it doesn't change during gameplay.

## ProjectileRange
```csharp
public float ProjectileRange { get; }
```
Maximum horizontal distance the AI will attempt to throw projectiles.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    Debug.Log($"My projectile range is: {ProjectileRange} meters");
    
    // Check if a position is within projectile range
    Vector3 targetPosition = new Vector3(15, 0, 8);
    float distance = Vector3.Distance(transform.position, targetPosition);
    
    if (distance <= ProjectileRange)
    {
        Debug.Log("Target is within projectile range!");
    }
}
```
**Combat Mechanics**: ProjectileRange defines your maximum effective combat distance and engagement envelope.

**Tactical Applications:**
- **Engagement Distance**: Only attempt throws when targets are within this range
- **Positioning Strategy**: Maintain distance at 70-80% of max range for optimal accuracy
- **Stat Synergy**: Coordinate with VisionRange to ensure you can see what you can hit
- **Combat Flow**: Use this to determine when to advance (enemy out of range) or retreat (enemy too close)

**Important**: Projectiles drop over distance - shorter ranges have higher accuracy.

## IsDodging
```csharp
public bool IsDodging { get; }
```
Whether the AI is currently dodging.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (IsDodging)
    {
        Debug.Log("Currently dodging, cannot move");
        return;
    }
    
    Debug.Log("Not dodging, can perform normal actions");
}
```

## All
```csharp
public static IReadOnlyList<BaseAI> All => all;
```
Global list of all active BaseAI instances.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Find nearest ally
    BaseAI nearestAlly = null;
    float closestDistance = float.MaxValue;
    
    foreach (BaseAI ai in BaseAI.All)
    {
        if (ai == this) continue; // Skip self
        if (ai.MyDetectable.TeamID != MyDetectable.TeamID) continue; // Skip enemies
        
        float distance = Vector3.Distance(transform.position, ai.transform.position);
        if (distance < closestDistance)
        {
            closestDistance = distance;
            nearestAlly = ai;
        }
    }
    
    if (nearestAlly != null)
    {
        Debug.Log($"Nearest ally is {nearestAlly.name} at {closestDistance} meters");
    }
}
```

## CurrentTarget
```csharp
public PerceivedAgent? CurrentTarget { get; }
```
Current target snapshot if any.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (CurrentTarget.HasValue)
    {
        var target = CurrentTarget.Value;
        Debug.Log($"Current target ID: {target.Id} at position: {target.Position}");
        
        // Face the target
        FaceTarget(target.Position);
        
        // Try to attack
        ThrowBallAt(target);
    }
}
```

## HasTarget
```csharp
public bool HasTarget => CurrentTarget.HasValue;
```
True if CurrentTarget has a value.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (HasTarget)
    {
        // We have a target, engage in combat
        if (TryGetTarget(out var target))
        {
            FaceTarget(target.Position);
            ThrowBallAt(target);
        }
    }
    else
    {
        // No target, look for one or patrol
        RefreshOrAcquireTarget();
        
        if (!HasTarget)
        {
            // Still no target, patrol
            Patrol();
        }
    }
}
```

## MyDetectable
```csharp
public Detectable MyDetectable { get; }
```
The Detectable component for this agent, used for team identification and AI perception.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    Debug.Log($"I am on team: {MyDetectable.TeamID}");

    // Check if another agent is on my team
    foreach (BaseAI otherAgent in BaseAI.All)
    {
        if (otherAgent.MyDetectable.TeamID == MyDetectable.TeamID && otherAgent != this)
        {
            Debug.Log($"{otherAgent.name} is my ally");
        }
    }
}
```

## MyName
```csharp
public string MyName { get; }
```
The display name of this agent.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    Debug.Log($"My name is: {MyName}");
}
```

## IsAlive
```csharp
public bool IsAlive { get; }
```
Whether this agent is currently alive (not dead/respawning).

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (!IsAlive)
    {
        Debug.Log("I am dead, cannot take actions");
        return;
    }

    // Normal AI behavior only when alive
    RefreshOrAcquireTarget();
}
```

## MyFlagCarrier
```csharp
protected FlagCarrier MyFlagCarrier { get; }
```
Access to this agent's FlagCarrier component if present.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (MyFlagCarrier.HasFlag)
    {
        Debug.Log("I'm carrying the flag! Running to base!");
        // Run to friendly base when carrying flag
        Vector3 friendlyBase = GetFriendlyBasePosition();
        MoveTo(friendlyBase);
    }
    else
    {
        // Normal combat behavior
        if (HasTarget)
        {
            // Engage enemies
        }
    }
}
```

## NavMeshAgent
```csharp
public NavMeshAgent NavMeshAgent { get; }
```
The NavMeshAgent used for navigation.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Check if we've reached our destination
    if (!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f)
    {
        Debug.Log("Reached destination!");
        
        // Set a new random destination
        Vector3 randomPoint = transform.position + Random.insideUnitSphere * 10f;
        randomPoint.y = transform.position.y;
        MoveTo(randomPoint);
    }
    
    // Check movement speed
    Debug.Log($"Current movement speed: {NavMeshAgent.velocity.magnitude}");
}
```

# Events

## FriendlyEnterVision
```csharp
protected event Action FriendlyEnterVision;
```
Raised when a friendly enters vision.

### Usage Example
```csharp
protected override void StartAI()
{
    FriendlyEnterVision += OnFriendlySpotted;
}

void OnFriendlySpotted()
{
    Debug.Log("Friendly agent spotted!");
    // Could coordinate with the friendly or change formation
}
```

## FriendlyExitVision
```csharp
protected event Action FriendlyExitVision;
```
Raised when a friendly exits vision.

### Usage Example
```csharp
protected override void StartAI()
{
    FriendlyExitVision += OnFriendlyLost;
}

void OnFriendlyLost()
{
    Debug.Log("Lost sight of friendly agent");
    // Could search for the lost ally or reposition
}
```

## EnemyEnterVision
```csharp
protected event Action EnemyEnterVision;
```
Raised when an enemy enters vision.

### Usage Example
```csharp
protected override void StartAI()
{
    EnemyEnterVision += OnEnemySpotted;
}

void OnEnemySpotted()
{
    Debug.Log("Enemy spotted! Engaging!");
    // Immediately target the enemy
    RefreshOrAcquireTarget();
}
```

## EnemyExitVision
```csharp
protected event Action EnemyExitVision;
```
Raised when an enemy exits vision.

### Usage Example
```csharp
protected override void StartAI()
{
    EnemyExitVision += OnEnemyLost;
}

void OnEnemyLost()
{
    Debug.Log("Enemy lost from sight");
    // Search last known position or find new target
    RefreshOrAcquireTarget();
}
```

## VisibleFriendlyDeath
```csharp
protected event Action VisibleFriendlyDeath;
```
Raised when a visible friendly dies.

### Usage Example
```csharp
protected override void StartAI()
{
    VisibleFriendlyDeath += OnAllyDied;
}

void OnAllyDied()
{
    Debug.Log("An ally has been eliminated!");
    // Could become more aggressive or defensive
    // Maybe seek revenge on nearby enemies
}
```

## PowerUpEnterVision
```csharp
protected event Action PowerUpEnterVision;
```
Raised when a power-up enters vision range.

### Usage Example
```csharp
protected override void StartAI()
{
    PowerUpEnterVision += OnPowerUpSpotted;
}

void OnPowerUpSpotted()
{
    Debug.Log("Power-up spotted!");

    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0 && GetActiveBuffs().Count == 0)
    {
        // Move to closest power-up if we have no active buffs
        var closest = powerUps[0];
        float closestDistance = Vector3.Distance(transform.position, closest.Position);

        for (int i = 1; i < powerUps.Count; i++)
        {
            float distance = Vector3.Distance(transform.position, powerUps[i].Position);
            if (distance < closestDistance)
            {
                closest = powerUps[i];
                closestDistance = distance;
            }
        }

        MoveTo(closest.Position);
    }
}
```

## PowerUpExitVision
```csharp
protected event Action PowerUpExitVision;
```
Raised when a power-up exits vision range.

### Usage Example
```csharp
protected override void StartAI()
{
    PowerUpExitVision += OnPowerUpLost;
}

void OnPowerUpLost()
{
    Debug.Log("Lost sight of power-up");
    // Could search for other power-ups or return to normal behavior
}
```

## FlagEnter
```csharp
protected event Action<Team> FlagEnter;
```
Raised when a flag enters vision range.

### Usage Example
```csharp
protected override void StartAI()
{
    FlagEnter += OnFlagSpotted;
}

void OnFlagSpotted(Team flagTeam)
{
    if (flagTeam != MyDetectable.TeamID)
    {
        Debug.Log("Enemy flag spotted!");

        var flags = GetVisibleFlagsSnapShot();
        foreach (var flag in flags)
        {
            if (flag.Team != MyDetectable.TeamID)
            {
                // Move to capture enemy flag
                MoveTo(flag.Position);
                break;
            }
        }
    }
    else
    {
        Debug.Log("Our team's flag spotted");
    }
}
```

## FlagExit
```csharp
protected event Action<Team> FlagExit;
```
Raised when a flag exits vision range.

### Usage Example
```csharp
protected override void StartAI()
{
    FlagExit += OnFlagLost;
}

void OnFlagLost(Team flagTeam)
{
    if (flagTeam != MyDetectable.TeamID)
    {
        Debug.Log("Lost sight of enemy flag");
        // Could search last known position or look for other objectives
    }
}
```

## BallDetected
```csharp
protected event Action<Ball> BallDetected;
```
Raised when an enemy ball is detected.

### Usage Example
```csharp
protected override void StartAI()
{
    BallDetected += OnIncomingBall;
}

void OnIncomingBall(Ball ball)
{
    Debug.Log("Incoming projectile detected!");
    
    if (CanDodge())
    {
        // Calculate dodge direction away from ball
        Vector3 ballDirection = (ball.transform.position - transform.position).normalized;
        Vector3 dodgeDirection = Vector3.Cross(ballDirection, Vector3.up).normalized;
        StartDodge(dodgeDirection);
    }
}
```

## Respawned
```csharp
protected event Action Respawned;
```
Raised when the agent respawns.

### Usage Example
```csharp
protected override void StartAI()
{
    Respawned += OnRespawned;
}

void OnRespawned()
{
    Debug.Log("I have respawned!");
    // Reset any custom state variables
    // Maybe seek revenge on the agent who eliminated you
}
```

## Death
```csharp
protected event Action Death;
```
Raised when the agent dies.

### Usage Example
```csharp
protected override void StartAI()
{
    Death += OnDeath;
}

void OnDeath()
{
    Debug.Log("I have been eliminated!");
    // Could send final message to team or log statistics
}
```

## DodgeComplete
```csharp
protected event Action DodgeComplete;
```
Raised when a dodge finishes.

### Usage Example
```csharp
protected override void StartAI()
{
    DodgeComplete += OnDodgeFinished;
}

void OnDodgeFinished()
{
    Debug.Log("Dodge completed!");
    // Resume normal combat behavior
    // Maybe counter-attack the enemy who made us dodge
    if (HasTarget)
    {
        RefreshOrAcquireTarget();
    }
}
```

# Methods

## ConfigureStats
Configures the AI's stats. This method is called when the game starts. See AllocateStat to learn how to use it. The method is abstract and needs to be overwritten.

```csharp
protected override void ConfigureStats()
{
    // Must allocate exactly 20 points total
    // Example implementations:
}
```

### Stat Build Examples

#### Aggressive Combat Build
```csharp
protected override void ConfigureStats()
{
    AllocateStat(StatType.ProjectileRange, 8);  // Long range attacks
    AllocateStat(StatType.ReloadSpeed, 6);      // Fast shooting
    AllocateStat(StatType.VisionRange, 4);      // Decent vision
    AllocateStat(StatType.Speed, 2);            // Slow but deadly
    // Total: 20 points - Focus on ranged combat
}
```

#### Speed Runner Build
```csharp
protected override void ConfigureStats()
{
    AllocateStat(StatType.Speed, 10);           // Maximum speed (capped)
    AllocateStat(StatType.VisionRange, 6);      // Good vision for navigation
    AllocateStat(StatType.DodgeCooldown, 4);    // Frequent dodging
    // Total: 20 points - Focus on mobility and flag capture
}
```

#### Balanced Build
```csharp
protected override void ConfigureStats()
{
    AllocateStat(StatType.Speed, 5);            // Moderate speed
    AllocateStat(StatType.VisionRange, 6);      // Good vision
    AllocateStat(StatType.ProjectileRange, 5);  // Decent range
    AllocateStat(StatType.ReloadSpeed, 2);      // Some reload speed
    AllocateStat(StatType.DodgeCooldown, 2);    // Some dodge ability
    // Total: 20 points - Well-rounded for any situation
}
```

#### Scout Build
```csharp
protected override void ConfigureStats()
{
    AllocateStat(StatType.VisionRange, 10);     // Maximum vision
    AllocateStat(StatType.Speed, 8);            // High speed
    AllocateStat(StatType.DodgeCooldown, 2);    // Escape ability
    // Total: 20 points - Focus on reconnaissance and information gathering
}
```

## ExecuteAI
This method executes every time the AI can make a decision. The standard interval is every 0.5 seconds. This is where your main AI logic goes.

```csharp
protected override void ExecuteAI()
{
    // Your AI decision-making code here
    // Called every 0.5 seconds while alive
}
```

### ExecuteAI Implementation Patterns

#### Priority-Based Decision Making
```csharp
protected override void ExecuteAI()
{
    if (!IsAlive) return; // Always check if alive first

    // Priority 1: Emergency dodge if ball incoming (handled by events)

    // Priority 2: Flag objectives
    if (MyFlagCarrier.HasFlag)
    {
        ReturnWithFlag();
        return;
    }

    // Priority 3: Combat
    if (HasTarget)
    {
        EngageTarget();
        return;
    }

    // Priority 4: Look for enemies
    RefreshOrAcquireTarget();
    if (HasTarget)
    {
        return; // Will engage next frame
    }

    // Priority 5: Collect power-ups
    if (GetActiveBuffs().Count == 0)
    {
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            MoveTo(powerUps[0].Position);
            return;
        }
    }

    // Priority 6: Seek objectives (flags, patrol, etc.)
    SeekObjectives();
}

void EngageTarget()
{
    if (TryGetTarget(out var target))
    {
        float distance = Vector3.Distance(transform.position, target.Position);

        if (distance > ProjectileRange)
        {
            MoveTo(target.Position); // Close distance
        }
        else if (distance < 3f)
        {
            // Too close, back away
            Vector3 retreat = transform.position - target.Position;
            MoveTo(transform.position + retreat.normalized * 5f);
        }
        else
        {
            StopMoving();
            ThrowBallAt(target);
        }
    }
}
```

#### State Machine Pattern
```csharp
protected enum AIState { Patrol, Combat, FlagCapture, PowerUpCollection, Retreat }
protected AIState currentState = AIState.Patrol;

protected override void ExecuteAI()
{
    if (!IsAlive) return;

    switch (currentState)
    {
        case AIState.Patrol:
            PatrolBehavior();
            break;
        case AIState.Combat:
            CombatBehavior();
            break;
        case AIState.FlagCapture:
            FlagCaptureBehavior();
            break;
        case AIState.PowerUpCollection:
            PowerUpCollectionBehavior();
            break;
        case AIState.Retreat:
            RetreatBehavior();
            break;
    }

    // Check for state transitions
    UpdateStateTransitions();
}

protected void UpdateStateTransitions()
{
    // Example state transition logic
    if (HasTarget && currentState != AIState.Combat)
    {
        currentState = AIState.Combat;
    }
    else if (MyFlagCarrier.HasFlag && currentState != AIState.FlagCapture)
    {
        currentState = AIState.FlagCapture;
    }
    // Add more transition logic...
}
```

## SetName
Sets the name for your AI agent. This method is called automatically during initialization, but you can override it to provide a custom name.

```csharp
protected virtual string SetName()
```

### Usage Example
```csharp
protected override string SetName()
{
    return "MyAwesomeAI";
}
```
**Name Display**: The name returned by this method will be used as your AI's display name in the game interface and debug messages.

**Default Behavior**: If not overridden, the method picks a random name from a predefined list.

**Best Practices:**
- Return a descriptive name that helps identify your AI strategy
- Keep names reasonably short for UI display
- You can use dynamic names based on your AI configuration

### Dynamic Naming Example
```csharp
protected override string SetName()
{
    // Create name based on stat allocation
    if (VisionRange > 8)
        return "Scout_AI";
    else if (ProjectileRange > 8)
        return "Sniper_AI";
    else if (Speed > 8)
        return "Runner_AI";
    else
        return "Balanced_AI";
}
```

## StartAI
This method runs when the game starts after ConfigureStats(). Use this method to prepare your AI for the game, such as setting up event listeners and initializing variables.

```csharp
protected override void StartAI()
{
    // Subscribe to events and initialize variables
}
```

### StartAI Best Practices

#### Complete Event Setup
```csharp
protected override void StartAI()
{
    // Combat events
    EnemyEnterVision += OnEnemySpotted;
    EnemyExitVision += OnEnemyLost;
    BallDetected += OnIncomingProjectile;

    // Power-up events
    PowerUpEnterVision += OnPowerUpDiscovered;
    PowerUpExitVision += OnPowerUpLost;

    // Flag events (for CTF mode)
    FlagEnter += OnFlagDiscovered;
    FlagExit += OnFlagLost;

    // Lifecycle events
    Death += OnAgentDeath;
    Respawned += OnAgentRespawned;
    DodgeComplete += OnDodgeFinished;

    // Friendly events
    FriendlyEnterVision += OnAllySpotted;
    VisibleFriendlyDeath += OnAllyDied;

    // Initialize custom variables
    InitializeCustomState();
}

void InitializeCustomState()
{
    // Set up any custom variables, timers, or state
    lastPatrolTime = Time.time;
    targetPowerUpID = -1;
    combatMode = false;

    // Set initial destination for patrol
    SetRandomPatrolDestination();
}
```

#### Defensive Programming Pattern
```csharp
protected override void StartAI()
{
    // Always check for null components
    if (MyFlagCarrier == null)
    {
        Debug.LogWarning($"{MyName}: No FlagCarrier component found!");
    }

    // Validate initial state
    if (MyDetectable?.TeamID == Team.None)
    {
        Debug.LogError($"{MyName}: Invalid team assignment!");
    }

    // Subscribe to essential events with error handling
    try
    {
        EnemyEnterVision += OnEnemySpotted;
        BallDetected += OnIncomingProjectile;

        // Log successful initialization
        Debug.Log($"{MyName} AI initialized successfully on team {MyDetectable.TeamID}");
    }
    catch (System.Exception ex)
    {
        Debug.LogError($"{MyName}: Error during AI initialization: {ex.Message}");
    }
}
```

## AllocateStat
To allocate stats to the agent, you can call the AllocateStat method. StatType is the stat you want to allocate, value is the value to add. The method returns true if the allocation was successful.

```csharp 
protected bool AllocateStat(StatType stat, float value);
```

### StatType
To allocate a stat you need to use the StatType enum
```csharp 
public enum StatType { Speed, VisionRange, ProjectileRange, ReloadSpeed, DodgeCooldown }
```

### Usage Example
**Stat Allocation**: This demonstrates the fundamental stat allocation process that defines your AI's capabilities.

**Key Concepts:**
- **Total Budget**: Exactly 20 points must be allocated across all stats
- **Permanent Decision**: Stats cannot be changed once allocated during ConfigureStats()
- **Performance Impact**: Each stat point provides linear improvement to that capability
- **Build Strategy**: This extreme example creates maximum speed at the cost of all other abilities

**Strategic Consideration**: Pure builds excel in one area but are vulnerable in others.
```csharp 
protected override void ConfigureStats()
{
    AllocateStat(StatType.Speed, 20);
}
```

### Balanced Build Example

**Balanced Strategy**: This build provides competent performance across multiple areas without extreme specialization.
```csharp
protected override void ConfigureStats()
{
    AllocateStat(StatType.Speed, 5);           // 5 points - moderate speed
    AllocateStat(StatType.VisionRange, 8);     // 8 points - good vision
    AllocateStat(StatType.ProjectileRange, 4); // 4 points - decent range
    AllocateStat(StatType.ReloadSpeed, 3);     // 3 points - faster reloads
    // Total: 20 points
}
```
**Versatile Performance**: This balanced allocation provides competent capability across all areas.

**Stat Distribution Logic:**
- **Moderate Speed (5)**: Adequate mobility without sacrificing other abilities
- **Strong Vision (8)**: Primary strength - excellent situational awareness
- **Decent Range (4)**: Sufficient combat capability for most engagements
- **Fast Reload (3)**: Enhanced combat sustainability through faster firing rate

**Tactical Role**: Ideal for general-purpose AI that adapts to various situations rather than specializing in one role.

## MoveTo
Issues a pathfind command toward a world-space destination.

```csharp
public void MoveTo(Vector3 destination);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Move to a specific position
    Vector3 targetPosition = new Vector3(10, 0, 5);
    MoveTo(targetPosition);
    
    Debug.Log($"Moving to position: {targetPosition}");
}
```
**Core Movement**: MoveTo is the primary method for AI navigation using Unity's NavMesh system.

**Key Features:**
- **Pathfinding**: Automatically calculates optimal route around obstacles
- **NavMesh Integration**: Uses Unity's navigation system for intelligent movement
- **Interruption**: New MoveTo calls cancel previous movement commands
- **Validation**: Automatically handles invalid destinations (unreachable areas)

**Best Practices:**
- Check `NavMeshAgent.pathPending` before issuing new movement commands
- Use `NavMeshAgent.remainingDistance` to detect arrival at destination
- Combine with targeting for pursuit and positioning behaviors

## StrafeTo
Moves while keeping current facing (no agent rotation). Useful for strafing around enemies while maintaining aim.

```csharp
public void StrafeTo(Vector3 destination);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (HasTarget && TryGetTarget(out var target))
    {
        // Face the target
        FaceTarget(target.Position);

        // Strafe to the side while keeping target in sight
        Vector3 toTarget = (target.Position - transform.position).normalized;
        Vector3 strafeDirection = Vector3.Cross(toTarget, Vector3.up).normalized;
        Vector3 strafePosition = transform.position + strafeDirection * 5f;

        StrafeTo(strafePosition);
    }
}
```

### Advanced Strafe Patterns

#### Circular Strafing
```csharp
float strafeAngle = 0f;
bool strafeClockwise = true;

void CircularStrafe(PerceivedAgent target)
{
    FaceTarget(target.Position);

    // Calculate circular movement around target
    float radius = 8f; // Distance to maintain from target
    strafeAngle += (strafeClockwise ? 1f : -1f) * Time.deltaTime * 2f;

    Vector3 offset = new Vector3(
        Mathf.Cos(strafeAngle) * radius,
        0f,
        Mathf.Sin(strafeAngle) * radius
    );

    Vector3 strafePosition = target.Position + offset;
    StrafeTo(strafePosition);

    // Change direction occasionally
    if (Random.value < 0.1f) // 10% chance per frame
    {
        strafeClockwise = !strafeClockwise;
    }
}
```

#### Defensive Strafing
```csharp
void DefensiveStrafe(PerceivedAgent threat)
{
    FaceTarget(threat.Position);

    // Strafe away from multiple enemies
    var enemies = GetVisibleEnemiesSnapshot();
    Vector3 averageEnemyPosition = Vector3.zero;

    foreach (var enemy in enemies)
    {
        averageEnemyPosition += enemy.Position;
    }
    averageEnemyPosition /= enemies.Count;

    // Move perpendicular to average enemy position
    Vector3 toEnemies = (averageEnemyPosition - transform.position).normalized;
    Vector3 strafeDirection = Vector3.Cross(toEnemies, Vector3.up).normalized;

    // Add some randomness to avoid predictability
    strafeDirection += Random.insideUnitSphere * 0.3f;
    strafeDirection.y = 0f;
    strafeDirection.Normalize();

    Vector3 strafeTarget = transform.position + strafeDirection * 6f;
    StrafeTo(strafeTarget);
}
```

## StopMoving
Immediately stops movement, clears path, and resets strafing.

```csharp
public void StopMoving();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (HasTarget && TryGetTarget(out var target))
    {
        float distance = Vector3.Distance(transform.position, target.Position);
        
        if (distance > ProjectileRange * 0.3f && distance < ProjectileRange * 0.8f)
        {
            // We're at optimal range, stop moving and shoot
            StopMoving();
            ThrowBallAt(target);
        }
    }
}
```
**Movement Control**: StopMoving provides precise control over AI positioning for tactical situations.

**Key Applications:**
- **Combat Positioning**: Stop at optimal range for accurate shooting
- **Precision Actions**: Halt movement for actions requiring stable positioning
- **State Transitions**: Clear movement when switching between behaviors
- **Emergency Stops**: Immediately halt movement in dangerous situations

**Technical Details**: Clears NavMesh path, stops strafing, and resets movement state completely.

## ThrowBallAt
Convenience method to face and throw at a perceived target (validated same-frame visibility).

```csharp
public bool ThrowBallAt(PerceivedAgent target);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (HasTarget && TryGetTarget(out var target))
    {
        float distance = Vector3.Distance(transform.position, target.Position);
        
        if (distance <= ProjectileRange)
        {
            if (ThrowBallAt(target))
            {
                Debug.Log("Successfully threw ball at target!");
            }
            else
            {
                Debug.Log("Could not throw (reloading or target lost)");
            }
        }
    }
}
```
**Combat Method**: ThrowBallAt handles targeting, facing, and projectile launching in a single convenient call.

**Key Features:**
- **Automatic Facing**: Rotates agent toward target before throwing
- **Range Validation**: Only throws if target is within ProjectileRange
- **Visibility Check**: Verifies target is still visible on same frame
- **Return Value**: `true` if projectile was launched, `false` if conditions weren't met

**Failure Conditions**: Returns `false` when reloading, target out of range, target not visible, or dodging.

## CanDodge
Returns whether a dodge can start (not dodging and off cooldown).

```csharp
public bool CanDodge();
```

### Usage Example
```csharp
void OnIncomingBall(Ball ball)
{
    if (CanDodge())
    {
        Vector3 ballDirection = (ball.transform.position - transform.position).normalized;
        Vector3 dodgeDirection = Vector3.Cross(ballDirection, Vector3.up).normalized;
        StartDodge(dodgeDirection);
    }
    else
    {
        Debug.Log("Cannot dodge - still on cooldown!");
    }
}
```

## StartDodge
Starts a dodge in a given direction if not on cooldown.

```csharp
public void StartDodge(Vector3 direction);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Dodge randomly when health is low (example logic)
    if (Random.value < 0.1f && CanDodge()) // 10% chance per decision
    {
        Vector3 randomDirection = Random.insideUnitSphere;
        randomDirection.y = 0; // Keep on ground
        randomDirection.Normalize();

        StartDodge(randomDirection);
    }
}
```

### Advanced Dodge Patterns

#### Predictive Ball Dodging
```csharp
void OnIncomingBall(Ball ball)
{
    if (!CanDodge()) return;

    // Calculate ball trajectory
    Vector3 ballVelocity = ball.GetComponent<Rigidbody>().velocity;
    Vector3 ballPosition = ball.transform.position;

    // Predict where ball will be when it reaches our position
    float timeToReachUs = Vector3.Distance(ballPosition, transform.position) / ballVelocity.magnitude;
    Vector3 predictedBallPosition = ballPosition + ballVelocity * timeToReachUs;

    // Dodge perpendicular to predicted impact direction
    Vector3 impactDirection = (predictedBallPosition - transform.position).normalized;
    Vector3 dodgeDirection = Vector3.Cross(impactDirection, Vector3.up).normalized;

    // Choose left or right based on which has more open space
    Vector3 leftOption = transform.position + dodgeDirection * 5f;
    Vector3 rightOption = transform.position - dodgeDirection * 5f;

    // Use right option if left would take us closer to enemies
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count > 0)
    {
        float leftDistanceToEnemies = Vector3.Distance(leftOption, enemies[0].Position);
        float rightDistanceToEnemies = Vector3.Distance(rightOption, enemies[0].Position);

        dodgeDirection = rightDistanceToEnemies > leftDistanceToEnemies ? -dodgeDirection : dodgeDirection;
    }

    StartDodge(dodgeDirection);
}
```

#### Combat Dodge Roll
```csharp
bool isInDangerousPosition = false;

void CheckDangerousPosition()
{
    var enemies = GetVisibleEnemiesSnapshot();
    int nearbyEnemies = 0;

    foreach (var enemy in enemies)
    {
        float distance = Vector3.Distance(transform.position, enemy.Position);
        if (distance < 8f) nearbyEnemies++;
    }

    isInDangerousPosition = nearbyEnemies >= 2;
}

protected override void ExecuteAI()
{
    CheckDangerousPosition();

    if (isInDangerousPosition && CanDodge())
    {
        // Dodge toward allies or away from enemies
        Vector3 escapeDirection = CalculateEscapeDirection();
        StartDodge(escapeDirection);
    }
}

Vector3 CalculateEscapeDirection()
{
    var enemies = GetVisibleEnemiesSnapshot();
    var allies = GetVisibleAlliesSnapshot();

    Vector3 awayFromEnemies = Vector3.zero;
    foreach (var enemy in enemies)
    {
        Vector3 direction = transform.position - enemy.Position;
        float distance = direction.magnitude;
        if (distance > 0)
        {
            awayFromEnemies += direction.normalized / distance; // Closer enemies have more influence
        }
    }

    Vector3 towardAllies = Vector3.zero;
    if (allies.Count > 0)
    {
        foreach (var ally in allies)
        {
            towardAllies += (ally.Position - transform.position).normalized;
        }
        towardAllies /= allies.Count;
    }

    // Combine both influences
    Vector3 escapeDirection = (awayFromEnemies.normalized + towardAllies.normalized * 0.5f).normalized;
    escapeDirection.y = 0f;

    return escapeDirection;
}
```

#### Evasive Maneuvers
```csharp
float lastDodgeTime = 0f;
int consecutiveDodges = 0;

void PerformEvasiveManeuvers()
{
    if (!CanDodge()) return;

    // Don't dodge too frequently
    if (Time.time - lastDodgeTime < 2f) return;

    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count == 0) return;

    // Calculate threat level
    float threatLevel = 0f;
    Vector3 avgThreatDirection = Vector3.zero;

    foreach (var enemy in enemies)
    {
        float distance = Vector3.Distance(transform.position, enemy.Position);
        float threat = Mathf.Max(0f, 15f - distance) / 15f; // Higher threat when closer
        threatLevel += threat;

        Vector3 directionToEnemy = (enemy.Position - transform.position).normalized;
        avgThreatDirection += directionToEnemy * threat;
    }

    // Only dodge if threat is significant
    if (threatLevel > 1.5f)
    {
        avgThreatDirection.Normalize();

        // Dodge perpendicular to average threat direction
        Vector3 dodgeDirection = Vector3.Cross(avgThreatDirection, Vector3.up).normalized;

        // Alternate dodge direction to be unpredictable
        if (consecutiveDodges % 2 == 1)
        {
            dodgeDirection = -dodgeDirection;
        }

        StartDodge(dodgeDirection);
        lastDodgeTime = Time.time;
        consecutiveDodges++;
    }
}
```

## CanSeeTarget
Tests whether a Detectable is within FOV and unobstructed by occluders.

```csharp
public bool CanSeeTarget(Detectable target);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Check all enemies to see which ones we can actually see
    foreach (BaseAI enemy in BaseAI.All)
    {
        if (enemy.MyDetectable.TeamID != MyDetectable.TeamID)
        {
            if (CanSeeTarget(enemy.MyDetectable))
            {
                Debug.Log($"I can see enemy: {enemy.name}");
            }
        }
    }
}
```

## GetVisibleEnemiesSnapshot
Returns a fresh array of visible enemies for the current frame.

```csharp
public IReadOnlyList<PerceivedAgent> GetVisibleEnemiesSnapshot();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    var enemies = GetVisibleEnemiesSnapshot();
    
    if (enemies.Count > 0)
    {
        Debug.Log($"I can see {enemies.Count} enemies");
        
        // Target the closest enemy
        PerceivedAgent closest = enemies[0];
        float closestDistance = Vector3.Distance(transform.position, closest.Position);
        
        for (int i = 1; i < enemies.Count; i++)
        {
            float distance = Vector3.Distance(transform.position, enemies[i].Position);
            if (distance < closestDistance)
            {
                closest = enemies[i];
                closestDistance = distance;
            }
        }
        
        SetTarget(closest);
    }
}
```

## GetVisibleAlliesSnapshot
Returns a fresh array of visible allies for the current frame.

```csharp
public IReadOnlyList<PerceivedAgent> GetVisibleAlliesSnapshot();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    var allies = GetVisibleAlliesSnapshot();
    
    if (allies.Count > 0)
    {
        Debug.Log($"I can see {allies.Count} allies");
        
        // Stay close to allies for support
        Vector3 allyCenter = Vector3.zero;
        foreach (var ally in allies)
        {
            allyCenter += ally.Position;
        }
        allyCenter /= allies.Count;
        
        // Move toward ally group if too far away
        float distanceToGroup = Vector3.Distance(transform.position, allyCenter);
        if (distanceToGroup > 10f)
        {
            MoveTo(allyCenter);
        }
    }
}
```

## TryGetTarget
Tries to get the current target snapshot.

```csharp
public bool TryGetTarget(out PerceivedAgent target);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (TryGetTarget(out var target))
    {
        Debug.Log($"Current target: {target.Id} at {target.Position}");
        
        // Check if target is still in range
        float distance = Vector3.Distance(transform.position, target.Position);
        if (distance <= ProjectileRange)
        {
            ThrowBallAt(target);
        }
        else
        {
            MoveTo(target.Position);
        }
    }
    else
    {
        Debug.Log("No current target");
    }
}
```

## RefreshTarget
Refreshes CurrentTarget to this frame's snapshot if still visible; otherwise clears the target.

```csharp
public bool RefreshTarget();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (RefreshTarget())
    {
        Debug.Log("Target refreshed and still visible");
        // Continue with current target
    }
    else
    {
        Debug.Log("Target lost, looking for new one");
        RefreshOrAcquireTarget();
    }
}
```

## RemoveTarget
Clears the current target.

```csharp
public void RemoveTarget();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (HasTarget && TryGetTarget(out var target))
    {
        // If target is too far away, give up on it
        float distance = Vector3.Distance(transform.position, target.Position);
        if (distance > VisionRange * 2f)
        {
            Debug.Log("Target too far away, removing target");
            RemoveTarget();
        }
    }
}
```

## RefreshOrAcquireTarget
Keeps the same target if still visible; otherwise acquires the first visible enemy (if any).

```csharp
public void RefreshOrAcquireTarget();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Try to acquire or refresh a target
    RefreshOrAcquireTarget();
    
    if (HasTarget)
    {
        Debug.Log("Found or maintained a target!");
    }
    else
    {
        Debug.Log("No targets available");
    }
}
```

## FaceTarget
Faces toward a world-space position.

```csharp
public void FaceTarget(Vector3 worldPosition);
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Face a specific position
    Vector3 importantPosition = new Vector3(10, 0, 5);
    FaceTarget(importantPosition);

    Debug.Log($"Now facing toward position: {importantPosition}");
}
```

## GetVisiblePowerUpsSnapshot
Returns a fresh array of visible power-ups for the current frame.

```csharp
public IReadOnlyList<PerceivedPowerUp> GetVisiblePowerUpsSnapshot();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    var powerUps = GetVisiblePowerUpsSnapshot();

    if (powerUps.Count > 0 && GetActiveBuffs().Count == 0)
    {
        Debug.Log($"Found {powerUps.Count} power-ups");

        // Move to the closest power-up
        PerceivedPowerUp closest = powerUps[0];
        float closestDistance = Vector3.Distance(transform.position, closest.Position);

        foreach (var powerUp in powerUps)
        {
            float distance = Vector3.Distance(transform.position, powerUp.Position);
            if (distance < closestDistance)
            {
                closest = powerUp;
                closestDistance = distance;
            }
        }

        MoveTo(closest.Position);
    }
}
```

## GetVisibleFlagsSnapShot
Returns a fresh array of visible flags for the current frame.

```csharp
public IReadOnlyList<PerceivedFlag> GetVisibleFlagsSnapShot();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team != MyDetectable.TeamID)
        {
            Debug.Log($"Enemy flag spotted at: {flag.Position}");

            if (!MyFlagCarrier.HasFlag)
            {
                // Go capture the enemy flag
                MoveTo(flag.Position);
                break;
            }
        }
        else
        {
            Debug.Log($"Our flag spotted at: {flag.Position}");

            if (MyFlagCarrier.HasFlag)
            {
                // Return our flag to capture
                MoveTo(flag.Position);
                break;
            }
        }
    }
}
```

## TryConsumePowerup
Attempts to consume a power-up by its ID.

```csharp
public bool TryConsumePowerup(int id);
```

### Usage Example
```csharp
int targetPowerUpID = -1;

protected override void ExecuteAI()
{
    // If we reached a power-up location, try to consume it
    if (targetPowerUpID != -1)
    {
        if (TryConsumePowerup(targetPowerUpID))
        {
            Debug.Log("Successfully consumed power-up!");
            targetPowerUpID = -1; // Reset
        }
        else
        {
            Debug.Log("Could not consume power-up (already taken or not in range)");
            targetPowerUpID = -1; // Reset anyway
        }
    }
}

void OnPowerUpSpotted()
{
    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0)
    {
        var closest = powerUps[0];
        targetPowerUpID = closest.Id;
        MoveTo(closest.Position);
    }
}
```

## GetActiveBuffs
Returns a list of all currently active buffs on this agent.

```csharp
public IReadOnlyList<Buff> GetActiveBuffs();
```

### Usage Example
```csharp
protected override void ExecuteAI()
{
    var activeBuffs = GetActiveBuffs();

    Debug.Log($"I have {activeBuffs.Count} active buffs");

    foreach (var buff in activeBuffs)
    {
        Debug.Log($"Active buff: {buff.BuffName}, Time remaining: {buff.timeRemaining:F1}s");

        // Adjust behavior based on active buffs
        if (buff.BuffName == "Speed Boost")
        {
            // Be more aggressive when fast
            RefreshOrAcquireTarget();
        }
        else if (buff.BuffName == "Poison")
        {
            // Play more defensively when poisoned
            if (HasTarget)
            {
                RemoveTarget(); // Retreat
            }
        }
    }

    // Only collect new power-ups if we have no active buffs
    if (activeBuffs.Count == 0)
    {
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            MoveTo(powerUps[0].Position);
        }
    }
}
```

# Complete AI Example

Here's a comprehensive example showing how to combine multiple BaseAI features:

```csharp
public class ComprehensiveAI : BaseAI
{
    int targetPowerUpID = -1;
    Vector3 lastKnownEnemyPosition;
    float powerUpCooldown = 0f;

    protected override void ConfigureStats()
    {
        // Balanced build focusing on mobility and vision
        AllocateStat(StatType.Speed, 6);
        AllocateStat(StatType.VisionRange, 8);
        AllocateStat(StatType.ProjectileRange, 3);
        AllocateStat(StatType.ReloadSpeed, 2);
        AllocateStat(StatType.DodgeCooldown, 1);
    }

    protected override void StartAI()
    {
        // Subscribe to all important events
        EnemyEnterVision += OnEnemySpotted;
        PowerUpEnterVision += OnPowerUpSpotted;
        FlagEnter += OnFlagSpotted;
        BallDetected += OnIncomingBall;
        Death += OnDeath;
        Respawned += OnRespawned;
    }

    protected override void ExecuteAI()
    {
        if (!IsAlive) return;

        // Update cooldowns
        if (powerUpCooldown > 0) powerUpCooldown -= 0.5f;

        // Priority 1: Flag capture/return
        if (MyFlagCarrier.HasFlag)
        {
            ReturnFlag();
            return;
        }

        // Priority 2: Combat
        if (HasTarget && TryGetTarget(out var target))
        {
            EngageCombat(target);
            return;
        }

        // Priority 3: Look for enemies
        RefreshOrAcquireTarget();
        if (HasTarget)
        {
            return; // Combat will handle next frame
        }

        // Priority 4: Collect power-ups (if not on cooldown)
        if (powerUpCooldown <= 0 && GetActiveBuffs().Count == 0)
        {
            if (SeekPowerUps()) return;
        }

        // Priority 5: Seek flags
        if (SeekEnemyFlag()) return;

        // Priority 6: Patrol/explore
        Patrol();
    }

    void ReturnFlag()
    {
        var flags = GetVisibleFlagsSnapShot();
        foreach (var flag in flags)
        {
            if (flag.Team == MyDetectable.TeamID)
            {
                MoveTo(flag.Position);
                return;
            }
        }

        // Move toward center if can't see our flag
        MoveTo(Vector3.zero);
    }

    void EngageCombat(PerceivedAgent target)
    {
        float distance = Vector3.Distance(transform.position, target.Position);

        if (distance > ProjectileRange)
        {
            // Close distance
            MoveTo(target.Position);
        }
        else if (distance < ProjectileRange * 0.3f)
        {
            // Too close, back away while facing target
            Vector3 awayDirection = (transform.position - target.Position).normalized;
            Vector3 backOffPosition = transform.position + awayDirection * 5f;
            FaceTarget(target.Position);
            StrafeTo(backOffPosition);
        }
        else
        {
            // Good range, attack
            StopMoving();
            ThrowBallAt(target);
        }
    }

    bool SeekPowerUps()
    {
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            var closest = powerUps[0];
            float closestDistance = Vector3.Distance(transform.position, closest.Position);

            foreach (var powerUp in powerUps)
            {
                float distance = Vector3.Distance(transform.position, powerUp.Position);
                if (distance < closestDistance)
                {
                    closest = powerUp;
                    closestDistance = distance;
                }
            }

            targetPowerUpID = closest.Id;
            MoveTo(closest.Position);

            // Try to consume if we're close
            if (closestDistance < 2f)
            {
                if (TryConsumePowerup(targetPowerUpID))
                {
                    targetPowerUpID = -1;
                    powerUpCooldown = 10f; // Don't seek power-ups for 10 seconds
                }
            }

            return true;
        }

        return false;
    }

    bool SeekEnemyFlag()
    {
        var flags = GetVisibleFlagsSnapShot();
        foreach (var flag in flags)
        {
            if (flag.Team != MyDetectable.TeamID)
            {
                MoveTo(flag.Position);
                return true;
            }
        }

        return false;
    }

    void Patrol()
    {
        if (!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f)
        {
            // Pick new random destination
            Vector3 randomPoint = transform.position + UnityEngine.Random.insideUnitSphere * 15f;
            randomPoint.y = transform.position.y;
            MoveTo(randomPoint);
        }
    }

    #region Event Handlers

    void OnEnemySpotted()
    {
        RefreshOrAcquireTarget();
    }

    void OnPowerUpSpotted()
    {
        // Will be handled in ExecuteAI priority system
    }

    void OnFlagSpotted(Team flagTeam)
    {
        if (flagTeam != MyDetectable.TeamID)
        {
            Debug.Log("Enemy flag spotted!");
        }
    }

    void OnIncomingBall(Ball ball)
    {
        if (CanDodge())
        {
            Vector3 ballDirection = (ball.transform.position - transform.position).normalized;
            Vector3 dodgeDirection = Vector3.Cross(ballDirection, Vector3.up).normalized;
            StartDodge(dodgeDirection);
        }
    }

    void OnDeath()
    {
        targetPowerUpID = -1;
        powerUpCooldown = 0f;
    }

    void OnRespawned()
    {
        Debug.Log($"{MyName} has respawned and is ready for action!");
    }

    #endregion
}
```

# Best Practices and Troubleshooting

## Performance Tips

### Efficient Decision Making
```csharp
protected override void ExecuteAI()
{
    // Cache expensive operations
    if (Time.frameCount % 10 == 0) // Only update every 10 frames
    {
        cachedEnemies = GetVisibleEnemiesSnapshot();
        cachedPowerUps = GetVisiblePowerUpsSnapshot();
    }

    // Use early returns to avoid unnecessary processing
    if (!IsAlive) return;

    // Process in order of importance
    if (ProcessCombat()) return;
    if (ProcessObjectives()) return;
    ProcessExploration();
}
```

### Smart Targeting
```csharp
void SmartTargetSelection()
{
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count == 0) return;

    PerceivedAgent bestTarget = enemies[0];
    float bestScore = CalculateTargetScore(bestTarget);

    foreach (var enemy in enemies)
    {
        float score = CalculateTargetScore(enemy);
        if (score > bestScore)
        {
            bestTarget = enemy;
            bestScore = score;
        }
    }

    SetTarget(bestTarget);
}

float CalculateTargetScore(PerceivedAgent enemy)
{
    float distance = Vector3.Distance(transform.position, enemy.Position);
    float distanceScore = 1f - (distance / VisionRange); // Prefer closer targets

    // Add other factors like enemy health, threat level, etc.
    return distanceScore;
}
```

## Common Pitfalls and Solutions

### Problem: AI Gets Stuck in Corners
**Solution**: Add stuck detection and recovery
```csharp
Vector3 lastPosition;
float stuckTimer = 0f;
const float STUCK_THRESHOLD = 2f;

void CheckIfStuck()
{
    float distanceMoved = Vector3.Distance(transform.position, lastPosition);

    if (distanceMoved < 0.1f && NavMeshAgent.hasPath)
    {
        stuckTimer += Time.deltaTime;

        if (stuckTimer > STUCK_THRESHOLD)
        {
            // Try a random direction to unstuck
            Vector3 randomDirection = Random.insideUnitSphere * 10f;
            randomDirection.y = 0f;
            MoveTo(transform.position + randomDirection);

            stuckTimer = 0f;
        }
    }
    else
    {
        stuckTimer = 0f;
    }

    lastPosition = transform.position;
}
```

### Problem: AI Ignores Power-ups
**Solution**: Proper power-up prioritization
```csharp
bool ShouldCollectPowerUp()
{
    // Don't collect if we already have buffs
    if (GetActiveBuffs().Count > 0) return false;

    // Don't collect if we're carrying the flag
    if (MyFlagCarrier.HasFlag) return false;

    // Don't collect if enemies are too close
    var enemies = GetVisibleEnemiesSnapshot();
    foreach (var enemy in enemies)
    {
        if (Vector3.Distance(transform.position, enemy.Position) < 8f)
            return false;
    }

    return true;
}
```

### Problem: Poor Combat Performance
**Solution**: Smart range management
```csharp
void OptimalCombatPositioning(PerceivedAgent target)
{
    float distance = Vector3.Distance(transform.position, target.Position);
    float optimalRange = ProjectileRange * 0.7f; // 70% of max range

    if (distance > ProjectileRange)
    {
        // Too far, close distance
        MoveTo(target.Position);
    }
    else if (distance < optimalRange * 0.5f)
    {
        // Too close, back away
        Vector3 retreatDirection = (transform.position - target.Position).normalized;
        MoveTo(transform.position + retreatDirection * optimalRange);
    }
    else if (distance > optimalRange)
    {
        // Good range, stop and shoot
        StopMoving();
        FaceTarget(target.Position);
        ThrowBallAt(target);
    }
    else
    {
        // Perfect range, strafe while shooting
        Vector3 strafeDirection = Vector3.Cross((target.Position - transform.position).normalized, Vector3.up).normalized;
        StrafeTo(transform.position + strafeDirection * 3f);
        ThrowBallAt(target);
    }
}
```

## Debugging Tips

### Visual Debugging
```csharp
protected override void ExecuteAI()
{
    // Use Debug.DrawLine for visual debugging
    if (HasTarget && TryGetTarget(out var target))
    {
        Debug.DrawLine(transform.position, target.Position, Color.red, 0.5f);
    }

    var powerUps = GetVisiblePowerUpsSnapshot();
    foreach (var powerUp in powerUps)
    {
        Debug.DrawLine(transform.position, powerUp.Position, Color.green, 0.5f);
    }

    // Log important state changes
    if (lastLoggedState != currentAIState)
    {
        Debug.Log($"{MyName}: State changed from {lastLoggedState} to {currentAIState}");
        lastLoggedState = currentAIState;
    }
}
```

### State Validation
```csharp
void ValidateAIState()
{
    // Ensure we have required components
    if (MyDetectable == null)
        Debug.LogError($"{MyName}: Missing Detectable component!");

    if (NavMeshAgent == null)
        Debug.LogError($"{MyName}: Missing NavMeshAgent component!");

    // Validate stat allocation
    float totalStats = VisionRange + ProjectileRange; // Add all stats
    if (Mathf.Abs(totalStats - 20f) > 0.1f)
        Debug.LogWarning($"{MyName}: Total stats = {totalStats}, should be 20!");
}
```

## Team Coordination Patterns

### Information Sharing
```csharp
void ShareIntelWithTeam()
{
    var allies = GetVisibleAlliesSnapshot();
    if (allies.Count == 0) return;

    // Share enemy positions (example - would need actual communication system)
    var enemies = GetVisibleEnemiesSnapshot();
    foreach (var enemy in enemies)
    {
        // In a real implementation, you'd need a team communication system
        Debug.Log($"{MyName}: Enemy spotted at {enemy.Position}");
    }
}
```

### Formation Movement
```csharp
void MaintainFormationWithAllies()
{
    var allies = GetVisibleAlliesSnapshot();
    if (allies.Count == 0) return;

    // Calculate formation center
    Vector3 formationCenter = transform.position;
    foreach (var ally in allies)
    {
        formationCenter += ally.Position;
    }
    formationCenter /= (allies.Count + 1);

    // Maintain distance from formation center
    float distanceFromCenter = Vector3.Distance(transform.position, formationCenter);
    const float idealFormationRadius = 8f;

    if (distanceFromCenter > idealFormationRadius * 1.5f)
    {
        // Too far from formation, move closer
        MoveTo(formationCenter);
    }
    else if (distanceFromCenter < idealFormationRadius * 0.5f)
    {
        // Too close, spread out
        Vector3 spreadDirection = (transform.position - formationCenter).normalized;
        MoveTo(transform.position + spreadDirection * idealFormationRadius);
    }
}
```

Remember: The key to good AI is not just using these methods, but combining them intelligently based on the situation. Start simple and gradually add complexity as you understand how each piece works!