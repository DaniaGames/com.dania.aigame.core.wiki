# Perceived Data Structures

This page documents the **Perceived Data Structures** used by BaseAI for safe information sharing. These structures contain immutable snapshots of game entities that can be safely cached and passed around without direct references to Unity objects.

## Why Perceived Structures?

The perceived data structures solve several important problems:

1. **Memory Safety**: No direct references to Unity objects that might be destroyed
2. **Performance**: Lightweight value types that can be cached
3. **Thread Safety**: Immutable data can be safely shared
4. **Temporal Consistency**: Frame-stamped data ensures you know when information was captured
5. **Predictable Behavior**: No risk of objects changing state while you're using them

## PerceivedAgent

Immutable snapshot of an agent (enemy or ally) that can be safely cached and passed around.

```csharp
public readonly struct PerceivedAgent
{
    public readonly int Id;           // Unique agent identifier
    public readonly Vector3 Position; // World position when snapshot taken
    public readonly int Frame;        // Unity frame when recorded
}
```

### Key Properties

#### Id
```csharp
public readonly int Id;
```
Unique identifier for the agent. This ID remains consistent even if the agent dies and respawns.

#### Position
```csharp
public readonly Vector3 Position;
```
World-space position of the agent when the snapshot was created. This is the agent's actual transform position at capture time.

#### Frame
```csharp
public readonly int Frame;
```
Unity frame number when this snapshot was recorded. Useful for checking data freshness and temporal consistency.

### Usage Examples

#### Basic Enemy Tracking
```csharp
protected override void ExecuteAI()
{
    var enemies = GetVisibleEnemiesSnapshot();

    foreach (var enemy in enemies)
    {
        Debug.Log($"Enemy {enemy.Id} at position {enemy.Position} (Frame: {enemy.Frame})");

        float distance = Vector3.Distance(transform.position, enemy.Position);
        if (distance <= ProjectileRange)
        {
            // Attack this enemy
            FaceTarget(enemy.Position);
            ThrowBallAt(enemy);
            break;
        }
    }
}
```
**Fundamental Perception Pattern**: This demonstrates the core loop for processing perceived enemy data in AI decision-making.

**Key Mechanics:**
- **Snapshot Acquisition**: `GetVisibleEnemiesSnapshot()` provides immutable data for current frame
- **Safe Iteration**: Process all visible enemies without risk of data corruption
- **Data Inspection**: Access ID, Position, and Frame for each enemy safely
- **Tactical Decision**: Use distance calculation to determine engagement priority
- **Action Integration**: Combine perception with movement and combat actions

**Performance Note**: The snapshot approach prevents issues with enemies moving or being destroyed during processing.

#### Target Selection and Prioritization
```csharp
private PerceivedAgent? SelectBestTarget(IReadOnlyList<PerceivedAgent> enemies)
{
    if (enemies.Count == 0) return null;

    PerceivedAgent bestTarget = enemies[0];
    float bestScore = CalculateTargetValue(bestTarget);

    foreach (var enemy in enemies)
    {
        float score = CalculateTargetValue(enemy);
        if (score > bestScore)
        {
            bestTarget = enemy;
            bestScore = score;
        }
    }

    return bestTarget;
}

private float CalculateTargetValue(PerceivedAgent enemy)
{
    float distance = Vector3.Distance(transform.position, enemy.Position);

    // Prefer closer enemies
    float distanceScore = 1f - (distance / VisionRange);

    // Prefer fresher data
    float freshnessScore = 1f - (Time.frameCount - enemy.Frame) / 30f;
    freshnessScore = Mathf.Max(0f, freshnessScore);

    return distanceScore * 0.7f + freshnessScore * 0.3f;
}
```
**Advanced Target Selection**: This pattern implements intelligent target prioritization using multiple criteria and scoring algorithms.

**Scoring System:**
- **Distance Priority**: Closer enemies score higher (1.0 at agent position, 0.0 at vision edge)
- **Data Freshness**: Recent data scores higher, with 30-frame (0.5s) decay threshold
- **Weighted Combination**: 70% distance importance, 30% freshness importance
- **Comparative Analysis**: Evaluates all enemies to find optimal target

**Strategic Value**: Prevents target thrashing and ensures consistent engagement with most valuable threats.

