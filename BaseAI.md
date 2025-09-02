# BaseAI – Selected Members (Signatures & Examples)

This page documents the requested **fields, properties, events, and methods** from `BaseAI` with short descriptions and practical examples you can paste into your GitHub Wiki.

---

## Table of Contents
- [Stats](#stats)
- [Fields & Properties](#fields--properties)
- [Events](#events)
- [Methods](#methods)
  - [Vision](#vision)
  - [Targeting](#targeting)
  - [Combat](#combat)
  - [Movement & Dodge](#movement--dodge)
- [Notes](#notes)

---

## Stats

**Stat points & caps**  
`BaseAI` uses a point-allocation model to tune agent capabilities. Points are finite (`maxStatPoints`) and tracked by `allocatedPoints`. You assign stats via `AllocateStat(StatType stat, float value)`.

### Supported Stat Types (from `AllocateStat`)
| StatType         | Effect (from implementation)                                                                 | Notes |
|------------------|-----------------------------------------------------------------------------------------------|-------|
| `Speed`          | Increases `movementSpeed` by `value` (clamped to `maxMovementSpeed`); also applies to `NavMeshAgent.speed`. | Movement cap enforced. |
| `VisionRange`    | `VisionRange += value * 10`.                                                                  | Wider detection radius. |
| `ProjectileRange`| `ProjectileRange += value * 10`.                                                              | Longer throw/attack reach. |
| `ReloadSpeed`    | Adds integer `cost` to `reloadSpeed`; recalculates `reloadTime = max(baseReloadTime - 0.1f * reloadSpeed, minReloadTime)`. | Faster reloading as points increase. |
| `DodgeCooldown`  | Adds integer `cost` to `dodgeCooldownReduction`; sets `dodgeCooldown = max(10 - dodgeCooldownReduction, 5)`. | Lower cooldown with more points (min 5s). |

> **Point cost:** The method computes `cost = CeilToInt(value)`, so even fractional `value` may count as a whole point.

#### Example: Configuring Stats in a subclass
```csharp
protected override void ConfigureStats()
{
    // Spend up to maxStatPoints across stats
    AllocateStat(StatType.Speed, 2f);          // +speed (clamped to maxMovementSpeed)
    AllocateStat(StatType.VisionRange, 1.5f);  // +15 range
    AllocateStat(StatType.ProjectileRange, 1f);// +10 range
    AllocateStat(StatType.ReloadSpeed, 3f);    // -0.3s from base reload time (clamped by minReloadTime)
    AllocateStat(StatType.DodgeCooldown, 2f);  // -2s dodge cooldown (not below 5s)
}
```

---

## Fields & Properties

### Signatures
```csharp
public bool IsDodging { get; private set; }

public PerceivedAgent? CurrentTarget { get; private set; }

public bool HasTarget => CurrentTarget.HasValue;

protected FlagCarrier MyFlagCarrier { get; private set; }
```

### Usage Examples
```csharp
// Check dodge state before issuing actions
if (!IsDodging && CanDodge())
{
    StartDodge((targetPos - transform.position).normalized);
}

// Read current target safely
if (HasTarget && TryGetTarget(out var target))
{
    // Use target.Position, etc.
}

// Access flag carrier (inside derived class)
if (MyFlagCarrier != null && MyFlagCarrier.HasFlag)
{
    // Defensive behavior if carrying flag
}
```

---

## Events

### Signatures (protected; subscribe in derived classes)
```csharp
protected event Action FriendlyEnterVision;
protected event Action FriendlyExitVision;
protected event Action EnemyEnterVision;
protected event Action EnemyExitVision;
protected event Action VisibleFriendlyDeath;
protected event Action<Ball> BallDetected;
protected event Action Respawned;
protected event Action Death;
protected event Action DodgeComplete;
```

> The base class raises these internally via private `On...` methods (e.g., `OnEnemyEnterVision()`), so you just need to **subscribe/unsubscribe** in your subclass.

### Example: subscribe in your AI subclass
```csharp
protected override void StartAI()
{
    // Vision
    FriendlyEnterVision += () => Debug.Log($"{name}: Ally entered vision");
    FriendlyExitVision  += () => Debug.Log($"{name}: Ally exited vision");
    EnemyEnterVision    += () => Debug.Log($"{name}: Enemy entered vision");
    EnemyExitVision     += () => Debug.Log($"{name}: Enemy exited vision");

    // Combat/ball
    BallDetected        += ball => Debug.Log($"{name}: Detected enemy ball {ball.name}");

    // Lifecycle
    Respawned           += () => Debug.Log($"{name}: Respawned");
    Death               += () => Debug.Log($"{name}: Died");

    // Movement/dodge
    DodgeComplete       += () => Debug.Log($"{name}: Dodge complete");
}
```

---

## Methods

### Vision

#### Signature
```csharp
public bool CanSeeTarget(Detectable target);
```
**Summary:** Checks range (`VisionRange`), horizontal FOV (`visionAngle`), vertical FOV (`verticalViewAngle`), and occlusion (raycast ignoring own layer).

**Example**
```csharp
var enemy = FindObjectOfType<Detectable>();
if (enemy && CanSeeTarget(enemy))
{
    Debug.Log("Target in sight!");
}
```

#### Signatures
```csharp
public IReadOnlyList<PerceivedAgent> GetVisibleEnemiesSnapshot();
public IReadOnlyList<PerceivedAgent> GetVisibleAlliesSnapshot();
```
**Summary:** Returns **value-type snapshots** for the **current frame** (no scene refs).

**Example**
```csharp
var enemies = GetVisibleEnemiesSnapshot();
for (int i = 0; i < enemies.Count; i++)
{
    var e = enemies[i];
    // e.Id, e.Position, e.Frame
}
```

---

### Targeting

#### Signatures
```csharp
public bool TryGetTarget(out PerceivedAgent target);
public bool RefreshTarget();
protected void SetTarget(PerceivedAgent? target);
public void RefreshOrAcquireTarget();
public bool TrySetTargetById(int id);
public bool TryGetVisibleEnemyById(int id, out PerceivedAgent pa);
public void RemoveTarget();
```

**Summaries**
- `TryGetTarget` — reads `CurrentTarget` if present.  
- `RefreshTarget` — updates `CurrentTarget` to **this frame’s** snapshot if still visible; otherwise clears it.  
- `SetTarget` — internal/protected setter that assigns or clears the nullable snapshot.  
- `RefreshOrAcquireTarget` — keeps same target if still visible; otherwise picks first visible enemy (or clears if none).  
- `TrySetTargetById` — searches current-frame enemies and sets target on match.  
- `TryGetVisibleEnemyById` — finds a snapshot by ID in the current-frame visible list.  
- `RemoveTarget` — clears current target.  

**Examples**
```csharp
// Safely read and refresh
if (TryGetTarget(out var t))
{
    if (!RefreshTarget())
    {
        // target lost; try to reacquire one
        RefreshOrAcquireTarget();
    }
}

// Set by ID
if (!TrySetTargetById(desiredId))
{
    // Fallback: first visible
    RefreshOrAcquireTarget();
}

// Manual clear
RemoveTarget();
```

---

### Combat

#### Signature
```csharp
public bool ThrowBallAt(PerceivedAgent target);
```
**Summary:** Requires the target to be **same-frame** (`target.Frame == Time.frameCount`) and still visible by ID. Faces target and initiates throw if alive, not dodging, and projectile prefabs exist.

**Example**
```csharp
if (TryGetTarget(out var t))
{
    // Ensure the snapshot is from this frame before throwing
    if (!ThrowBallAt(t))
    {
        // Try refreshing to get a same-frame snapshot
        if (RefreshTarget() && TryGetTarget(out var refreshed))
            ThrowBallAt(refreshed);
    }
}
```

---

### Movement & Dodge

#### Signatures
```csharp
public void MoveTo(Vector3 destination);
public void StrafeTo(Vector3 destination);
public void StopMoving();
public void StartDodge(Vector3 direction);
public bool CanDodge();
```

**Summaries**
- `MoveTo` — pathfind and rotate toward destination (`NavMeshAgent` enabled, not strafing).  
- `StrafeTo` — pathfind **without** rotating (keeps facing, strafing mode).  
- `StopMoving` — clears path, stops agent, cancels strafing.  
- `StartDodge` — initiates a dodge if not dodging and **off cooldown**; disables `NavMeshAgent` during dodge and restores facing afterward.  
- `CanDodge` — true when not dodging and cooldown satisfied.  

**Examples**
```csharp
// Simple nav
MoveTo(safeSpot);

// Strafe right while facing an enemy
Vector3 right = Vector3.Cross(Vector3.up, (enemyPos - transform.position)).normalized;
StrafeTo(transform.position + right * 3f);

// Stop immediately (e.g., to aim)
StopMoving();

// Dodge if possible
if (CanDodge())
{
    Vector3 away = (transform.position - dangerPos).normalized;
    StartDodge(away);
}
```

---

## Notes

- **Frame safety:** Many consumers should refresh targets (`RefreshTarget`) before acting; some actions reject stale snapshots.  
- **Layer masks:** `CanSeeTarget` ignores the agent’s own layer in occlusion checks.  
- **Events:** Subscribe in your subclass; base raises the `On...` methods internally.  
- **Stats:** Use `ConfigureStats()` (abstract) to allocate points up front via `AllocateStat`.

