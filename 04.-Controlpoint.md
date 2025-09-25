# ControlPoint

This page documents the **ControlPoint** system used for control point game modes. The ControlPoint represents a capturable objective that teams compete to control, with various states and mechanics for capturing, contesting, and overtime scenarios.

## Overview

The ControlPoint system implements a singleton pattern where a single control point exists in the scene that teams compete to capture and control. Unlike other game modes, control points have complex state management including capture progress, overtime mechanics, and visual feedback systems.

**Important Note**: Access the control point via `ControlPoint.Instance` - this provides access to the current state, team control information, and capture mechanics.

## Key Properties

### Instance
```csharp
public static ControlPoint Instance { get; }
```
Singleton instance of the ControlPoint in the scene. Use this to access all control point functionality from your AI agents.

### CurrentTeam
```csharp
public Team CurrentTeam { get; }
```
The team currently contesting the control point. Returns:
- `Team.Red` if only red team agents are on the point
- `Team.Blue` if only blue team agents are on the point
- `Team.Both` if both teams have agents contesting
- `Team.None` if no agents are present

### OTActive
```csharp
public bool OTActive { get; }
```
Whether overtime is currently active. Overtime occurs when the game time expires but teams are still contesting the point.

## Control Point States

The control point operates using a state machine with the following states:

### CPState Enumeration
```csharp
public enum CPState
{
    Uncontested,  // No team is currently contesting the point
    Flipping,     // Point is in the process of flipping to another team
    Controlled,   // Point is fully controlled by a team
    Overtime,     // Point is in overtime mode
    GameOver,     // Game has ended
    Deplete,      // Point is losing progress toward capture
    Locked        // Point is locked and cannot be captured
}
```

## Usage Examples

### Basic Control Point Strategy
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;

    if (controlPoint == null) return; // No control point in this game mode

    // Check current contest status
    Team currentContestants = controlPoint.CurrentTeam;

    if (currentContestants == Team.None)
    {
        // Point is uncontested - move to capture it
        Debug.Log("Control point is uncontested, moving to capture");
        MoveTo(controlPoint.transform.position);
    }
    else if (currentContestants == MyDetectable.TeamID)
    {
        // Our team is on the point - support the capture
        Debug.Log("Our team is contesting, providing support");
        MoveTo(controlPoint.transform.position);
    }
    else if (currentContestants != MyDetectable.TeamID && currentContestants != Team.Both)
    {
        // Enemy team controls the point - contest it
        Debug.Log("Enemy team controls point, moving to contest");
        MoveTo(controlPoint.transform.position);
    }
    else if (currentContestants == Team.Both)
    {
        // Both teams contesting - join the fight
        Debug.Log("Point contested by both teams, joining battle");
        MoveTo(controlPoint.transform.position);
    }
}
```
This basic control point strategy demonstrates fundamental point control logic using team identification. The algorithm checks the current contest status via `CurrentTeam` to determine appropriate tactical responses. When the point is uncontested, it immediately moves to begin capture. When friendly forces are present, it provides support to ensure capture success. When enemies control the point, it moves to contest and prevent enemy progress. The `Team.Both` scenario indicates active combat, requiring immediate reinforcement. This straightforward approach ensures agents always pursue the primary objective of controlling the capture point.

### Overtime-Aware Strategy
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    // Check if overtime is active
    if (controlPoint.OTActive)
    {
        // In overtime - point control is critical for victory
        Debug.Log("OVERTIME ACTIVE - All units to control point!");

        // Abandon other objectives during overtime
        ClearTarget();
        StopMoving();
        MoveTo(controlPoint.transform.position);

        // Use aggressive movement if not already at point
        float distanceToPoint = Vector3.Distance(transform.position, controlPoint.transform.position);
        if (distanceToPoint > 3f)
        {
            // Sprint to the point during overtime
            MoveTo(controlPoint.transform.position);
        }
        return; // Skip other logic during overtime
    }

    // Normal game time logic
    Team contestants = controlPoint.CurrentTeam;

    if (contestants == MyDetectable.TeamID)
    {
        // We're controlling - stay to defend
        float distanceToPoint = Vector3.Distance(transform.position, controlPoint.transform.position);
        if (distanceToPoint > 8f)
        {
            Debug.Log("Moving to defend our control point");
            MoveTo(controlPoint.transform.position);
        }
        else
        {
            Debug.Log("Defending control point area");
            // Already in defensive position
        }
    }
    else
    {
        // Enemy controls or point is contested - attack
        Debug.Log("Moving to contest control point");
        MoveTo(controlPoint.transform.position);
    }
}
```
This overtime-aware strategy showcases critical end-game decision making for control point modes. The system prioritizes overtime scenarios (`OTActive`) where point control determines victory, automatically abandoning secondary objectives and directing all resources to the control point. During normal gameplay, it implements a distance-based defensive strategy when friendly forces control the point, maintaining proximity for defense while avoiding overcrowding. The clear separation between overtime and normal logic ensures appropriate urgency levels - overtime triggers immediate, aggressive responses while regular gameplay allows for more measured tactical positioning. This approach maximizes chances of victory in time-critical scenarios.