**Customization**: Adjust weights (0.7f/0.3f) and freshness threshold (30 frames) based on game pace and tactical needs.

#### Persistent Target Tracking
```csharp
private PerceivedAgent? persistentTarget = null;
private int targetLostFrames = 0;

protected override void ExecuteAI()
{
    var currentEnemies = GetVisibleEnemiesSnapshot();

    // Try to find our persistent target in current view
    if (persistentTarget.HasValue)
    {
        bool targetStillVisible = false;
        foreach (var enemy in currentEnemies)
        {
            if (enemy.Id == persistentTarget.Value.Id)
            {
                // Update our persistent target with fresh data
                persistentTarget = enemy;
                targetLostFrames = 0;
                targetStillVisible = true;
                break;
            }
        }

        if (!targetStillVisible)
        {
            targetLostFrames++;
            // Give up on target after 60 frames (about 1 second at 60fps)
            if (targetLostFrames > 60)
            {
                persistentTarget = null;
                Debug.Log("Lost track of target, acquiring new one");
            }
        }
    }

    // If no persistent target, acquire new one
    if (!persistentTarget.HasValue && currentEnemies.Count > 0)
    {
        persistentTarget = SelectBestTarget(currentEnemies);
        Debug.Log($"Acquired new target: {persistentTarget.Value.Id}");
    }

    // Act on persistent target
    if (persistentTarget.HasValue)
    {
        var target = persistentTarget.Value;

        // Check data freshness
        int frameAge = Time.frameCount - target.Frame;
        if (frameAge < 30) // Data less than 0.5 seconds old
        {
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
            Debug.Log("Target data too old, moving to last known position");
            MoveTo(target.Position);
        }
    }
}
```
**Target Persistence System**: Advanced pattern that maintains target continuity across frames despite visibility interruptions.

**Key Mechanisms:**
- **Target Continuity**: Uses ID matching to maintain same target across multiple frames
- **Visibility Tracking**: Monitors when targets become temporarily invisible
- **Grace Period**: Allows 60-frame window (1 second) for target to reappear
- **Data Refresh**: Updates target with fresh position data when reacquired
- **Fallback Strategy**: Moves to last known position when data becomes stale (>0.5s)

**Benefits**: Prevents target switching caused by brief visibility loss (obstacles, movement, etc.).

**Tuning Parameters**: Adjust grace period (60 frames) and staleness threshold (30 frames) for different game paces.

#### Team Coordination with PerceivedAgent
```csharp
private void CoordinateWithAllies()
{
    var allies = GetVisibleAlliesSnapshot();
    var enemies = GetVisibleEnemiesSnapshot();

    if (allies.Count == 0 || enemies.Count == 0) return;

    // Find enemies that allies can also see
    foreach (var enemy in enemies)
    {
        int alliesWhoCanSeeThisEnemy = 0;
        float averageDistanceToEnemy = 0f;

        foreach (var ally in allies)
        {
            float allyDistanceToEnemy = Vector3.Distance(ally.Position, enemy.Position);
            if (allyDistanceToEnemy <= 50f) // Assume 50m vision range
            {
                alliesWhoCanSeeThisEnemy++;
                averageDistanceToEnemy += allyDistanceToEnemy;
            }
        }

        if (alliesWhoCanSeeThisEnemy > 0)
        {
            averageDistanceToEnemy /= alliesWhoCanSeeThisEnemy;

            // Coordinate focus fire on enemies multiple allies can see
            if (alliesWhoCanSeeThisEnemy >= 2)
            {
                SetTarget(enemy);
                Debug.Log($"Coordinating attack on enemy {enemy.Id} with {alliesWhoCanSeeThisEnemy} allies");
                return;
            }
        }
    }
}
```
This team coordination example demonstrates how to leverage shared enemy visibility for tactical advantage. The algorithm first captures snapshots of both allies and enemies using the perception system. It then implements a sophisticated target selection process that prioritizes enemies multiple team members can engage simultaneously. The nested loops calculate how many allies have vision on each enemy (using a 50-meter vision assumption), enabling focus-fire coordination. This approach maximizes tactical effectiveness by ensuring concentrated firepower on high-value targets while avoiding the inefficiency of scattered individual engagements. The system automatically triggers coordinated attacks when at least two allies can engage the same target, making it ideal for team-based game modes.

