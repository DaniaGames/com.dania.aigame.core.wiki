# CaptureTheFlag

This page documents the **CaptureTheFlag** singleton class and **Flag** objects from the Capture The Flag game mode. The page contains examples of how to use the various properties, methods, and events.

## Overview
The Capture The Flag system provides access to flags, flag zones, and game events through the CaptureTheFlag singleton. Your AI uses this to get information about flag states and react to game events.

**Important Note**: Use `GetDiscoverableEnemyFlagPosition()` and `GetOwnFlagPosition()` methods or the perception system (`GetVisibleFlagsSnapShot()`) to access flag information. Flag zones are arrays of possible locations that change each round.

# CaptureTheFlag Class

## Properties

### Instance
```csharp
public static CaptureTheFlag Instance { get; }
```
Singleton instance to access the CaptureTheFlag manager.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var ctf = CaptureTheFlag.Instance;
    Debug.Log("Accessing CTF manager");
}
```



### RedFlagZones
```csharp
public FlagZone[] RedFlagZones { get; }
```
Array of possible red team flag zones. The system randomly selects one zone per round.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var redZones = CaptureTheFlag.Instance.RedFlagZones;

    if (redZones != null && redZones.Length > 0)
    {
        foreach (var zone in redZones)
        {
            Vector3 zonePosition = zone.transform.position;
            Debug.Log($"Red zone at: {zonePosition}");
        }

        // Note: The actual active zone is selected internally and changes each round
    }
}
```

### BlueFlagZones
```csharp
public FlagZone[] BlueFlagZones { get; }
```
Array of possible blue team flag zones. The system randomly selects one zone per round.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var blueZones = CaptureTheFlag.Instance.BlueFlagZones;

    if (blueZones != null && blueZones.Length > 0)
    {
        foreach (var zone in blueZones)
        {
            Vector3 zonePosition = zone.transform.position;
            Debug.Log($"Blue zone at: {zonePosition}");
        }

        // Note: The actual active zone is selected internally and changes each round
    }
}
```

## Events

### FlagPickedUp
```csharp
public event Action<Team> FlagPickedUp;
```
Raised when a flag is picked up. The Team parameter indicates which team's flag was picked up.

#### Usage Example
```csharp
protected override void StartAI()
{
    CaptureTheFlag.Instance.FlagPickedUp += OnFlagPickedUp;
}

private void OnFlagPickedUp(Team flagTeam)
{
    Debug.Log($"Flag picked up by team: {flagTeam}");
    
    if (flagTeam == MyDetectable.TeamID)
    {
        Debug.Log("Our flag was taken!");
    }
    else
    {
        Debug.Log("Enemy flag was taken!");
    }
}
```
**Tactical Significance**: This event triggers the moment ANY flag changes from stationary to carried.

**Response Strategies:**
- **Your flag taken** (`flagTeam == MyDetectable.TeamID`): Switch to defensive/pursuit mode, hunt the flag carrier
- **Enemy flag taken** (`flagTeam != MyDetectable.TeamID`): Provide escort/support for your flag carrier
- **Both flags taken**: High-intensity situation requiring careful positioning

**Timing**: React immediately - don't wait for the next AI update cycle. Flag situations change rapidly in CTF.

### FlagDropped
```csharp
public event Action<Team> FlagDropped;
```
Raised when a flag is dropped. The Team parameter indicates which team's flag was dropped.

#### Usage Example
```csharp
protected override void StartAI()
{
    CaptureTheFlag.Instance.FlagDropped += OnFlagDropped;
}

private void OnFlagDropped(Team flagTeam)
{
    Debug.Log($"Flag dropped by team: {flagTeam}");
    
    if (flagTeam == MyDetectable.TeamID)
    {
        Debug.Log("Our flag was dropped!");
    }
    else
    {
        Debug.Log("Enemy flag was dropped!");
    }
}
```
**Critical Opportunity**: Dropped flags are vulnerable and can be picked up by either team.

**Immediate Actions:**
- **Your flag dropped**: Rush to recover it before enemies can return it to their base
- **Enemy flag dropped**: Secure it quickly before they can recover and escape
- **Priority Assessment**: Dropped flags often require immediate attention over other objectives

**Window of Opportunity**: Flags remain dropped until picked up - time is critical for recovery.

### FlagCaptured
```csharp
public event Action<Team> FlagCaptured;
```
Raised when a flag is captured (scored). The Team parameter indicates which team's flag was captured.

#### Usage Example
```csharp
protected override void StartAI()
{
    CaptureTheFlag.Instance.FlagCaptured += OnFlagCaptured;
}

