# PerceivedFlag

This page documents the **PerceivedFlag** structure used by BaseAI for safe flag information sharing. This structure contains an immutable snapshot of a flag that can be safely cached and passed around without direct references to Unity objects.

## Overview

The PerceivedFlag structure provides a lightweight, immutable snapshot of flag entities in the game world, specifically designed for Capture The Flag game modes. It's designed to solve the same problems as other perceived structures: memory safety, performance, thread safety, temporal consistency, and predictable behavior.

**Important Note**: Use `GetVisibleFlagsSnapShot()` from BaseAI to obtain these structures. They contain only the essential information needed for AI decision-making about flag capture and protection objectives.

## PerceivedFlag Structure

Immutable snapshot of a flag that can be safely cached and passed around.

```csharp
public readonly struct PerceivedFlag
{
    public readonly Vector3 Position; // World position when snapshot taken
    public readonly Team Team;        // Which team the flag belongs to
    public readonly int Frame;        // Unity frame when recorded
}
```

### Key Properties

#### Position
```csharp
public readonly Vector3 Position;
```
World-space position of the flag when the snapshot was created. This is the flag's actual transform position at capture time.

#### Team
```csharp
public readonly Team Team;
```
Which team the flag belongs to. Use this to determine if it's your team's flag (defend/return) or the enemy's flag (capture).

#### Frame
```csharp
public readonly int Frame;
```
Unity frame number when this snapshot was recorded. Useful for checking data freshness and determining how recent the flag information is.

## Usage Examples

### Basic Flag Handling
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team != MyDetectable.TeamID)
        {
            // This is an enemy flag - capture it
            Debug.Log($"Enemy flag spotted at {flag.Position}");
            MoveTo(flag.Position);
        }
        else
        {
            // This is our team's flag
            if (MyFlagCarrier.HasFlag)
            {
                // We're carrying enemy flag, return to our base
                Debug.Log($"Returning flag to base at {flag.Position}");
                MoveTo(flag.Position);
            }
            else
            {
                // Our flag might need protection
                Debug.Log($"Our flag at {flag.Position}");
            }
        }
    }
}
```
This basic flag handling example demonstrates the core CTF decision-making logic using team identification. The algorithm uses `flag.Team != MyDetectable.TeamID` to distinguish between friendly and enemy flags, enabling appropriate tactical responses. For enemy flags, it immediately moves to capture them. For friendly flags, it implements state-aware behavior: when carrying an enemy flag (`MyFlagCarrier.HasFlag`), it prioritizes returning to base for scoring; otherwise, it recognizes the need for flag protection. This dual-mode operation ensures agents always pursue the correct CTF objectives based on their current carrying status and the flags they can perceive.

### CTF Role-Based Flag Strategy
```csharp
enum CTFRole { Attacker, Defender, Courier, Support }
CTFRole currentRole = CTFRole.Attacker;

protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    if (MyFlagCarrier.HasFlag)
    {
        currentRole = CTFRole.Courier;
    }

    switch (currentRole)
    {
        case CTFRole.Attacker:
            AttackEnemyFlag(flags);
            break;
        case CTFRole.Defender:
            DefendOurFlag(flags);
            break;
        case CTFRole.Courier:
            ReturnFlag(flags);
            break;
    }
}

void AttackEnemyFlag(IReadOnlyList<PerceivedFlag> flags)
{
    foreach (var flag in flags)
    {
        if (flag.Team != MyDetectable.TeamID)
        {
            Debug.Log($"Attacking enemy flag at {flag.Position}");
            MoveTo(flag.Position);
            return;
        }
    }
}

void DefendOurFlag(IReadOnlyList<PerceivedFlag> flags)
{
    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
        {
            float distanceToFlag = Vector3.Distance(transform.position, flag.Position);

            if (distanceToFlag > 15f)
            {
                Debug.Log($"Moving to defend our flag at {flag.Position}");
                MoveTo(flag.Position);
            }
            else
            {
                // Patrol around flag
                PatrolAroundFlag(flag.Position);
            }
            return;
        }
    }
}