### Team Coordination Strategy
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    var allies = GetVisibleAlliesSnapshot();
    var enemies = GetVisibleEnemiesSnapshot();

    // Count allies and enemies near the control point
    int alliesOnPoint = 0;
    int enemiesNearPoint = 0;

    Vector3 pointPosition = controlPoint.transform.position;

    foreach (var ally in allies)
    {
        float distanceToPoint = Vector3.Distance(ally.Position, pointPosition);
        if (distanceToPoint < 5f)
        {
            alliesOnPoint++;
        }
    }

    foreach (var enemy in enemies)
    {
        float distanceToPoint = Vector3.Distance(enemy.Position, pointPosition);
        if (distanceToPoint < 10f)
        {
            enemiesNearPoint++;
        }
    }

    // Make strategic decisions based on force distribution
    Team currentContestants = controlPoint.CurrentTeam;

    if (currentContestants == MyDetectable.TeamID && alliesOnPoint >= 2)
    {
        // We control point and have sufficient allies
        if (enemiesNearPoint > 0)
        {
            Debug.Log("Enemies approaching our point - intercepting threats");
            // Find and engage the closest enemy threat
            if (enemies.Count > 0)
            {
                var closestEnemy = enemies[0];
                float closestDistance = Vector3.Distance(transform.position, closestEnemy.Position);

                foreach (var enemy in enemies)
                {
                    float distance = Vector3.Distance(transform.position, enemy.Position);
                    if (distance < closestDistance)
                    {
                        closestEnemy = enemy;
                        closestDistance = distance;
                    }
                }

                SetTarget(closestEnemy);
                MoveTo(closestEnemy.Position);
            }
        }
        else
        {
            Debug.Log("Point secure with allies - patrolling perimeter");
            // Patrol around the control point
            PatrolAroundPoint(pointPosition, 12f);
        }
    }
    else if (currentContestants != MyDetectable.TeamID)
    {
        // Enemy controls point or point is contested
        if (alliesOnPoint < 2 && enemiesNearPoint > alliesOnPoint)
        {
            Debug.Log("Need more allies on point - requesting support");
            MoveTo(pointPosition);
        }
        else
        {
            Debug.Log("Sufficient allies present - engaging enemy support");
            // Focus on eliminating enemy reinforcements
            if (enemies.Count > 0)
            {
                var target = enemies[0];
                SetTarget(target);
                MoveTo(target.Position);
            }
        }
    }
    else
    {
        // Point is uncontested or we need more presence
        Debug.Log("Moving to secure control point");
        MoveTo(pointPosition);
    }
}