private void OnFlagCaptured(Team flagTeam)
{
    Debug.Log($"Flag captured by team: {flagTeam}");
    
    if (flagTeam != MyDetectable.TeamID)
    {
        Debug.Log("Enemy scored!");
    }
    else
    {
        Debug.Log("We scored!");
    }
}
```
**Match Impact**: This event signals a successful flag capture (points scored) and flag reset.

**Strategic Implications:**
- **Your team scored**: Celebrate briefly, then prepare for enemy counter-attack
- **Enemy team scored**: Analyze what went wrong, adjust defensive strategy
- **Map Reset**: Flags return to new random spawn locations after capture

**Momentum Shift**: Captures often indicate which team has tactical advantage - adapt your strategy accordingly.

### FlagReturned
```csharp
public event Action<Team> FlagReturned;
```
Raised when a flag is returned to its base. The Team parameter indicates which team's flag was returned.

#### Usage Example
```csharp
protected override void StartAI()
{
    CaptureTheFlag.Instance.FlagReturned += OnFlagReturned;
}

private void OnFlagReturned(Team flagTeam)
{
    Debug.Log($"Flag returned by team: {flagTeam}");
    
    if (flagTeam == MyDetectable.TeamID)
    {
        Debug.Log("Our flag was returned!");
    }
    else
    {
        Debug.Log("Enemy flag was returned!");
    }
}
```
**Defensive Victory**: A flag return means successful defense - the threat has been neutralized.

**Transition Opportunities:**
- **Your flag returned**: Safe to switch from defense to offense
- **Enemy flag returned**: They successfully defended, reassess your attack strategy
- **Reset Timing**: Both teams can now refocus on primary objectives

**Strategic Reset**: Flag returns often provide natural transition points between defensive and offensive phases.

### FlagsSpawned
```csharp
public event Action FlagsSpawned;
```
Raised when flags first spawn into the game.

#### Usage Example
```csharp
protected override void StartAI()
{
    CaptureTheFlag.Instance.FlagsSpawned += OnFlagsSpawned;
}

private void OnFlagsSpawned()
{
    Debug.Log("Flags have spawned into the game!");
    
    // Now you can access flag positions through methods
    Vector3? ownFlag = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    Vector3? enemyFlag = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);

    if (ownFlag.HasValue)
        Debug.Log($"Own flag at: {ownFlag.Value}");
    if (enemyFlag.HasValue)
        Debug.Log($"Enemy flag at: {enemyFlag.Value}");
}
```
**Game Initialization**: This event marks the official start of CTF gameplay when flags become active.

**Initialization Opportunities:**
- **Flag Position Learning**: Discover initial flag spawn locations
- **Strategy Activation**: Begin executing your primary CTF strategy
- **Team Coordination**: Start coordinated movements with allies
- **Baseline Establishment**: Set initial tactical assumptions

**One-Time Event**: This only fires once per match - use it to establish your AI's initial CTF behavior patterns.

# Flag Class

## Enums

### FlagStatus
```csharp
public enum FlagStatus
{
    OnBase,     // Flag is at its home base
    Pickedup,   // Flag is being carried
    Dropped     // Flag is dropped on the ground
}
```
Indicates the current status of a flag.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Since flags are private, check visibility through perception system
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID != MyDetectable.TeamID) // Enemy flag
        {
            switch (flag.CurrentStatus)
            {
                case Flag.FlagStatus.OnBase:
                    Debug.Log("Enemy flag is at their base");
                    break;
                case Flag.FlagStatus.Pickedup:
                    Debug.Log("Enemy flag is being carried");
                    break;
                case Flag.FlagStatus.Dropped:
                    Debug.Log("Enemy flag is dropped");
                    break;
            }
        }
    }
}
```


## Properties

### CurrentStatus
```csharp
public FlagStatus CurrentStatus { get; set; }
```
Current status of the flag.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    // Access flag status through perception system or events
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        Debug.Log($"{flag.TeamID} flag status: {flag.CurrentStatus}");

        if (flag.CurrentStatus == Flag.FlagStatus.Dropped && flag.TeamID == MyDetectable.TeamID)
        {
            Debug.Log("Our flag needs to be returned!");
            MoveTo(flag.transform.position);
        }
    }
}
```

### TeamID
```csharp
public Team TeamID { get; set; }
```
Which team owns this flag.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        Debug.Log($"Flag belongs to team: {flag.TeamID}");

        if (flag.TeamID != MyDetectable.TeamID)
        {
            Debug.Log($"Enemy flag team: {flag.TeamID}");
        }
    }
}
```

### FlagCarrier
```csharp
public FlagCarrier FlagCarrier { get; set; }
```
Reference to who is currently carrying the flag (null if not carried).

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID != MyDetectable.TeamID) // Enemy flag
        {
            if (flag.FlagCarrier != null)
            {
                Debug.Log($"Enemy flag is carried by: {flag.FlagCarrier.name}");
                Debug.Log($"Carrier position: {flag.FlagCarrier.transform.position}");

                float distance = Vector3.Distance(transform.position, flag.FlagCarrier.transform.position);
                Debug.Log($"Distance to carrier: {distance}");
            }
            else
            {
                Debug.Log("Enemy flag is not being carried");
            }
        }
    }
}
```

### PickedUp
```csharp
public bool PickedUp { get; }
```
Whether the flag is currently being carried.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID == MyDetectable.TeamID) // Friendly flag
        {
            if (flag.PickedUp)
            {
                Debug.Log("Our flag is being carried!");
            }
            else
            {
                Debug.Log("Our flag is not being carried");
            }
        }
    }
}
```