void ReturnFlag(IReadOnlyList<PerceivedFlag> flags)
{
    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
        {
            Debug.Log($"Returning enemy flag to base at {flag.Position}");
            MoveTo(flag.Position);
            return;
        }
    }
}
```
This role-based CTF strategy implements dynamic role assignment and specialized behavior patterns for different game situations. The system automatically switches to Courier mode when carrying a flag, ensuring proper priority handling. Each role has distinct objectives: Attackers focus on enemy flag capture, Defenders maintain proximity-based protection (moving closer if beyond 15 units, patrolling when nearby), and Couriers prioritize flag return to base. This specialization prevents conflicting behaviors and ensures optimal team coordination. The modular design with separate methods for each role makes the code maintainable and allows for easy strategy refinement per role type.

### Smart Flag Positioning
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();
    var enemies = GetVisibleEnemiesSnapshot();

    PerceivedFlag? ourFlag = null;
    PerceivedFlag? enemyFlag = null;

    // Categorize flags
    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
            ourFlag = flag;
        else
            enemyFlag = flag;
    }

    if (MyFlagCarrier.HasFlag)
    {
        // We have enemy flag, need to return to our base
        if (ourFlag.HasValue)
        {
            // Avoid enemies while returning
            Vector3 returnPath = CalculateSafeReturnPath(ourFlag.Value.Position, enemies);
            MoveTo(returnPath);
        }
    }
    else if (enemyFlag.HasValue)
    {
        // Go for enemy flag
        Vector3 approachPath = CalculateApproachPath(enemyFlag.Value.Position, enemies);
        MoveTo(approachPath);
    }
    else if (ourFlag.HasValue)
    {
        // Defend our flag
        DefendFlag(ourFlag.Value, enemies);
    }
}

Vector3 CalculateSafeReturnPath(Vector3 basePosition, IReadOnlyList<PerceivedAgent> enemies)
{
    Vector3 directPath = basePosition;

    // Check if enemies are blocking direct path
    foreach (var enemy in enemies)
    {
        float distanceToPath = Vector3.Distance(enemy.Position,
            Vector3.Lerp(transform.position, basePosition, 0.5f));

        if (distanceToPath < 10f)
        {
            // Enemy blocking path, take evasive route
            Vector3 evasion = (transform.position - enemy.Position).normalized * 15f;
            return transform.position + evasion;
        }
    }

    return directPath;
}

void DefendFlag(PerceivedFlag flag, IReadOnlyList<PerceivedAgent> enemies)
{
    float distanceToFlag = Vector3.Distance(transform.position, flag.Position);

    // Find closest enemy to flag
    PerceivedAgent? closestThreat = null;
    float closestThreatDistance = float.MaxValue;

    foreach (var enemy in enemies)
    {
        float enemyDistanceToFlag = Vector3.Distance(enemy.Position, flag.Position);
        if (enemyDistanceToFlag < closestThreatDistance)
        {
            closestThreat = enemy;
            closestThreatDistance = enemyDistanceToFlag;
        }
    }

    if (closestThreat.HasValue && closestThreatDistance < 20f)
    {
        // Intercept threat
        SetTarget(closestThreat.Value);
        MoveTo(closestThreat.Value.Position);
    }
    else if (distanceToFlag > 10f)
    {
        // Return to flag area
        MoveTo(flag.Position);
    }
    else
    {
        // Patrol around flag
        PatrolAroundFlag(flag.Position);
    }
}
```
This smart flag positioning system demonstrates advanced tactical AI that combines flag perception with enemy awareness for strategic movement decisions. The algorithm efficiently categorizes visible flags using nullable types, enabling clean state management for different flag scenarios. When carrying an enemy flag, it calculates safe return paths by detecting enemy interception attempts along the direct route (using midpoint distance calculations) and generating evasive maneuvers when threats are detected. The defensive behavior prioritizes active threat interception over passive flag guarding, automatically targeting the closest enemy within 20 units of the flag. This layered approach ensures dynamic response to changing battlefield conditions while maintaining clear objective priorities based on flag carrier status.