## Advanced Patterns

### Data Freshness Validation
```csharp
private bool IsDataFresh(int frameStamp, float maxAgeSeconds = 1f)
{
    int frameAge = Time.frameCount - frameStamp;
    float timeAge = frameAge / 60f; // Assuming 60 FPS
    return timeAge <= maxAgeSeconds;
}

private void ValidateTargetData(PerceivedAgent target)
{
    if (!IsDataFresh(target.Frame, 0.5f))
    {
        Debug.LogWarning($"Target data is {Time.frameCount - target.Frame} frames old!");
        // Consider refreshing target or using prediction
    }
}
```
This data freshness validation system ensures reliable decision-making by preventing the use of outdated information. The `IsDataFresh` method converts frame age to real-world time (assuming 60 FPS), making age thresholds intuitive to configure. The 0.5-second threshold in target validation is aggressive enough to maintain accuracy in fast-paced combat while being lenient enough to avoid constant data rejection. This pattern is essential for maintaining tactical effectiveness, as acting on stale enemy positions can result in missed shots, poor positioning, and wasted resources. The warning system helps developers identify performance issues where perception data isn't being updated frequently enough.

### Prediction Based on Perceived Data
```csharp
private Vector3 PredictEnemyPosition(PerceivedAgent enemy, float predictionTime)
{
    // This would require tracking enemy movement over multiple frames
    // For now, return current position
    return enemy.Position;

    // In a more advanced implementation:
    // - Store previous positions
    // - Calculate velocity
    // - Predict future position based on movement pattern
}
```
This position prediction framework demonstrates the foundation for advanced AI targeting systems. While the current implementation returns the static position, the commented implementation outline shows how to build velocity-based prediction for moving targets. This pattern is crucial for projectile-based combat where targets may move significantly during projectile flight time. Advanced implementations would track enemy positions across multiple frames, calculate instantaneous velocity vectors, and project future positions based on movement patterns. This predictive capability dramatically improves accuracy against moving targets and enables sophisticated tactical behaviors like leading targets and anticipating enemy movements.

### Combining Multiple Perceived Types
```csharp
private void MakeInformedDecision()
{
    var enemies = GetVisibleEnemiesSnapshot();
    var powerUps = GetVisiblePowerUpsSnapshot();
    var flags = GetVisibleFlagsSnapShot();

    // Create a comprehensive situational assessment
    float combatThreat = CalculateCombatThreat(enemies);
    float powerUpOpportunity = CalculatePowerUpValue(powerUps, enemies);
    float flagPriority = CalculateFlagPriority(flags, enemies);

    // Make decision based on weighted priorities
    if (combatThreat > 0.8f)
    {
        // High threat, focus on combat
        RefreshOrAcquireTarget();
    }
    else if (flagPriority > 0.7f)
    {
        // Flag is high priority and relatively safe
        CaptureEnemyFlag(flags);
    }
    else if (powerUpOpportunity > 0.6f)
    {
        // Power-up collection is worthwhile
        CollectBestPowerUp(powerUps);
    }
    else
    {
        // Default patrol behavior
        Patrol();
    }
}

private float CalculateCombatThreat(IReadOnlyList<PerceivedAgent> enemies)
{
    float threat = 0f;
    foreach (var enemy in enemies)
    {
        float distance = Vector3.Distance(transform.position, enemy.Position);
        threat += Mathf.Max(0f, 1f - distance / VisionRange);
    }
    return Mathf.Min(threat, 1f);
}
```
This comprehensive decision-making system demonstrates how to integrate multiple perception types for intelligent priority management. The algorithm calculates normalized threat/opportunity scores (0.0-1.0) for different objective types, enabling direct comparison and rational decision-making. The hierarchical priority structure (combat > flags > power-ups > patrol) reflects typical game strategy where immediate threats take precedence over long-term objectives. The threat calculation uses distance-based proximity weighting, ensuring closer enemies contribute more to the overall threat assessment. This pattern scales well to complex scenarios with multiple objectives and enables sophisticated AI behavior that adapts to changing battlefield conditions while maintaining strategic coherence.

## Best Practices