### StartPos
```csharp
public Vector3 StartPos { get; }
```
Original spawn position of the flag.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID != MyDetectable.TeamID) // Enemy flag
        {
            Debug.Log($"Enemy flag home position: {flag.StartPos}");

            float distanceToEnemyHome = Vector3.Distance(transform.position, flag.StartPos);
            Debug.Log($"Distance to enemy home: {distanceToEnemyHome}");

            Vector3 currentPos = flag.transform.position;
            float distanceFromHome = Vector3.Distance(currentPos, flag.StartPos);
            Debug.Log($"Enemy flag is {distanceFromHome} units from home");
        }
    }
}
```

### CaptureTime
```csharp
public float CaptureTime { get; }
```
Time in seconds required to capture the flag (default: 5 seconds).

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID != MyDetectable.TeamID) // Enemy flag
        {
            Debug.Log($"Enemy flag capture time: {flag.CaptureTime} seconds");

            float distance = Vector3.Distance(transform.position, flag.transform.position);
            if (distance < 2f)
            {
                Debug.Log($"In capture range! Will take {flag.CaptureTime} seconds to capture");
            }
        }
    }
}
```

### CurrentTeam
```csharp
public Team CurrentTeam { get; }
```
Which team is currently contesting/near the flag.

#### Usage Example
```csharp
protected override void ExecuteAI()
{
    var visibleFlags = GetVisibleFlagsSnapShot();

    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID != MyDetectable.TeamID) // Enemy flag
        {
            Debug.Log($"Enemy flag contested by: {flag.CurrentTeam}");

            if (flag.CurrentTeam == MyDetectable.TeamID)
            {
                Debug.Log("We are contesting the enemy flag!");
            }
            else if (flag.CurrentTeam == Team.Both)
            {
                Debug.Log("Both teams are contesting the enemy flag!");
            }
            else if (flag.CurrentTeam == Team.None)
            {
                Debug.Log("No one is near the enemy flag");
            }
        }
    }
}
```

# Common Usage Patterns

## Getting Flag Positions
```csharp
protected override void ExecuteAI()
{
    // Get enemy flag position (only if discoverable - not at base)
    Vector3? enemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);

    if (enemyFlagPos.HasValue)
    {
        Debug.Log($"Enemy flag at: {enemyFlagPos.Value}");
        MoveTo(enemyFlagPos.Value);
    }
    else
    {
        Debug.Log("Enemy flag is at their base (not discoverable)");
    }

    // Get your own team's flag position
    Vector3? ownFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);

    if (ownFlagPos.HasValue)
    {
        Debug.Log($"Our flag at: {ownFlagPos.Value}");
    }
}
```
**Recommended Approach**: These API methods provide clean, safe access to flag positions without exposing internal implementation.

**Why Use These Methods:**
- **GetDiscoverableEnemyFlagPosition()**: Only reveals enemy flags when they're vulnerable (dropped/carried)
- **GetOwnFlagPosition()**: Always available for flag returns, regardless of flag state
- **Encapsulation**: Protects against changes to internal flag implementation
- **Game Balance**: Prevents exploitation of private flag data

**Performance**: These methods are lightweight and designed for frequent AI queries.

## Getting Zone Information
```csharp
protected override void ExecuteAI()
{
    // Get enemy zones (array of possible locations)
    FlagZone[] enemyZones = (MyDetectable.TeamID == Team.Red)
        ? CaptureTheFlag.Instance.BlueFlagZones
        : CaptureTheFlag.Instance.RedFlagZones;

    // Get friendly zones (array of possible locations)
    FlagZone[] friendlyZones = (MyDetectable.TeamID == Team.Red)
        ? CaptureTheFlag.Instance.RedFlagZones
        : CaptureTheFlag.Instance.BlueFlagZones;

    // Note: The actual flag positions change each round
    // Use GetOwnFlagPosition() and GetDiscoverableEnemyFlagPosition() for current positions
    Vector3? currentOwnFlag = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    Vector3? currentEnemyFlag = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
}
```
**Strategic Intelligence**: Zone arrays provide the foundation for tactical map knowledge in CTF.

**Planning Applications:**
- **Patrol Routes**: Create paths that cover multiple potential flag spawn points
- **Positioning**: Find optimal locations to respond quickly to any flag spawn
- **Team Coordination**: Divide zones among team members for comprehensive coverage
- **Predictive AI**: Pre-calculate routes to all possible flag locations

**Key Distinction**: Zone locations are fixed map features, but flag spawning within zones is randomized each match.