### Flag State Tracking
```csharp
Dictionary<Team, Vector3> lastKnownFlagPositions = new Dictionary<Team, Vector3>();
Dictionary<Team, int> flagLastSeenFrame = new Dictionary<Team, int>();

protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();
    int currentFrame = Time.frameCount;

    // Update known flag positions
    foreach (var flag in flags)
    {
        lastKnownFlagPositions[flag.Team] = flag.Position;
        flagLastSeenFrame[flag.Team] = flag.Frame;
    }

    // Check if we need to investigate stale flag information
    foreach (var kvp in flagLastSeenFrame)
    {
        Team team = kvp.Key;
        int lastFrame = kvp.Value;
        int frameAge = currentFrame - lastFrame;
        float timeAge = frameAge / 60f; // Assuming 60 FPS

        if (timeAge > 3f && lastKnownFlagPositions.ContainsKey(team))
        {
            Debug.Log($"Haven't seen {team} flag for {timeAge} seconds, investigating last position");
            MoveTo(lastKnownFlagPositions[team]);
        }
    }

    // Normal flag logic
    HandleVisibleFlags(flags);
}

void HandleVisibleFlags(IReadOnlyList<PerceivedFlag> flags)
{
    bool hasOurFlag = false;
    bool hasEnemyFlag = false;

    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
        {
            hasOurFlag = true;
            if (MyFlagCarrier.HasFlag)
            {
                // Return enemy flag to our base
                MoveTo(flag.Position);
                return;
            }
        }
        else
        {
            hasEnemyFlag = true;
            if (!MyFlagCarrier.HasFlag)
            {
                // Capture enemy flag
                MoveTo(flag.Position);
                return;
            }
        }
    }

    // Use cached positions if flags not currently visible
    if (!hasOurFlag && lastKnownFlagPositions.ContainsKey(MyDetectable.TeamID))
    {
        Debug.Log("Our flag not visible, checking last known position");
        MoveTo(lastKnownFlagPositions[MyDetectable.TeamID]);
    }
}
```
This flag state tracking system implements persistent memory for flag awareness beyond immediate vision range. The dual-dictionary approach stores both position and temporal data, enabling sophisticated age-based decision making. The system converts frame-based timestamps to real-world time (assuming 60 FPS) for intuitive staleness thresholds. When flag information becomes stale (older than 3 seconds), it automatically initiates investigation missions to last known positions, preventing agents from becoming idle when flags are temporarily out of sight. The fallback logic using cached positions ensures continuous objective pursuit even when direct perception fails, making the AI more robust and persistent in achieving CTF goals.

### Event-Driven Flag Awareness
```csharp
Vector3? lastEnemyFlagPosition = null;
Vector3? lastOurFlagPosition = null;

protected override void StartAI()
{
    FlagEnter += OnFlagSpotted;
    FlagExit += OnFlagLost;
}

void OnFlagSpotted(Team flagTeam)
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team == flagTeam)
        {
            if (flagTeam != MyDetectable.TeamID)
            {
                Debug.Log($"Enemy flag spotted at {flag.Position}!");
                lastEnemyFlagPosition = flag.Position;

                if (!MyFlagCarrier.HasFlag)
                {
                    MoveTo(flag.Position);
                }
            }
            else
            {
                Debug.Log($"Our flag spotted at {flag.Position}");
                lastOurFlagPosition = flag.Position;

                if (MyFlagCarrier.HasFlag)
                {
                    MoveTo(flag.Position);
                }
            }
            break;
        }
    }
}

void OnFlagLost(Team flagTeam)
{
    if (flagTeam != MyDetectable.TeamID)
    {
        Debug.Log("Lost sight of enemy flag");

        // Use last known position to continue pursuit
        if (lastEnemyFlagPosition.HasValue && !MyFlagCarrier.HasFlag)
        {
            Debug.Log("Investigating last known enemy flag position");
            MoveTo(lastEnemyFlagPosition.Value);
        }
    }
    else
    {
        Debug.Log("Lost sight of our flag - might have been taken!");

        // Start searching for enemies carrying our flag
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            // Target closest enemy who might have our flag
            SetTarget(enemies[0]);
        }
    }
}
```
This event-driven flag awareness system leverages BaseAI's vision events for reactive flag behavior rather than constant polling. By subscribing to `FlagEnter` and `FlagExit` events, the AI responds immediately to flag visibility changes, improving reaction times and reducing computational overhead. The system caches last known positions for both enemy and friendly flags, enabling persistent pursuit even after flags leave vision range. When friendly flags disappear, it intelligently infers potential flag theft and immediately switches to enemy pursuit mode, targeting the closest visible enemy. This proactive approach to flag loss detection enables rapid response to flag captures, making the AI more effective at both flag recovery and theft prevention.