### 1. Always Check Data Freshness
```csharp
// Good: Check frame age before using data
if (Time.frameCount - target.Frame < 30) // Less than 0.5 seconds old
{
    ThrowBallAt(target);
}

// Bad: Using potentially stale data
ThrowBallAt(target); // Could be very old information
```
**Why This Matters**: Stale perception data can lead to missed shots, poor positioning decisions, and wasted actions. The 30-frame threshold (0.5 seconds at 60 FPS) ensures actions are based on recent, reliable information while being lenient enough for normal gameplay fluctuations.

### 2. Cache Snapshots for Performance
```csharp
// Good: Cache expensive snapshot operations
private IReadOnlyList<PerceivedAgent> cachedEnemies;
private int lastEnemyUpdateFrame = -1;

private IReadOnlyList<PerceivedAgent> GetCachedEnemies()
{
    if (Time.frameCount != lastEnemyUpdateFrame)
    {
        cachedEnemies = GetVisibleEnemiesSnapshot();
        lastEnemyUpdateFrame = Time.frameCount;
    }
    return cachedEnemies;
}

// Bad: Calling snapshot methods repeatedly
for (int i = 0; i < 10; i++)
{
    var enemies = GetVisibleEnemiesSnapshot(); // Expensive repeated calls
}
```
**Why This Matters**: Snapshot methods involve memory allocation and data copying. Caching prevents unnecessary performance overhead when accessing the same data multiple times per frame. This pattern is especially important in complex AI behaviors that reference enemy positions repeatedly.

### 3. Use Null-Safe Patterns
```csharp
// Good: Safe null checking with nullable types
private PerceivedAgent? FindTargetById(int id)
{
    var enemies = GetVisibleEnemiesSnapshot();
    foreach (var enemy in enemies)
    {
        if (enemy.Id == id) return enemy;
    }
    return null; // Explicit null return
}

// Usage:
var target = FindTargetById(targetId);
if (target.HasValue)
{
    MoveTo(target.Value.Position);
}
```
**Why This Matters**: Nullable patterns prevent null reference exceptions and make code intentions explicit. When searching for specific agents by ID, they might not be visible or may have left the scene. Proper null handling ensures robust AI behavior that gracefully handles missing targets.

### 4. Combine Perceived Data Intelligently
```csharp
// Good: Use all available information for decisions
private bool ShouldEngageEnemy(PerceivedAgent enemy)
{
    var powerUps = GetVisiblePowerUpsSnapshot();
    var flags = GetVisibleFlagsSnapShot();

    // Don't engage if we're carrying the flag and close to base
    if (MyFlagCarrier.HasFlag)
    {
        foreach (var flag in flags)
        {
            if (flag.Team == MyDetectable.TeamID)
            {
                float distanceToBase = Vector3.Distance(transform.position, flag.Position);
                if (distanceToBase < 10f) return false; // Almost home, don't fight
            }
        }
    }

    // Don't engage if there's a valuable power-up very close
    foreach (var powerUp in powerUps)
    {
        float distanceToPowerUp = Vector3.Distance(transform.position, powerUp.Position);
        if (distanceToPowerUp < 3f && GetActiveBuffs().Count == 0)
            return false; // Grab power-up first
    }

    return true; // Safe to engage
}
```
**Why This Matters**: Intelligent AI considers the full context before making decisions. This example shows how to weigh competing objectives: flag delivery takes priority when near the goal, and power-up collection is favored when buffs aren't active and power-ups are very close. This multi-factor decision making creates more strategic and believable AI behavior.

## Key Points

- **PerceivedAgent is immutable** - it represents a moment in time snapshot
- **Always validate data freshness** for time-critical combat decisions
- **Cache snapshots** when using them multiple times in one frame for performance
- **Use the unique ID** to track specific enemies over time and maintain target persistence
- **Combine with other perceived types** for intelligent decision making (flags, power-ups)
- **Value type struct** - copying is cheap and safe, no memory allocation concerns
- **Thread-safe** - immutable data can be safely shared across systems
- **No Unity object references** - prevents null reference exceptions from destroyed objects

The PerceivedAgent structure is your primary tool for enemy and ally awareness. Use it to create intelligent, responsive AI behaviors that can track, target, and coordinate with other agents effectively!