## Subscribing to All CTF Events
```csharp
protected override void StartAI()
{
    var ctf = CaptureTheFlag.Instance;
    
    ctf.FlagsSpawned += OnFlagsSpawned;
    ctf.FlagPickedUp += OnFlagPickedUp;
    ctf.FlagDropped += OnFlagDropped;
    ctf.FlagCaptured += OnFlagCaptured;
    ctf.FlagReturned += OnFlagReturned;
}

private void OnFlagsSpawned()
{
    Debug.Log("Flags spawned!");
}

private void OnFlagPickedUp(Team team)
{
    Debug.Log($"Flag picked up by {team}");
}

private void OnFlagDropped(Team team)
{
    Debug.Log($"Flag dropped by {team}");
}

private void OnFlagCaptured(Team team)
{
    Debug.Log($"Flag captured by {team}");
}

private void OnFlagReturned(Team team)
{
    Debug.Log($"Flag returned by {team}");
}
```
**Complete Event Coverage**: This pattern ensures your AI responds to every flag state change in real-time.

**Event-Driven Advantages:**
- **Immediate Response**: React instantly to flag changes without polling
- **Situational Awareness**: Always know the current flag status across the map
- **Tactical Timing**: Coordinate actions precisely with flag events
- **Efficiency**: No need to constantly check flag states manually

**Implementation Tip**: Use this exact pattern in StartAI() to establish comprehensive flag monitoring from game start.

# Missing Methods

## GetDiscoverableEnemyFlagPosition
```csharp
public Vector3? GetDiscoverableEnemyFlagPosition(BaseAI requestingAgent);
```
Gets the enemy flag position, but only when the flag is "discoverable" - meaning it's not safely at the enemy's base.

**When flags are discoverable:**
- **Dropped**: Flag was dropped on the ground after the carrier died or was eliminated
- **Pickedup**: Flag is currently being carried by an enemy player

**When flags are NOT discoverable:**
- **OnBase**: Flag is at the enemy's home base (returns `null`)

This prevents AIs from knowing the exact enemy base location when the flag is secure, but allows them to pursue dropped or carried flags.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    Vector3? enemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);

    if (enemyFlagPos.HasValue)
    {
        Debug.Log($"Enemy flag discovered at: {enemyFlagPos.Value}");
        MoveTo(enemyFlagPos.Value);
    }
    else
    {
        Debug.Log("Enemy flag is at their base (not discoverable)");
    }
}
```
*This method returns `null` when the enemy flag is secure at their base, but gives you the position when it's dropped or being carried. Perfect for pursuing flag carriers or recovering dropped flags without revealing enemy base locations.*

## GetOwnFlagPosition
```csharp
public Vector3? GetOwnFlagPosition(BaseAI requestingAgent);
```
Gets your own team's flag position for returning captured flags.

### Usage Example
```csharp
protected override void ExecuteAI()
{
    if (MyFlagCarrier.HasFlag)
    {
        Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);

        if (homeBase.HasValue)
        {
            Debug.Log($"Returning flag to: {homeBase.Value}");
            MoveTo(homeBase.Value);
        }
    }
}
```
*Use this to get your team's flag position for returning captured enemy flags. Only move to it when you're actually carrying a flag.*

# AI Strategy Patterns

## Complete CTF AI Example

Here's a comprehensive CTF AI that demonstrates proper usage of all CTF systems:

```csharp
public class CTFStrategicAI : BaseAI
{
    private enum CTFRole { Attacker, Defender, Support, Courier }
    private CTFRole currentRole = CTFRole.Attacker;

    private Vector3? lastKnownEnemyFlagPosition;
    private float lastEnemyFlagSeenTime = 0f;
    private bool enemyHasOurFlag = false;

    protected override void ConfigureStats()
    {
        // Balanced build for CTF
        AllocateStat(StatType.Speed, 8);           // High mobility for flag running
        AllocateStat(StatType.VisionRange, 6);     // Good vision for flag spotting
        AllocateStat(StatType.ProjectileRange, 4); // Decent combat range
        AllocateStat(StatType.ReloadSpeed, 2);     // Some reload speed
    }

    protected override void StartAI()
    {
        // Subscribe to CTF events
        var ctf = CaptureTheFlag.Instance;
        ctf.FlagsSpawned += OnFlagsSpawned;
        ctf.FlagPickedUp += OnFlagPickedUp;
        ctf.FlagDropped += OnFlagDropped;
        ctf.FlagCaptured += OnFlagCaptured;
        ctf.FlagReturned += OnFlagReturned;

        // Subscribe to BaseAI events
        FlagEnter += OnFlagEnterVision;
        EnemyEnterVision += OnEnemySpotted;
        Death += OnDeath;
    }

    protected override void ExecuteAI()
    {
        if (!IsAlive) return;

        // Determine role based on situation
        UpdateRole();

        // Execute role-specific behavior
        switch (currentRole)
        {
            case CTFRole.Attacker:
                AttackBehavior();
                break;
            case CTFRole.Defender:
                DefendBehavior();
                break;
            case CTFRole.Courier:
                CourierBehavior();
                break;
            case CTFRole.Support:
                SupportBehavior();
                break;
        }
    }

