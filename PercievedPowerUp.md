# PerceivedPowerUp

This page documents the **PerceivedPowerUp** structure used by BaseAI for safe power-up information sharing. This structure contains an immutable snapshot of a power-up that can be safely cached and passed around without direct references to Unity objects.

## Overview

The PerceivedPowerUp structure provides a lightweight, immutable snapshot of power-up entities in the game world. It's designed to solve the same problems as other perceived structures: memory safety, performance, thread safety, temporal consistency, and predictable behavior.

**Important Note**: Use `GetVisiblePowerUpsSnapshot()` from BaseAI to obtain these structures. They contain only the essential information needed for AI decision-making about power-up collection.

## PerceivedPowerUp Structure

Immutable snapshot of a power-up that can be safely cached and passed around.

```csharp
public readonly struct PerceivedPowerUp
{
    public readonly int Id;           // Unique power-up identifier
    public readonly Vector3 Position; // World position when snapshot taken
    public readonly int Frame;        // Unity frame when recorded
}
```

### Key Properties

#### Id
```csharp
public readonly int Id;
```
Unique identifier for the power-up. This ID remains consistent for the power-up's lifetime and is used for consumption via `TryConsumePowerup(int powerUpId)`.

#### Position
```csharp
public readonly Vector3 Position;
```
World-space position of the power-up when the snapshot was created. This is the power-up's actual transform position at capture time.

#### Frame
```csharp
public readonly int Frame;
```
Unity frame number when this snapshot was recorded. Useful for checking data freshness and determining how recent the power-up information is.

## Usage Examples

### Basic Power-Up Collection
```csharp
protected override void ExecuteAI()
{
    var powerUps = GetVisiblePowerUpsSnapshot();

    if (powerUps.Count > 0)
    {
        // Find closest power-up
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

        // Move to the closest power-up
        MoveTo(closest.Position);

        // Try to consume it if we're close enough
        if (closestDistance < 2f)
        {
            if (TryConsumePowerup(closest.Id))
            {
                Debug.Log("Successfully consumed power-up!");
            }
        }
    }
}
```
This basic power-up collection example demonstrates efficient proximity-based resource gathering with safe consumption handling. The algorithm uses a simple linear search to find the closest power-up, prioritizing accessibility over complex strategic considerations. The dual-phase approach separates movement (always pursue closest power-up) from consumption (only attempt when within 2 units), ensuring agents don't waste time with failed consumption attempts from excessive distances. The ID-based consumption using `TryConsumePowerup(closest.Id)` provides race condition protection - if another agent takes the power-up first, the method fails gracefully without errors. This straightforward pattern is ideal for basic resource collection behaviors.

### Smart Power-Up Targeting
```csharp
int targetPowerUpID = -1;

protected override void ExecuteAI()
{
    // If we have a target, check if we can consume it
    if (targetPowerUpID != -1)
    {
        if (TryConsumePowerup(targetPowerUpID))
        {
            Debug.Log("Successfully consumed power-up!");
            targetPowerUpID = -1; // Reset target
        }
        else
        {
            Debug.Log("Could not consume power-up (already taken or not in range)");
            targetPowerUpID = -1; // Reset anyway
        }
    }

    // If no target, look for new power-ups
    if (targetPowerUpID == -1)
    {
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            var closest = powerUps[0];
            targetPowerUpID = closest.Id;
            MoveTo(closest.Position);
        }
    }
}
```
This smart power-up targeting system implements persistent target tracking with robust error handling for competitive resource collection. The algorithm maintains a target ID between frames, enabling continuous pursuit even when power-ups temporarily disappear from vision. The dual-state approach first attempts consumption of existing targets, then searches for new targets only when needed, reducing computational overhead. The error handling gracefully manages race conditions where other agents consume targeted power-ups, immediately resetting to search for alternatives. This persistent targeting approach is particularly effective in multiplayer scenarios where power-up competition is high and agents need to maintain focus on specific objectives.