void PatrolAroundPoint(Vector3 center, float radius)
{
    // Simple patrol pattern around the control point
    float angle = Time.time * 0.5f; // Slow rotation
    Vector3 patrolPosition = center + new Vector3(
        Mathf.Cos(angle) * radius,
        0,
        Mathf.Sin(angle) * radius
    );
    MoveTo(patrolPosition);
}
```
This team coordination strategy demonstrates sophisticated tactical decision-making using force analysis and distributed roles. The algorithm counts allied and enemy forces within specific ranges of the control point, enabling data-driven tactical choices. When allies sufficiently control the point, it switches to threat interception mode, proactively engaging approaching enemies before they can contest. The patrol behavior during secure periods maintains area control without overcrowding the capture zone. The force ratio analysis (`enemiesNearPoint > alliesOnPoint`) triggers appropriate responses - calling for reinforcements when outnumbered, or engaging enemy support when allied presence is sufficient. This multi-layered approach creates dynamic battlefield roles based on real-time tactical assessments.

### State-Based Response System
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    // Access the current state through the States dictionary
    // Note: This demonstrates understanding of state patterns, but direct state access
    // would require the States property to be public

    Team contestants = controlPoint.CurrentTeam;
    bool isOvertime = controlPoint.OTActive;

    // Respond based on contest status and game phase
    if (isOvertime)
    {
        HandleOvertimeScenario(controlPoint, contestants);
    }
    else
    {
        HandleNormalGameplay(controlPoint, contestants);
    }
}

void HandleOvertimeScenario(ControlPoint point, Team contestants)
{
    Debug.Log("OVERTIME: Critical point control phase");

    // All strategies converge on point control during overtime
    if (contestants == MyDetectable.TeamID)
    {
        Debug.Log("We control point in overtime - maintain at all costs");
        DefendPointAggressively(point.transform.position);
    }
    else if (contestants == Team.Both)
    {
        Debug.Log("Contested in overtime - break enemy control");
        MoveTo(point.transform.position);

        // Try to eliminate enemies on the point
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            var closestEnemy = GetClosestEnemyToPoint(enemies, point.transform.position);
            if (closestEnemy.HasValue)
            {
                SetTarget(closestEnemy.Value);
            }
        }
    }
    else
    {
        Debug.Log("Enemy controls point in overtime - desperate assault needed");
        // Aggressive rush to contest the point
        MoveTo(point.transform.position);
    }
}

void HandleNormalGameplay(ControlPoint point, Team contestants)
{
    if (contestants == Team.None)
    {
        Debug.Log("Point available - moving to capture");
        MoveTo(point.transform.position);
    }
    else if (contestants == MyDetectable.TeamID)
    {
        Debug.Log("Our team controls point - supporting capture");

        // Support capture but maintain tactical spacing
        float distanceToPoint = Vector3.Distance(transform.position, point.transform.position);
        if (distanceToPoint > 6f)
        {
            MoveTo(point.transform.position);
        }
        else
        {
            // Look for threats while maintaining point presence
            var enemies = GetVisibleEnemiesSnapshot();
            if (enemies.Count > 0)
            {
                var threat = enemies[0];
                SetTarget(threat);
                Debug.Log($"Engaging threat while defending point: {threat.Id}");
            }
        }
    }
    else if (contestants == Team.Both)
    {
        Debug.Log("Point contested - joining the fight");
        MoveTo(point.transform.position);

        // Prioritize enemies on the actual point
        var enemies = GetVisibleEnemiesSnapshot();
        var closestToPoint = GetClosestEnemyToPoint(enemies, point.transform.position);
        if (closestToPoint.HasValue)
        {
            SetTarget(closestToPoint.Value);
        }
    }
    else
    {
        Debug.Log("Enemy controls point - moving to contest");
        MoveTo(point.transform.position);
    }
}

PerceivedAgent? GetClosestEnemyToPoint(IReadOnlyList<PerceivedAgent> enemies, Vector3 pointPosition)
{
    if (enemies.Count == 0) return null;

    PerceivedAgent closest = enemies[0];
    float closestDistance = Vector3.Distance(enemies[0].Position, pointPosition);

    foreach (var enemy in enemies)
    {
        float distance = Vector3.Distance(enemy.Position, pointPosition);
        if (distance < closestDistance)
        {
            closest = enemy;
            closestDistance = distance;
        }
    }

    return closest;
}

void DefendPointAggressively(Vector3 pointPosition)
{
    float distanceToPoint = Vector3.Distance(transform.position, pointPosition);

    if (distanceToPoint > 3f)
    {
        // Get closer to the point for better defense
        MoveTo(pointPosition);
    }
    else
    {
        // Already positioned well - focus on threat elimination
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            var priorityTarget = GetClosestEnemyToPoint(enemies, pointPosition);
            if (priorityTarget.HasValue)
            {
                SetTarget(priorityTarget.Value);
                Debug.Log("Defending point by eliminating closest threat");
            }
        }
    }
}
```
This state-based response system demonstrates advanced tactical adaptation using game phase awareness and context-sensitive decision making. The clear separation between overtime and normal gameplay logic ensures appropriate response intensity - overtime scenarios trigger aggressive, desperate tactics while normal gameplay allows for measured strategic positioning. The enemy prioritization system (`GetClosestEnemyToPoint`) focuses combat efforts on the most immediate threats to point control. The defensive positioning logic maintains optimal spacing for point control without overcrowding, while still enabling effective threat response. This layered approach creates sophisticated AI behavior that adapts to both macro-level game states and micro-level tactical situations.