    private void UpdateRole()
    {
        // If we have the flag, we're a courier
        if (MyFlagCarrier.HasFlag)
        {
            currentRole = CTFRole.Courier;
            return;
        }

        // If enemy has our flag, become defender/supporter
        if (enemyHasOurFlag)
        {
            var allies = GetVisibleAlliesSnapshot();
            if (allies.Count >= 2) // Enough allies to support
            {
                currentRole = CTFRole.Support;
            }
            else
            {
                currentRole = CTFRole.Defender;
            }
            return;
        }

        // Default to attacker
        currentRole = CTFRole.Attacker;
    }

    private void AttackBehavior()
    {
        // Priority 1: Combat if enemies nearby
        if (HasTarget)
        {
            if (TryGetTarget(out var target))
            {
                EngageTarget(target);
            }
            return;
        }

        // Priority 2: Go for enemy flag
        Vector3? enemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
        if (enemyFlagPos.HasValue)
        {
            MoveTo(enemyFlagPos.Value);
            lastKnownEnemyFlagPosition = enemyFlagPos.Value;
            lastEnemyFlagSeenTime = Time.time;
        }
        else if (lastKnownEnemyFlagPosition.HasValue && Time.time - lastEnemyFlagSeenTime < 10f)
        {
            // Go to last known position if recent
            MoveTo(lastKnownEnemyFlagPosition.Value);
        }
        else
        {
            // Patrol enemy territory
            PatrolEnemyTerritory();
        }
    }

    private void DefendBehavior()
    {
        // Priority 1: Eliminate flag carrier
        var enemies = GetVisibleEnemiesSnapshot();
        foreach (var enemy in enemies)
        {
            // Check if this enemy might have our flag (rough position check)
            Vector3? ownFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
            if (ownFlagPos.HasValue)
            {
                float distanceToOurFlag = Vector3.Distance(enemy.Position, ownFlagPos.Value);
                if (distanceToOurFlag > 20f) // Enemy is far from our base, might have flag
                {
                    SetTarget(enemy);
                    EngageTarget(enemy);
                    return;
                }
            }
        }

        // Priority 2: Return to defend base
        Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
        if (homeBase.HasValue)
        {
            float distanceToBase = Vector3.Distance(transform.position, homeBase.Value);
            if (distanceToBase > 15f)
            {
                MoveTo(homeBase.Value);
            }
            else
            {
                // Patrol around base
                PatrolAroundPoint(homeBase.Value, 15f);
            }
        }
    }

