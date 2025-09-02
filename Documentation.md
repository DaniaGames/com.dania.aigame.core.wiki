# PerceivedAgent

*Namespace:* `AIGame.Core`  
*Defined in:* `Core/Characters/BaseAI.cs`

**Immutable snapshot of an agent that can be safely cached and passed around.**  
Contains only value types (no references to scene objects), making it cheap to copy and safe across systems and frames.

---

## Table of Contents
- [Declaration](#declaration)
- [Purpose & Design](#purpose--design)
- [How It’s Used in This Project](#how-its-used-in-this-project)
- [API](#api)
  - [Fields](#fields)
  - [Construction](#construction)
- [Usage Examples](#usage-examples)
  - [Enumerate visible enemies/allies](#enumerate-visible-enemiesallies)
  - [Work with the current target](#work-with-the-current-target)
  - [Act on a same-frame snapshot](#act-on-a-same-frame-snapshot)
- [Behavior & Semantics](#behavior--semantics)
- [Best Practices](#best-practices)
- [Common Pitfalls](#common-pitfalls)
- [See Also](#see-also)
- [Changelog](#changelog)

---

## Declaration

```csharp
namespace AIGame.Core
{
        /// <summary>
    /// Immutable snapshot of an agent that can be safely cached and passed around.
    /// Contains only value types (no references to scene objects).
    /// </summary>
    public readonly struct PerceivedAgent
    {
        /// <summary>
        /// Unique agent identifier.
        /// </summary>
        public readonly int Id;

        /// <summary>
        /// World position of the agent when the snapshot was taken.
        /// </summary>
        public readonly Vector3 Position;

        /// <summary>
        /// Unity frame index in which this snapshot was recorded.
        /// </summary>
        public readonly int Frame;

        /// <summary>
        /// Internal constructor for value snapshots.
        /// </summary>
        /// <param name="id">Unique ID of the perceived agent.</param>
        /// <param name="pos">World-space position of the agent.</param>
        /// <param name="frame">Unity frame number when the snapshot was taken.</param>
        internal PerceivedAgent(int id, Vector3 pos, int frame)
        {
            Id = id; Position = pos; Frame = frame;
        }
    }
}
```

---

## Purpose & Design

- **Snapshot, not a live view.** Values represent the agent at a specific frame, not a reference to a runtime scene object.
- **Value-type only.** All fields are value types (`int`, `Vector3`, `int`), so instances are small and easily copied.
- **Immutability.** Marked `readonly struct` with `readonly` fields—cannot be modified after construction.
- **Controlled construction.** `internal` constructor ensures snapshots are created by your perception/producer code, keeping data consistent.

---

## How It’s Used in This Project

- `BaseAI.GetVisibleEnemiesSnapshot()` returns an array of `PerceivedAgent` for the current frame, built from `visibleEnemies` with `AgentID`, `transform.position`, and `Time.frameCount`.
- `BaseAI.GetVisibleAlliesSnapshot()` does the same for allies.
- `BaseAI.CurrentTarget` stores the **nullable** current target snapshot (`PerceivedAgent?`).
- Target helpers: `TryGetTarget`, `RefreshTarget`, `RefreshOrAcquireTarget`, `RemoveTarget`, and `TryGetVisibleEnemyById` operate on the **current-frame** snapshots (they match IDs against freshly built lists).
- Actions like `ThrowBallAt(PerceivedAgent target)` explicitly require `target.Frame == Time.frameCount` and re-validate visibility by ID before acting.

---

## API

### Fields

| Field      | Type      | Description                                                      |
|-----------:|-----------|------------------------------------------------------------------|
| `Id`       | `int`     | Unique agent identifier at runtime. Use as a stable lookup key. |
| `Position` | `Vector3` | Agent’s world-space position when the snapshot was taken.       |
| `Frame`    | `int`     | `Time.frameCount` at the moment of capture.                     |

> **Size note:** Approx. 20 bytes (`int` 4 + `Vector3` 12 + `int` 4). Copying is inexpensive (padding may apply).

### Construction

- **Inside the producing assembly** (e.g., perception within `BaseAI`):  
  ```csharp
  var snap = new AIGame.Core.PerceivedAgent(id, transform.position, Time.frameCount);
  ```
- **Outside the assembly:** the constructor is `internal`. Obtain snapshots via the API that produces them (e.g., `GetVisibleEnemiesSnapshot`).

---

## Usage Examples

### Enumerate visible enemies/allies

```csharp
// Read-only iteration over current-frame enemy snapshots
var enemies = ai.GetVisibleEnemiesSnapshot();
for (int i = 0; i < enemies.Count; i++)
{
    var e = enemies[i];
    // e.Id, e.Position, e.Frame
}

// Similarly for allies:
var allies = ai.GetVisibleAlliesSnapshot();
```

### Work with the current target

```csharp
// TryGetTarget exposes the nullable CurrentTarget as a value
if (ai.TryGetTarget(out var target))
{
    // Optionally refresh to ensure same-frame data:
    ai.RefreshTarget(); // or ai.RefreshOrAcquireTarget();
}

// Acquire by ID from current visible set
if (ai.TryGetVisibleEnemyById(someId, out var snapshot))
{
    // ... use snapshot
}
```

### Act on a same-frame snapshot

```csharp
// Example: BaseAI.ThrowBallAt requires a same-frame snapshot
if (ai.TryGetTarget(out var target))
{
    // Will return false if target.Frame != Time.frameCount
    if (!ai.ThrowBallAt(target))
    {
        ai.RefreshTarget();
        if (ai.TryGetTarget(out var refreshed))
            ai.ThrowBallAt(refreshed);
    }
}
```

---

## Behavior & Semantics

- **Equality & hashing:** Default struct equality is field-by-field; for identity, prefer indexing by `Id`.
- **Thread-friendliness:** Immutable, value-only data is safe to pass between systems/threads (avoid attaching scene refs elsewhere).
- **Staleness:** `Frame` indicates capture time. Consumers should define validity windows (e.g., “same frame only” for actions).
- **Coordinate space:** `Position` is **world-space**; convert if you work in local/grid spaces.

---

## Best Practices

- Use `Id` as the stable key in maps and histories.
- Treat snapshots as **read-only facts** about a specific frame; never expect them to update.
- Validate freshness via `Frame` before critical decisions (e.g., attacks, movement).
- Prefer batching (`List<PerceivedAgent>`, arrays, spans) when moving many snapshots between systems.

---

## Common Pitfalls

- **Assuming liveness:** Snapshots won’t reflect later movement—request/refresh for the current frame.
- **Bypassing the API:** The `internal` ctor is intentionally hidden; create snapshots only in the producer.
- **Frame mismatch:** Methods like `ThrowBallAt` will refuse stale snapshots; always refresh before acting.
- **Mixing spaces:** Don’t confuse world-space `Position` with local coordinates.

---

## See Also

- `AIGame.Core.BaseAI` – builds and consumes `PerceivedAgent` snapshots (`GetVisibleEnemiesSnapshot`, `GetVisibleAlliesSnapshot`, targeting helpers`).

---

## Changelog

- **v1.0** – Initial definition with `Id`, `Position`, `Frame` and `internal` constructor.
