# GameManager Class Documentation

## Overview
The `GameManager` is the central coordinator for match flow in the AI Game. It provides access to match events that AI agents can use to adapt their behavior.

---

## Properties

### Singleton Access
```csharp
public static GameManager Instance { get; }
```
**Description**: Singleton accessor to get the GameManager instance.

**Usage Example**:
```csharp
protected override void ExecuteAI()
{
    // Access GameManager from anywhere
    GameManager gameManager = GameManager.Instance;
    Debug.Log("GameManager accessed successfully");
}
```

### Objective
```csharp
public GameObject Objective { get; internal set; }
```
**Description**: Optional gameplay objective object referenced by systems and UI. Read-only from AI perspective.

**Usage Example**:
```csharp
protected override void ExecuteAI()
{
    GameObject objective = GameManager.Instance.Objective;

    if (objective != null)
    {
        Debug.Log($"Objective found: {objective.name}");

        // Move toward the objective if no other priorities
        if (!HasTarget)
        {
            MoveTo(objective.transform.position);
        }
    }
    else
    {
        Debug.Log("No objective set");
    }
}
```

---

## Events

### SuddenDeathActivated
```csharp
public event System.Action SuddenDeathActivated;
```
**Description**: Event fired when sudden death mode is activated during a match.

**Usage Example**:
```csharp
protected override void StartAI()
{
    // Subscribe to sudden death event
    GameManager.Instance.SuddenDeathActivated += OnSuddenDeathActivated;
}

private void OnSuddenDeathActivated()
{
    Debug.Log("SUDDEN DEATH MODE ACTIVATED!");

    // Change strategy to be more aggressive
    // Next knockout wins the match
}
```

---

## Usage Patterns

### Basic GameManager Access
```csharp
protected override void ExecuteAI()
{
    // Always access GameManager through Instance
    GameManager gm = GameManager.Instance;

    // Check if there's an objective to pursue
    if (gm.Objective != null && !HasTarget)
    {
        Debug.Log("Moving toward game objective");
        MoveTo(gm.Objective.transform.position);
    }
}
```

### Sudden Death Strategy Change
```csharp
private bool inSuddenDeath = false;

protected override void StartAI()
{
    // Subscribe to sudden death event
    GameManager.Instance.SuddenDeathActivated += () => {
        inSuddenDeath = true;
        Debug.Log("Sudden death - switching to combat focus!");
    };
}

protected override void ExecuteAI()
{
    if (inSuddenDeath)
    {
        // In sudden death, next knockout wins
        // Focus entirely on combat
        RefreshOrAcquireTarget();

        if (HasTarget && TryGetTarget(out var target))
        {
            ThrowBallAt(target);
        }
    }
    else
    {
        // Normal game logic - balance objectives and combat
        if (GameManager.Instance.Objective != null && !HasTarget)
        {
            MoveTo(GameManager.Instance.Objective.transform.position);
        }
        else
        {
            RefreshOrAcquireTarget();
        }
    }
}
```

### Objective-Based Positioning
```csharp
protected override void ExecuteAI()
{
    GameObject objective = GameManager.Instance.Objective;

    if (objective != null)
    {
        float distanceToObjective = Vector3.Distance(transform.position, objective.transform.position);

        // Stay near objective for defensive strategy
        if (distanceToObjective > 15f)
        {
            Debug.Log("Too far from objective, moving closer");
            MoveTo(objective.transform.position);
        }
        else if (distanceToObjective < 5f)
        {
            Debug.Log("Close to objective, looking for enemies");
            RefreshOrAcquireTarget();
        }
        else
        {
            Debug.Log("Good distance from objective, patrolling");
            // Good position - patrol around objective
        }
    }
    else
    {
        // No objective set, use normal AI behavior
        RefreshOrAcquireTarget();
    }
}
```

### Event-Driven Behavior Change
```csharp
private bool suddenDeathMode = false;
private Vector3 lastKnownObjectivePosition;

protected override void StartAI()
{
    // Store initial objective position if it exists
    if (GameManager.Instance.Objective != null)
    {
        lastKnownObjectivePosition = GameManager.Instance.Objective.transform.position;
    }

    // Subscribe to match events
    GameManager.Instance.SuddenDeathActivated += OnSuddenDeathStarted;
}

private void OnSuddenDeathStarted()
{
    suddenDeathMode = true;
    Debug.Log($"Agent {MyName} switching to sudden death mode!");

    // Clear current target to re-evaluate priorities
    RemoveTarget();
}

protected override void ExecuteAI()
{
    if (suddenDeathMode)
    {
        // Sudden death: prioritize combat over everything
        RefreshOrAcquireTarget();

        if (HasTarget && TryGetTarget(out var target))
        {
            // Aggressive combat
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
    }
    else
    {
        // Normal mode: balance objectives and combat
        GameObject objective = GameManager.Instance.Objective;

        if (objective != null)
        {
            lastKnownObjectivePosition = objective.transform.position;
        }

        // Normal AI logic here...
        if (!HasTarget && objective != null)
        {
            MoveTo(objective.transform.position);
        }
        else
        {
            RefreshOrAcquireTarget();
        }
    }
}
```

---

## Key Points

- **GameManager.Instance** provides global access to the game manager
- **Objective** can be used for strategic positioning and goal-oriented behavior
- **SuddenDeathActivated event** allows AI to change strategy when the match becomes critical
- **Subscribe to events in StartAI()** to receive match state notifications
- **Always check for null** when accessing the Objective property
- **Use events for reactive behavior** rather than constantly polling game state
- **Singleton pattern** ensures consistent access from anywhere in your AI code

The GameManager provides essential match information and events that smart AI agents can use to adapt their behavior and strategy!