### Multi-Objective Balancing
```csharp
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    // Calculate priority scores for different objectives
    float pointPriority = CalculatePointPriority(controlPoint);
    float combatPriority = CalculateCombatPriority();
    float powerUpPriority = CalculatePowerUpPriority();

    Debug.Log($"Priorities - Point: {pointPriority}, Combat: {combatPriority}, PowerUp: {powerUpPriority}");

    // Make decision based on highest priority
    if (pointPriority >= combatPriority && pointPriority >= powerUpPriority)
    {
        HandlePointObjective(controlPoint);
    }
    else if (combatPriority >= powerUpPriority)
    {
        HandleCombatObjective();
    }
    else
    {
        HandlePowerUpObjective();
    }
}

float CalculatePointPriority(ControlPoint point)
{
    float priority = 50f; // Base priority for control point

    Team contestants = point.CurrentTeam;
    float distanceToPoint = Vector3.Distance(transform.position, point.transform.position);

    // Increase priority based on point status
    if (contestants == Team.None)
    {
        priority += 30f; // High priority for uncontested point
    }
    else if (contestants == MyDetectable.TeamID)
    {
        priority += 15f; // Medium priority to support our capture
    }
    else if (contestants == Team.Both)
    {
        priority += 40f; // Very high priority for contested point
    }
    else
    {
        priority += 35f; // High priority to contest enemy control
    }

    // Overtime makes point control critical
    if (point.OTActive)
    {
        priority += 50f; // Massive priority boost during overtime
    }

    // Proximity bonus - closer points are higher priority
    priority += Mathf.Max(0, 20f - distanceToPoint);

    return priority;
}

float CalculateCombatPriority()
{
    float priority = 10f; // Base combat priority

    if (HasTarget)
    {
        priority += 25f; // Increase if we already have a target

        if (TryGetTarget(out var target))
        {
            float distanceToTarget = Vector3.Distance(transform.position, target.Position);
            priority += Mathf.Max(0, 15f - distanceToTarget); // Closer targets higher priority
        }
    }

    var enemies = GetVisibleEnemiesSnapshot();
    priority += enemies.Count * 5f; // More enemies = higher combat priority

    return priority;
}

float CalculatePowerUpPriority()
{
    float priority = 5f; // Base power-up priority

    // Lower priority if we already have buffs
    if (GetActiveBuffs().Count > 0)
    {
        return priority * 0.3f; // Significantly reduce if already buffed
    }

    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0)
    {
        priority += 15f; // Boost if power-ups are available

        // Find closest power-up for distance bonus
        float closestDistance = float.MaxValue;
        foreach (var powerUp in powerUps)
        {
            float distance = Vector3.Distance(transform.position, powerUp.Position);
            if (distance < closestDistance)
            {
                closestDistance = distance;
            }
        }

        priority += Mathf.Max(0, 10f - closestDistance);
    }

    return priority;
}

void HandlePointObjective(ControlPoint point)
{
    Debug.Log("Point control is top priority");

    Team contestants = point.CurrentTeam;
    Vector3 pointPosition = point.transform.position;

    if (contestants == Team.Both || contestants != MyDetectable.TeamID)
    {
        // Point is contested or enemy controlled - engage enemies on point
        var enemies = GetVisibleEnemiesSnapshot();
        var enemiesOnPoint = new List<PerceivedAgent>();

        foreach (var enemy in enemies)
        {
            if (Vector3.Distance(enemy.Position, pointPosition) < 6f)
            {
                enemiesOnPoint.Add(enemy);
            }
        }

        if (enemiesOnPoint.Count > 0)
        {
            SetTarget(enemiesOnPoint[0]);
            Debug.Log("Engaging enemies on control point");
        }
    }

    MoveTo(pointPosition);
}

void HandleCombatObjective()
{
    Debug.Log("Combat is top priority");

    if (HasTarget && TryGetTarget(out var target))
    {
        MoveTo(target.Position);
        Debug.Log($"Engaging priority target: {target.Id}");
    }
    else
    {
        // Find and engage nearest enemy
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            SetTarget(enemies[0]);
            MoveTo(enemies[0].Position);
        }
    }
}

void HandlePowerUpObjective()
{
    Debug.Log("Power-up collection is top priority");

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

        MoveTo(closest.Position);

        if (closestDistance < 2f)
        {
            TryConsumePowerup(closest.Id);
        }
    }
}
```
This multi-objective balancing system demonstrates sophisticated priority-based decision making for complex battlefield scenarios. The algorithm calculates weighted priority scores for different objectives, incorporating factors like distance, game state, overtime status, and resource availability. The control point priority calculation adapts to contest status - uncontested points, contested battles, and overtime scenarios all receive appropriate priority weighting. The system prevents objective tunnel vision by considering combat threats and power-up opportunities alongside point control. The distance-based priority modifiers ensure agents make geographically sensible decisions, avoiding long travels for low-impact objectives. This comprehensive approach creates intelligent AI behavior that dynamically adapts to changing battlefield conditions while maintaining strategic focus.