### Power-Up Priority System
```csharp
protected override void ExecuteAI()
{
    var powerUps = GetVisiblePowerUpsSnapshot();

    if (powerUps.Count == 0) return;

    // Only collect power-ups if we don't already have active buffs
    var activeBuffs = GetActiveBuffs();
    if (activeBuffs.Count > 0)
    {
        Debug.Log("Already have buffs, skipping power-up collection");
        return;
    }

    // Calculate power-up scores based on distance and strategic value
    PerceivedPowerUp? bestPowerUp = null;
    float bestScore = float.MinValue;

    foreach (var powerUp in powerUps)
    {
        float distance = Vector3.Distance(transform.position, powerUp.Position);
        float score = CalculatePowerUpScore(powerUp, distance);

        if (score > bestScore)
        {
            bestScore = score;
            bestPowerUp = powerUp;
        }
    }

    if (bestPowerUp.HasValue)
    {
        MoveTo(bestPowerUp.Value.Position);

        if (Vector3.Distance(transform.position, bestPowerUp.Value.Position) < 2f)
        {
            TryConsumePowerup(bestPowerUp.Value.Id);
        }
    }
}

float CalculatePowerUpScore(PerceivedPowerUp powerUp, float distance)
{
    // Higher score for closer power-ups
    float distanceScore = Mathf.Max(0, 50f - distance);

    // Bonus if we're in combat and need the advantage
    float combatBonus = HasTarget ? 20f : 0f;

    // Penalty if we're carrying a flag (should prioritize flag objectives)
    float flagPenalty = MyFlagCarrier.HasFlag ? -30f : 0f;

    return distanceScore + combatBonus + flagPenalty;
}
```
This power-up priority system demonstrates intelligent resource management with context-aware decision making. The system first checks for existing buffs to prevent waste (avoiding redundant power-up collection when already enhanced). The scoring algorithm combines multiple strategic factors: distance efficiency (closer power-ups score higher), combat readiness (bonus when engaged with enemies), and objective prioritization (penalty when carrying flags). The weighted scoring system ensures agents make contextually appropriate decisions - for example, avoiding power-up detours when carrying enemy flags to base. This multi-factor approach creates more strategic AI behavior that adapts to changing game situations.

### Data Freshness Checking
```csharp
Dictionary<int, PerceivedPowerUp> cachedPowerUps = new Dictionary<int, PerceivedPowerUp>();

protected override void ExecuteAI()
{
    var currentPowerUps = GetVisiblePowerUpsSnapshot();

    // Update cache with fresh data
    foreach (var powerUp in currentPowerUps)
    {
        cachedPowerUps[powerUp.Id] = powerUp;
    }

    // Remove stale entries (older than 5 seconds)
    var staleIds = new List<int>();
    int currentFrame = Time.frameCount;

    foreach (var kvp in cachedPowerUps)
    {
        int frameAge = currentFrame - kvp.Value.Frame;
        float timeAge = frameAge / 60f; // Assuming 60 FPS

        if (timeAge > 5f)
        {
            staleIds.Add(kvp.Key);
        }
    }

    foreach (var id in staleIds)
    {
        cachedPowerUps.Remove(id);
        Debug.Log($"Removed stale power-up data for ID: {id}");
    }

    // Use cached data for decision making
    if (cachedPowerUps.Count > 0)
    {
        var freshestPowerUp = cachedPowerUps.Values
            .OrderByDescending(p => p.Frame)
            .First();

        MoveTo(freshestPowerUp.Position);
    }
}
```
This data freshness checking system implements sophisticated cache management for power-up persistence beyond immediate vision range. The dual-phase approach updates the cache with current visible power-ups while simultaneously purging stale entries older than 5 seconds. The ID-based caching prevents duplicate entries while maintaining the most recent position data for each power-up. The age calculation converts frame-based timestamps to real-world time, making staleness thresholds intuitive to configure. When making decisions, the system prioritizes the freshest cached power-up using LINQ ordering, ensuring agents pursue the most recently observed targets. This approach maintains power-up awareness even during temporary vision occlusions while preventing pursuit of long-disappeared resources.