    private void CourierBehavior()
    {
        // Priority 1: Avoid combat while carrying flag
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            // Evasive movement away from enemies
            Vector3 avgEnemyPos = Vector3.zero;
            foreach (var enemy in enemies)
            {
                avgEnemyPos += enemy.Position;
            }
            avgEnemyPos /= enemies.Count;

            Vector3 awayFromEnemies = (transform.position - avgEnemyPos).normalized;

            // Move toward base while avoiding enemies
            Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
            if (homeBase.HasValue)
            {
                Vector3 toBase = (homeBase.Value - transform.position).normalized;
                Vector3 evasiveDirection = (toBase + awayFromEnemies).normalized;
                MoveTo(transform.position + evasiveDirection * 10f);
            }
        }
        else
        {
            // Direct path to base when safe
            Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
            if (homeBase.HasValue)
            {
                MoveTo(homeBase.Value);
            }
        }
    }

    private void SupportBehavior()
    {
        // Find and support allies
        var allies = GetVisibleAlliesSnapshot();
        if (allies.Count > 0)
        {
            // Find ally closest to enemy territory
            PerceivedAgent? bestAlly = null;
            float bestScore = 0f;

            Vector3 enemyBase = GetEnemyBasePosition();
            if (enemyBase == Vector3.zero) return; // No enemy base found

            foreach (var ally in allies)
            {
                float distanceToEnemyBase = Vector3.Distance(ally.Position, enemyBase);
                float score = 100f - distanceToEnemyBase; // Closer to enemy base = higher score

                if (score > bestScore)
                {
                    bestAlly = ally;
                    bestScore = score;
                }
            }

            if (bestAlly.HasValue)
            {
                // Move to support this ally
                Vector3 supportPosition = bestAlly.Value.Position + (transform.position - bestAlly.Value.Position).normalized * 5f;
                MoveTo(supportPosition);
            }
        }
        else
        {
            // No allies visible, switch to attack mode
            currentRole = CTFRole.Attacker;
        }
    }

    private void EngageTarget(PerceivedAgent target)
    {
        float distance = Vector3.Distance(transform.position, target.Position);

        if (distance > ProjectileRange)
        {
            MoveTo(target.Position);
        }
        else if (distance < 3f)
        {
            // Back away while fighting
            Vector3 retreat = (transform.position - target.Position).normalized;
            MoveTo(transform.position + retreat * 5f);
            ThrowBallAt(target);
        }
        else
        {
            StopMoving();
            ThrowBallAt(target);
        }
    }

    private Vector3 GetEnemyBasePosition()
    {
        // Use zones array and pick first zone as representative enemy base
        FlagZone[] enemyZones = (MyDetectable.TeamID == Team.Red)
            ? CaptureTheFlag.Instance.BlueFlagZones
            : CaptureTheFlag.Instance.RedFlagZones;

        if (enemyZones != null && enemyZones.Length > 0)
        {
            return enemyZones[0].transform.position;
        }

        return Vector3.zero;
    }

    private void PatrolEnemyTerritory()
    {
        Vector3 enemyBase = GetEnemyBasePosition();
        PatrolAroundPoint(enemyBase, 20f);
    }

    private void PatrolAroundPoint(Vector3 center, float radius)
    {
        if (!NavMeshAgent.pathPending && NavMeshAgent.remainingDistance < 0.5f)
        {
            Vector3 randomPoint = center + Random.insideUnitSphere * radius;
            randomPoint.y = center.y;
            MoveTo(randomPoint);
        }
    }

    #region Event Handlers

    private void OnFlagsSpawned()
    {
        Debug.Log($"{MyName}: Flags spawned! Beginning CTF operations.");
    }

    private void OnFlagPickedUp(Team team)
    {
        if (team != MyDetectable.TeamID)
        {
            Debug.Log($"{MyName}: Enemy took our flag!");
            enemyHasOurFlag = true;
        }
        else
        {
            Debug.Log($"{MyName}: We took the enemy flag!");
        }
    }

    private void OnFlagDropped(Team team)
    {
        if (team != MyDetectable.TeamID)
        {
            Debug.Log($"{MyName}: Enemy dropped our flag!");
            enemyHasOurFlag = false; // Assume it will be returned soon
        }
    }

    private void OnFlagCaptured(Team team)
    {
        if (team == MyDetectable.TeamID)
        {
            Debug.Log($"{MyName}: We scored!");
        }
        else
        {
            Debug.Log($"{MyName}: Enemy scored!");
        }
        enemyHasOurFlag = false;
    }

    private void OnFlagReturned(Team team)
    {
        if (team == MyDetectable.TeamID)
        {
            Debug.Log($"{MyName}: Our flag was returned!");
            enemyHasOurFlag = false;
        }
    }

    private void OnFlagEnterVision(Team team)
    {
        if (team != MyDetectable.TeamID)
        {
            Debug.Log($"{MyName}: Enemy flag spotted!");
            lastEnemyFlagSeenTime = Time.time;
        }
    }

    private void OnEnemySpotted()
    {
        RefreshOrAcquireTarget();
    }

    private void OnDeath()
    {
        // Reset state on death
        currentRole = CTFRole.Attacker;
        lastKnownEnemyFlagPosition = null;
    }

    #endregion
}
```
**Comprehensive CTF AI**: This is a complete, production-ready CTF AI implementation showcasing advanced patterns.

**Key Features Demonstrated:**
- **Dynamic Role Switching**: AI adapts between Attacker, Defender, Courier, and Support roles
- **Event-Driven Response**: Reacts immediately to all flag events
- **Tactical Decision Making**: Balances multiple objectives and priorities
- **Team Coordination**: Works with allies for maximum effectiveness
- **Adaptive Behavior**: Changes strategy based on game state and team needs

**Learning Value**: Study this example to understand how all CTF systems work together in a sophisticated AI.

## Specialized CTF Strategies

### Flag Runner Build
```csharp
protected override void ConfigureStats()
{
    // Speed-focused build for flag capture
    AllocateStat(StatType.Speed, 10);          // Maximum speed
    AllocateStat(StatType.VisionRange, 6);     // Spot flags and enemies
    AllocateStat(StatType.DodgeCooldown, 4);   // Frequent dodging
    // Total: 20 points - Built for flag running
}

private void FlagRunnerBehavior()
{
    if (MyFlagCarrier.HasFlag)
    {
        // Sprint home, dodge everything
        Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
        if (homeBase.HasValue)
        {
            MoveTo(homeBase.Value);

            // Dodge if enemies are close
            var enemies = GetVisibleEnemiesSnapshot();
            foreach (var enemy in enemies)
            {
                float distance = Vector3.Distance(transform.position, enemy.Position);
                if (distance < 8f && CanDodge())
                {
                    Vector3 dodgeDirection = (transform.position - enemy.Position).normalized;
                    StartDodge(dodgeDirection);
                    break;
                }
            }
        }
    }
    else
    {
        // Speed to enemy flag
        Vector3? enemyFlag = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
        if (enemyFlag.HasValue)
        {
            MoveTo(enemyFlag.Value);
        }
    }
}
```
**Speed-Focused Build**: Optimized for rapid flag capture and evasive flag running.

**Stat Allocation Strategy:**
- **Maximum Speed (10)**: Fastest possible movement for quick flag runs
- **Good Vision (6)**: Spot flags and enemies at medium range
- **High Dodge Cooldown (4)**: Frequent evasive maneuvers under fire
- **Minimal Combat**: Prioritizes escape over fighting

**Tactical Role**: Perfect for hit-and-run flag capture, especially when enemies are distracted or out of position.

### Defender Build
```csharp
protected override void ConfigureStats()
{
    // Combat-focused build for base defense
    AllocateStat(StatType.ProjectileRange, 8);  // Long range attacks
    AllocateStat(StatType.ReloadSpeed, 6);      // Rapid fire
    AllocateStat(StatType.VisionRange, 4);      // Decent vision
    AllocateStat(StatType.Speed, 2);            // Some mobility
    // Total: 20 points - Built for base defense
}