## Key Points

- **Singleton Access**: Always use `ControlPoint.Instance` to access the control point
- **State Awareness**: Monitor `CurrentTeam` to understand contest status
- **Overtime Critical**: When `OTActive` is true, point control determines victory
- **Team Coordination**: Consider ally and enemy positions when making tactical decisions
- **Distance Matters**: Proximity to the control point affects capture and defense effectiveness
- **Multi-State Logic**: Different point states require different tactical approaches

## Best Practices

### Efficient Point Monitoring
```csharp
// Good: Cache control point reference and check efficiently
private ControlPoint cachedControlPoint;

protected override void ExecuteAI()
{
    if (cachedControlPoint == null)
        cachedControlPoint = ControlPoint.Instance;

    if (cachedControlPoint == null) return; // No control point in this mode

    // Use cached reference for all operations
    Team contestants = cachedControlPoint.CurrentTeam;
    bool overtime = cachedControlPoint.OTActive;
}

// Bad: Repeated property access
protected override void ExecuteAI()
{
    if (ControlPoint.Instance.CurrentTeam == Team.None) // Multiple property calls
    {
        MoveTo(ControlPoint.Instance.transform.position); // Inefficient repeated access
    }
}
```
**Why This Matters**: Caching the control point reference prevents repeated singleton lookups and property access, improving performance in intensive scenarios. The null check ensures compatibility with different game modes that may not include control points.

### Priority-Based Decision Making
```csharp
// Good: Clear priority hierarchy with overtime handling
protected override void ExecuteAI()
{
    var controlPoint = ControlPoint.Instance;
    if (controlPoint == null) return;

    // Overtime takes absolute priority
    if (controlPoint.OTActive)
    {
        MoveTo(controlPoint.transform.position);
        return;
    }

    // Normal priority: Point control > Combat > Resources
    if (ShouldPrioritizePoint(controlPoint))
    {
        HandlePointControl(controlPoint);
    }
    else if (HasTarget)
    {
        HandleCombat();
    }
    else
    {
        HandleResourceCollection();
    }
}

// Bad: Conflicting priorities without clear hierarchy
protected override void ExecuteAI()
{
    if (GetVisiblePowerUpsSnapshot().Count > 0) // Might ignore critical point control
    {
        // Collect power-ups even during overtime or critical point battles
    }

    if (ControlPoint.Instance.CurrentTeam != MyDetectable.TeamID)
    {
        // Contest point regardless of other factors
    }
}
```
**Why This Matters**: Clear priority hierarchies prevent conflicting behaviors and ensure appropriate responses to critical game states. Overtime scenarios require absolute priority to maximize victory chances, while normal gameplay allows for balanced multi-objective strategies.

Remember: Control points are typically the primary win condition in control point modes. Always prioritize point control during overtime, and balance point objectives with combat effectiveness during normal gameplay!