### Multi-Flag Scenarios
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    if (flags.Count == 0)
    {
        // No flags visible, patrol or use other strategies
        Patrol();
        return;
    }

    // Separate our flags from enemy flags
    List<PerceivedFlag> ourFlags = new List<PerceivedFlag>();
    List<PerceivedFlag> enemyFlags = new List<PerceivedFlag>();

    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
            ourFlags.Add(flag);
        else
            enemyFlags.Add(flag);
    }

    // Priority logic
    if (MyFlagCarrier.HasFlag)
    {
        // Return to any of our flags (bases)
        if (ourFlags.Count > 0)
        {
            PerceivedFlag closestBase = GetClosestFlag(ourFlags);
            MoveTo(closestBase.Position);
        }
    }
    else
    {
        // Go for enemy flags
        if (enemyFlags.Count > 0)
        {
            PerceivedFlag targetFlag = SelectBestEnemyFlag(enemyFlags);
            MoveTo(targetFlag.Position);
        }
        // Defend our flags if no enemy flags to capture
        else if (ourFlags.Count > 0)
        {
            PerceivedFlag flagToDefend = SelectFlagToDefend(ourFlags);
            DefendSpecificFlag(flagToDefend);
        }
    }
}

PerceivedFlag GetClosestFlag(List<PerceivedFlag> flags)
{
    PerceivedFlag closest = flags[0];
    float closestDistance = Vector3.Distance(transform.position, closest.Position);

    for (int i = 1; i < flags.Count; i++)
    {
        float distance = Vector3.Distance(transform.position, flags[i].Position);
        if (distance < closestDistance)
        {
            closest = flags[i];
            closestDistance = distance;
        }
    }

    return closest;
}