private void DefenderBehavior()
{
    Vector3? homeBase = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    if (!homeBase.HasValue) return;

    float distanceToBase = Vector3.Distance(transform.position, homeBase.Value);

    // Stay near base
    if (distanceToBase > 12f)
    {
        MoveTo(homeBase.Value);
        return;
    }

    // Look for threats
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count > 0)
    {
        // Target closest enemy to base
        PerceivedAgent closestToBase = enemies[0];
        float closestDistance = Vector3.Distance(closestToBase.Position, homeBase.Value);

        foreach (var enemy in enemies)
        {
            float distance = Vector3.Distance(enemy.Position, homeBase.Value);
            if (distance < closestDistance)
            {
                closestToBase = enemy;
                closestDistance = distance;
            }
        }

        SetTarget(closestToBase);
        if (TryGetTarget(out var target))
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
        }
    }
    else
    {
        // Patrol around base
        PatrolAroundBase(homeBase.Value);
    }
}
```
**Combat-Focused Build**: Optimized for eliminating flag carriers and defending territory.

**Stat Allocation Strategy:**
- **Long Range (8)**: Attack flag carriers from safe distances
- **Fast Reload (6)**: Sustained fire to overwhelm enemies
- **Decent Vision (4)**: Detect incoming threats early
- **Limited Mobility**: Trades speed for combat power

**Tactical Role**: Ideal for base defense, chokepoint control, and intercepting enemy flag carriers before they escape.

## Advanced CTF Tactics

### Coordinated Team Attack
```csharp
private void CoordinatedAttack()
{
    var allies = GetVisibleAlliesSnapshot();
    Vector3 enemyBase = GetEnemyBasePosition();

    if (allies.Count >= 2)
    {
        // Calculate team centroid
        Vector3 teamCenter = transform.position;
        foreach (var ally in allies)
        {
            teamCenter += ally.Position;
        }
        teamCenter /= (allies.Count + 1);

        // Move as a group toward enemy base
        Vector3 toEnemyBase = (enemyBase - teamCenter).normalized;
        Vector3 groupPosition = teamCenter + toEnemyBase * 5f;

        MoveTo(groupPosition);
    }
    else
    {
        // Solo attack
        Vector3? enemyFlag = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
        if (enemyFlag.HasValue)
        {
            MoveTo(enemyFlag.Value);
        }
        else
        {
            MoveTo(enemyBase);
        }
    }
}
```
**Team Coordination**: This algorithm creates synchronized group movement for overwhelming enemy defenses.

**Tactical Mechanics:**
- **Centroid Calculation**: Finds the center point of your team formation
- **Group Cohesion**: Maintains team unity while advancing toward objectives
- **Force Multiplication**: Multiple allies attacking together are more effective than solo attempts
- **Synchronized Timing**: Ensures coordinated arrival at the enemy base

**When to Use**: Most effective when 3+ allies are visible and enemy defenses are strong.

### Emergency Flag Defense
```csharp
private void EmergencyFlagDefense()
{
    // Called when our flag is taken
    Vector3? ownFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    if (!ownFlagPos.HasValue) return;

    var enemies = GetVisibleEnemiesSnapshot();

    // Find enemy most likely to have our flag (furthest from their base)
    PerceivedAgent? flagCarrier = null;
    float maxDistanceFromEnemyBase = 0f;
    Vector3 enemyBase = GetEnemyBasePosition();

    foreach (var enemy in enemies)
    {
        float distanceFromEnemyBase = Vector3.Distance(enemy.Position, enemyBase);
        if (distanceFromEnemyBase > maxDistanceFromEnemyBase)
        {
            flagCarrier = enemy;
            maxDistanceFromEnemyBase = distanceFromEnemyBase;
        }
    }

    if (flagCarrier.HasValue)
    {
        Debug.Log($"{MyName}: Pursuing suspected flag carrier!");
        SetTarget(flagCarrier.Value);
        MoveTo(flagCarrier.Value.Position);
    }
    else
    {
        // No enemies visible, return to base area
        MoveTo(ownFlagPos.Value);
    }
}
```
**Emergency Response Protocol**: Systematic approach to neutralizing flag thieves when your flag is stolen.

**Threat Assessment Logic:**
- **Distance Analysis**: Enemies furthest from their base are most likely carrying your flag
- **Behavioral Prediction**: Flag carriers typically move away from enemy territory
- **Priority Targeting**: Focus on the most suspicious enemy first
- **Fallback Strategy**: Return to base area if no clear threats are visible

**Tactical Reasoning**: Flag carriers reveal themselves through movement patterns - use this to identify and eliminate the threat quickly.

### Flag Recovery Patterns
```csharp
private void RecoverDroppedFlag()
{
    Vector3? ownFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    if (!ownFlagPos.HasValue) return;

    Flag ourFlag = (MyDetectable.TeamID == Team.Red)
        ? CaptureTheFlag.Instance.RedFlag
        : CaptureTheFlag.Instance.BlueFlag;

    // Check through visible flags since we can't directly access our flag
    var visibleFlags = GetVisibleFlagsSnapShot();
    foreach (var flag in visibleFlags)
    {
        if (flag.TeamID == MyDetectable.TeamID) // Our flag
        {
            if (flag.CurrentStatus == Flag.FlagStatus.Dropped)
            {
                Debug.Log($"{MyName}: Our flag is dropped, recovering!");

                // Sprint to flag location
                MoveTo(flag.transform.position);

                // Clear any targets to focus on recovery
                RemoveTarget();
                break;
            }
            else if (flag.CurrentStatus == Flag.FlagStatus.OnBase)
            {
                Debug.Log($"{MyName}: Our flag is secure at base");
            }
        }
    }
}
```
**Critical Flag Recovery**: Immediate response pattern for securing dropped friendly flags.

**Recovery Logic:**
- **Status Detection**: Identifies when your flag is in vulnerable "Dropped" state
- **Priority Override**: Flag recovery takes precedence over other objectives
- **Speed Response**: Moves directly to flag location without delay
- **Target Clearing**: Removes other targets to focus entirely on flag security

**Timing Critical**: Dropped flags can be returned by enemies or picked up by your team - every second matters.

## Performance and Best Practices

### Efficient Flag Checking
```csharp
// Good: Use perception system and cached data
private Vector3? lastKnownEnemyFlagPos;
private Vector3? lastKnownOwnFlagPos;