### Event-Driven Power-Up Collection
```csharp
int targetPowerUpId = -1;
bool seekingPowerUp = false;

protected override void StartAI()
{
    PowerUpEnterVision += OnPowerUpSpotted;
    PowerUpExitVision += OnPowerUpLost;
}

void OnPowerUpSpotted()
{
    if (seekingPowerUp) return; // Already have a target

    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0)
    {
        // Target the first visible power-up
        var powerUp = powerUps[0];
        targetPowerUpId = powerUp.Id;
        seekingPowerUp = true;

        Debug.Log($"Spotted power-up {powerUp.Id} at {powerUp.Position}");
        MoveTo(powerUp.Position);
    }
}

void OnPowerUpLost()
{
    if (seekingPowerUp)
    {
        Debug.Log("Lost sight of power-up, searching for alternatives");

        // Look for other visible power-ups
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            var newTarget = powerUps[0];
            targetPowerUpId = newTarget.Id;
            MoveTo(newTarget.Position);
        }
        else
        {
            // No alternatives, stop seeking
            seekingPowerUp = false;
            targetPowerUpId = -1;
        }
    }
}

protected override void ExecuteAI()
{
    if (seekingPowerUp && targetPowerUpId != -1)
    {
        // Try to consume when close enough
        if (TryConsumePowerup(targetPowerUpId))
        {
            Debug.Log("Successfully consumed power-up!");
            seekingPowerUp = false;
            targetPowerUpId = -1;
        }
    }
}
```
This event-driven power-up collection system leverages BaseAI's vision events for reactive resource gathering instead of constant polling. By subscribing to `PowerUpEnterVision` and `PowerUpExitVision` events, the AI responds immediately to power-up visibility changes, improving reaction times and reducing computational overhead. The state management using `seekingPowerUp` prevents target switching while pursuing specific power-ups, ensuring focused behavior. When power-ups disappear from vision, the system intelligently searches for alternatives before abandoning collection efforts. The minimal `ExecuteAI()` method only handles consumption attempts, demonstrating how event-driven approaches can simplify main AI loops while maintaining responsiveness to environmental changes.

## Best Practices

### Efficient Power-Up Management
```csharp
// Good: Cache power-up snapshots and reuse them
List<PerceivedPowerUp> cachedPowerUps = new List<PerceivedPowerUp>();

void UpdatePowerUpCache()
{
    cachedPowerUps.Clear();
    cachedPowerUps.AddRange(GetVisiblePowerUpsSnapshot());
}

protected override void ExecuteAI()
{
    UpdatePowerUpCache(); // Update once per frame

    foreach (var powerUp in cachedPowerUps)
    {
        // Use cached data for multiple calculations
        ProcessPowerUp(powerUp);
    }
}

// Bad: Multiple calls to GetVisiblePowerUpsSnapshot() per frame
protected override void ExecuteAI()
{
    var powerUps1 = GetVisiblePowerUpsSnapshot(); // Wasteful
    var powerUps2 = GetVisiblePowerUpsSnapshot(); // Same data, different call
}
```
**Why This Matters**: Snapshot methods involve memory allocation and data copying operations. Multiple calls per frame waste CPU cycles and can cause performance issues in complex scenarios. Caching snapshots once per frame and reusing the cached data for multiple calculations provides significant performance benefits while maintaining data consistency within the frame.

### Combining with Combat Logic
```csharp
protected override void ExecuteAI()
{
    // Priority 1: Combat if enemies are present
    if (HasTarget)
    {
        if (TryGetTarget(out var target))
        {
            EngageCombat(target);
            return;
        }
    }

    // Priority 2: Collect power-ups for combat advantage
    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0 && GetActiveBuffs().Count == 0)
    {
        var closest = GetClosestPowerUp(powerUps);
        MoveTo(closest.Position);

        if (Vector3.Distance(transform.position, closest.Position) < 2f)
        {
            TryConsumePowerup(closest.Id);
        }
        return;
    }

    // Priority 3: Other objectives (flags, patrol, etc.)
    HandleOtherObjectives();
}

PerceivedPowerUp GetClosestPowerUp(IReadOnlyList<PerceivedPowerUp> powerUps)
{
    PerceivedPowerUp closest = powerUps[0];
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

    return closest;
}
```
This combat-integrated power-up system demonstrates proper priority hierarchy in competitive gameplay scenarios. The three-tier priority structure ensures combat takes precedence over resource collection, preventing agents from abandoning fights to collect power-ups. Power-up collection is positioned as a mid-priority activity, only pursued when not actively engaged and when buffs are needed (checked via `GetActiveBuffs().Count == 0`). The system uses efficient proximity-based selection to minimize travel time when collecting power-ups. The early returns prevent priority conflicts and ensure clean decision-making flow. This approach balances immediate tactical needs with strategic resource management, creating more effective combat-ready AI agents.

## Key Points

- **Immutable Data**: PerceivedPowerUp snapshots cannot be modified after creation
- **Frame Stamping**: Use the `Frame` property to check data age and relevance
- **ID Consistency**: The `Id` remains constant for each power-up's lifetime
- **Safe Caching**: These structures can be safely stored and used across frames
- **No Unity References**: Contains only value types, no risk of null references
- **Performance Friendly**: Lightweight struct designed for frequent use

Remember: Power-up collection should be balanced with other objectives. Don't abandon combat or flag objectives just to collect power-ups unless they provide a clear strategic advantage!