PerceivedFlag SelectBestEnemyFlag(List<PerceivedFlag> enemyFlags)
{
    // Consider distance, enemy presence, and strategic value
    PerceivedFlag bestFlag = enemyFlags[0];
    float bestScore = float.MinValue;

    var enemies = GetVisibleEnemiesSnapshot();

    foreach (var flag in enemyFlags)
    {
        float distance = Vector3.Distance(transform.position, flag.Position);
        float distanceScore = Mathf.Max(0, 100f - distance);

        // Penalty for enemy defenders near flag
        float defenderPenalty = 0f;
        foreach (var enemy in enemies)
        {
            float enemyDistanceToFlag = Vector3.Distance(enemy.Position, flag.Position);
            if (enemyDistanceToFlag < 15f)
            {
                defenderPenalty += 20f;
            }
        }

        float totalScore = distanceScore - defenderPenalty;

        if (totalScore > bestScore)
        {
            bestScore = totalScore;
            bestFlag = flag;
        }
    }

    return bestFlag;
}
```
This multi-flag scenario handler demonstrates scalable CTF logic that adapts to complex game modes with multiple flags per team. The system uses efficient list separation to categorize flags by team affiliation, enabling targeted decision making for different objectives. The flag selection algorithms prioritize proximity for flag returns (minimizing travel time when carrying enemy flags) while implementing sophisticated threat assessment for enemy flag captures. The scoring system in `SelectBestEnemyFlag` combines distance optimization with defensive strength evaluation, penalizing flags that are heavily defended. This multi-factor approach ensures agents pursue the most strategic objectives rather than simply the closest targets, leading to more intelligent gameplay in complex multi-flag environments.

## Integration with CaptureTheFlag System

The PerceivedFlag works in conjunction with the CaptureTheFlag singleton system:

```csharp
protected override void ExecuteAI()
{
    // Use perception system for visible flags
    var visibleFlags = GetVisibleFlagsSnapShot();

    // Use CTF system for position queries
    Vector3? enemyFlagPos = CaptureTheFlag.Instance.GetDiscoverableEnemyFlagPosition(this);
    Vector3? ownFlagPos = CaptureTheFlag.Instance.GetOwnFlagPosition(this);

    // Combine both systems for comprehensive flag awareness
    if (visibleFlags.Count > 0)
    {
        // Use detailed perception data when flags are visible
        HandleVisibleFlags(visibleFlags);
    }
    else if (enemyFlagPos.HasValue)
    {
        // Use CTF system when flags aren't directly visible
        Debug.Log("Enemy flag not visible, using CTF position data");
        MoveTo(enemyFlagPos.Value);
    }
    else if (ownFlagPos.HasValue && MyFlagCarrier.HasFlag)
    {
        // Return flag using CTF system
        Debug.Log("Returning flag using CTF position data");
        MoveTo(ownFlagPos.Value);
    }
}
```
This integration example demonstrates how PerceivedFlag works alongside the CaptureTheFlag singleton system for comprehensive flag awareness. The layered approach prioritizes detailed perception data when flags are directly visible, falling back to the CTF system's broader knowledge when perception fails. The CTF system provides discoverable flag positions that follow game rules (flags are only discoverable when dropped or picked up, not when secure at base), while PerceivedFlag provides rich contextual data including team ownership and frame timestamps. This dual-system approach ensures AI agents have both immediate tactical awareness and strategic game-state knowledge, creating more robust and informed flag-based decision making.

## Best Practices

### Efficient Flag Processing
```csharp
// Good: Process flags efficiently in a single loop
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    PerceivedFlag? ourFlag = null;
    PerceivedFlag? enemyFlag = null;

    // Single loop to categorize flags
    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
            ourFlag = flag;
        else
            enemyFlag = flag;
    }

    // Make decisions based on categorized flags
    if (MyFlagCarrier.HasFlag && ourFlag.HasValue)
    {
        MoveTo(ourFlag.Value.Position);
    }
    else if (enemyFlag.HasValue)
    {
        MoveTo(enemyFlag.Value.Position);
    }
}

// Bad: Multiple loops through the same data
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    // First loop - wasteful
    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID) { /* ... */ }
    }

    // Second loop - wasteful
    foreach (var flag in flags)
    {
        if (flag.Team != MyDetectable.TeamID) { /* ... */ }
    }
}
```
**Why This Matters**: Efficient flag processing minimizes computational overhead while maintaining clean, readable code. The single-loop approach with nullable flag variables scales well to complex scenarios and reduces the risk of processing stale data. Multiple loops through the same flag collection waste CPU cycles and can lead to inconsistent behavior if flag data changes between iterations.

### Data Freshness Management
```csharp
// Check data age before making critical decisions
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();
    int currentFrame = Time.frameCount;

    foreach (var flag in flags)
    {
        int frameAge = currentFrame - flag.Frame;
        float timeAge = frameAge / 60f; // Assuming 60 FPS

        if (timeAge < 1f) // Only trust recent data
        {
            ProcessFlag(flag);
        }
        else
        {
            Debug.Log($"Flag data is {timeAge} seconds old, may be stale");
        }
    }
}
```
**Why This Matters**: Flag positions can become stale in fast-paced gameplay, leading to agents moving to outdated locations. The 1-second freshness threshold ensures decisions are based on recent, reliable data while being lenient enough to avoid constant data rejection. This validation is especially critical for flag capture scenarios where precision timing matters.

## Key Points

- **Team Identification**: Always check `flag.Team` against `MyDetectable.TeamID` to determine friend vs enemy flags
- **Immutable Data**: PerceivedFlag snapshots cannot be modified after creation
- **Frame Stamping**: Use the `Frame` property to check data age and relevance
- **Safe Caching**: These structures can be safely stored and used across frames
- **No Unity References**: Contains only value types, no risk of null references
- **CTF Integration**: Works alongside CaptureTheFlag singleton methods for comprehensive flag awareness

Remember: Flag objectives are typically the highest priority in CTF modes. Balance flag capture/defense with combat and power-up collection based on your team's strategy!