protected override void StartAI()
{
    // Subscribe to flag events for updates
    CaptureTheFlag.Instance.FlagsSpawned += UpdateFlagPositions;
    CaptureTheFlag.Instance.FlagDropped += OnAnyFlagDropped;
    CaptureTheFlag.Instance.FlagReturned += OnAnyFlagReturned;
}

private void UpdateFlagPositions()
{
    lastKnownOwnFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
    lastKnownEnemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
}

// Now use cached data
protected override void ExecuteAI()
{
    Vector3? enemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
    if (enemyFlagPos.HasValue)
    {
        MoveTo(enemyFlagPos.Value);
        lastKnownEnemyFlagPos = enemyFlagPos.Value; // Update cache
    }
    else if (lastKnownEnemyFlagPos.HasValue)
    {
        // Use last known position if current position not discoverable
        MoveTo(lastKnownEnemyFlagPos.Value);
    }
}

// Bad: No caching, repeated API calls
protected override void ExecuteAI()
{
    Vector3? pos1 = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this); // Wasteful repeated computation
    Vector3? pos2 = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this); // Same call again
}
```
**Performance Optimization**: Demonstrates the difference between efficient caching and wasteful repeated API calls.

**Good Pattern Benefits:**
- **Single API Call**: Cache flag positions once per frame instead of multiple calls
- **Consistent Data**: All calculations use the same snapshot, preventing inconsistencies
- **Reduced Overhead**: Minimizes expensive API calls and object lookups
- **Better Performance**: Especially important when processing multiple flags or complex logic

**Bad Pattern Problems**: Multiple calls to the same API create unnecessary overhead and potential race conditions.

### Smart Event Usage
```csharp
// Use events to trigger immediate responses
private void OnFlagDropped(Team team)
{
    if (team != MyDetectable.TeamID) // Enemy dropped our flag
    {
        // Immediately switch to recovery mode
        currentRole = CTFRole.Defender;

        // Cancel current movement and head to flag
        StopMoving();

        // Get our flag position through the API
        Vector3? ourFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);
        if (ourFlagPos.HasValue)
        {
            MoveTo(ourFlagPos.Value);
        }
    }
}
```
**Event-Driven Responsiveness**: Immediate tactical response system that doesn't wait for AI update cycles.

**Advantages of Event-Driven Response:**
- **Zero Latency**: React the instant a flag is dropped, not on next AI cycle
- **Interrupt Current Action**: Can override current movement to respond to critical events
- **State Synchronization**: Immediately updates AI state to match game reality
- **Tactical Advantage**: Faster response often determines flag control success

**Implementation**: Use events for time-critical responses, regular AI cycles for ongoing strategy.

Remember: CTF is about **objectives, not kills**. Always prioritize flag actions over combat unless combat directly supports your flag objectives!