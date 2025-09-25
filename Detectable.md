# Detectable

This page documents the **Detectable** component and related enums that form the foundation of the AI detection and identification system. Every game object that can be perceived by AI agents (including your AI agents themselves) has a Detectable component that provides team identification and categorization information.

## Overview

The Detectable component is the core system that enables AI perception in the game. It serves as a standardized way to identify and categorize all interactive objects, from AI agents and players to power-ups and flags. Understanding Detectable helps students grasp how their AI agents are identified by others and how they can identify different objects in the game world.

**Important Note**: Your AI agent automatically has a Detectable component (accessed via `MyDetectable`) that other agents use to identify your team and agent type.

## Team Enum

The Team enum defines all possible team affiliations in the game:

```csharp
public enum Team
{
    Red,   // Represents the red team
    Blue,  // Represents the blue team
    None,  // No team affiliation
    Both   // Both teams simultaneously (used for shared or contested states)
}
```

### Team Values Explained
- **Red/Blue**: Standard team assignments for competitive gameplay
- **None**: Used for neutral objects like uncontested power-ups or environmental elements
- **Both**: Special state used when objects are shared or contested by multiple teams (e.g., control points being fought over)

## Key Properties

### TeamID
```csharp
public Team TeamID { get; }
```
The team this object belongs to. This is the primary property used for friend-or-foe identification in AI decision-making.

## Usage Examples

### Basic Team Identification
```csharp
protected override void ExecuteAI()
{
    // Access your own team information
    Team myTeam = MyDetectable.TeamID;
    Debug.Log($"I am on team: {myTeam}");

    // Get enemy agents and check their teams
    var enemies = GetVisibleEnemiesSnapshot();

    foreach (var enemy in enemies)
    {
        // Note: PerceivedAgent doesn't directly expose Team, but we can infer it
        // since GetVisibleEnemiesSnapshot() only returns agents from opposing teams
        Debug.Log($"Found enemy agent {enemy.Id} at {enemy.Position}");
    }

    // Get allies and verify team alignment
    var allies = GetVisibleAlliesSnapshot();
    foreach (var ally in allies)
    {
        // Allies should always be from the same team as us
        Debug.Log($"Found ally agent {ally.Id} at {ally.Position}");
    }

    // Example of team-based strategic decisions
    if (myTeam == Team.Red)
    {
        ExecuteRedTeamStrategy();
    }
    else if (myTeam == Team.Blue)
    {
        ExecuteBlueTeamStrategy();
    }
    else
    {
        Debug.LogWarning("Agent has no team assignment - this is unusual!");
        ExecuteNeutralStrategy();
    }
}

void ExecuteRedTeamStrategy()
{
    Debug.Log("Executing red team specific tactics");
    // Red team might favor aggressive, fast-paced strategies
}

void ExecuteBlueTeamStrategy()
{
    Debug.Log("Executing blue team specific tactics");
    // Blue team might favor defensive, coordinated strategies
}

void ExecuteNeutralStrategy()
{
    Debug.Log("Executing neutral tactics - avoiding conflicts");
}
```
This basic team identification example demonstrates how to access and use team information for strategic decision-making. The `MyDetectable.TeamID` property provides your agent's team affiliation, which forms the foundation for all friend-or-foe decisions. While PerceivedAgent structures don't directly expose team information, the perception system automatically filters agents by team relationship - `GetVisibleEnemiesSnapshot()` only returns opposing team members, while `GetVisibleAlliesSnapshot()` returns same-team agents. This automatic filtering simplifies AI logic while the team-specific strategy methods enable tailored tactical behaviors based on team identity.

### Team-Based Flag Strategy
```csharp
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();
    Team myTeam = MyDetectable.TeamID;

    foreach (var flag in flags)
    {
        if (flag.Team == myTeam)
        {
            // This is our team's flag
            Debug.Log($"Found our team flag ({myTeam}) at {flag.Position}");

            if (MyFlagCarrier.HasFlag)
            {
                // We're carrying enemy flag, return to our base
                Debug.Log("Returning enemy flag to our base");
                MoveTo(flag.Position);
            }
            else
            {
                // Our flag might need defending
                Debug.Log("Our flag may need defense");
                CheckFlagDefenseNeeded(flag);
            }
        }
        else if (flag.Team != Team.None && flag.Team != Team.Both)
        {
            // This is an enemy flag
            Debug.Log($"Found enemy flag ({flag.Team}) at {flag.Position}");

            if (!MyFlagCarrier.HasFlag)
            {
                // We can capture the enemy flag
                Debug.Log("Moving to capture enemy flag");
                MoveTo(flag.Position);
            }
            else
            {
                Debug.Log("Already carrying a flag, ignoring enemy flag");
            }
        }
        else
        {
            // Neutral or contested flag
            Debug.Log($"Found neutral/contested flag ({flag.Team}) at {flag.Position}");
            // Handle special flag states
            HandleSpecialFlagState(flag);
        }
    }
}

void CheckFlagDefenseNeeded(PerceivedFlag ourFlag)
{
    var enemies = GetVisibleEnemiesSnapshot();
    bool enemiesNearFlag = false;

    foreach (var enemy in enemies)
    {
        float distanceToFlag = Vector3.Distance(enemy.Position, ourFlag.Position);
        if (distanceToFlag < 10f)
        {
            enemiesNearFlag = true;
            Debug.Log($"Enemy {enemy.Id} is threatening our flag!");
            break;
        }
    }

    if (enemiesNearFlag)
    {
        Debug.Log("Enemies near our flag - moving to defend");
        MoveTo(ourFlag.Position);

        // Target closest enemy to the flag
        var closestThreat = GetClosestEnemyToPosition(enemies, ourFlag.Position);
        if (closestThreat.HasValue)
        {
            SetTarget(closestThreat.Value);
        }
    }
    else
    {
        Debug.Log("Our flag appears secure");
    }
}

void HandleSpecialFlagState(PerceivedFlag flag)
{
    if (flag.Team == Team.None)
    {
        Debug.Log("Found neutral flag - may be safe to approach");
        // Neutral flags might be unguarded
        MoveTo(flag.Position);
    }
    else if (flag.Team == Team.Both)
    {
        Debug.Log("Found contested flag - battle in progress");
        // Both teams are fighting for this flag
        MoveTo(flag.Position); // Join the fight

        // Look for enemies to engage
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            SetTarget(enemies[0]);
        }
    }
}

PerceivedAgent? GetClosestEnemyToPosition(IReadOnlyList<PerceivedAgent> enemies, Vector3 position)
{
    if (enemies.Count == 0) return null;

    PerceivedAgent closest = enemies[0];
    float closestDistance = Vector3.Distance(enemies[0].Position, position);

    foreach (var enemy in enemies)
    {
        float distance = Vector3.Distance(enemy.Position, position);
        if (distance < closestDistance)
        {
            closest = enemy;
            closestDistance = distance;
        }
    }

    return closest;
}
```
This team-based flag strategy showcases sophisticated objective handling using team identification through the Detectable system. The algorithm compares `flag.Team` with `MyDetectable.TeamID` to distinguish between friendly flags (defend/return to), enemy flags (capture), and special states like neutral (`Team.None`) or contested (`Team.Both`) flags. The defensive logic demonstrates threat assessment by checking enemy proximity to friendly flags, automatically prioritizing flag defense when enemies approach. The special state handling shows how `Team.None` and `Team.Both` provide additional tactical information - neutral flags might be uncontested opportunities while contested flags indicate active battles requiring immediate attention.

### Multi-Team Game Mode Support
```csharp
protected override void ExecuteAI()
{
    Team myTeam = MyDetectable.TeamID;

    // Handle different team scenarios
    switch (myTeam)
    {
        case Team.Red:
            HandleRedTeamObjectives();
            break;

        case Team.Blue:
            HandleBlueTeamObjectives();
            break;

        case Team.None:
            HandleNeutralObjectives();
            break;

        case Team.Both:
            // This would be unusual for an agent, but handle gracefully
            Debug.LogWarning("Agent assigned to both teams - using neutral strategy");
            HandleNeutralObjectives();
            break;

        default:
            Debug.LogError($"Unknown team assignment: {myTeam}");
            HandleNeutralObjectives();
            break;
    }
}

void HandleRedTeamObjectives()
{
    Debug.Log("Red team AI: Focusing on aggressive objectives");

    // Red team strategy might prioritize fast flag captures
    var flags = GetVisibleFlagsSnapShot();
    foreach (var flag in flags)
    {
        // Target any non-red flags
        if (flag.Team != Team.Red && flag.Team != Team.Both)
        {
            Debug.Log($"Red team targeting {flag.Team} flag");
            MoveTo(flag.Position);
            break;
        }
    }

    // If no flags, look for enemies to engage
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count > 0)
    {
        Debug.Log("Red team engaging enemies");
        SetTarget(enemies[0]);
        MoveTo(enemies[0].Position);
    }
}

void HandleBlueTeamObjectives()
{
    Debug.Log("Blue team AI: Focusing on defensive objectives");

    // Blue team strategy might prioritize flag defense
    var flags = GetVisibleFlagsSnapShot();
    var allies = GetVisibleAlliesSnapshot();

    // First priority: defend our flags
    foreach (var flag in flags)
    {
        if (flag.Team == Team.Blue)
        {
            Debug.Log("Blue team defending our flag");

            // Check if flag needs defense
            var enemies = GetVisibleEnemiesSnapshot();
            bool flagThreatened = false;

            foreach (var enemy in enemies)
            {
                if (Vector3.Distance(enemy.Position, flag.Position) < 15f)
                {
                    flagThreatened = true;
                    break;
                }
            }

            if (flagThreatened)
            {
                Debug.Log("Our flag is threatened - defending");
                MoveTo(flag.Position);
                return;
            }
        }
    }

    // Second priority: support allies
    if (allies.Count > 0)
    {
        Debug.Log("Blue team supporting allies");
        MoveTo(allies[0].Position);
        return;
    }

    // Third priority: contest enemy objectives
    foreach (var flag in flags)
    {
        if (flag.Team != Team.Blue && flag.Team != Team.Both)
        {
            Debug.Log("Blue team contesting enemy objective");
            MoveTo(flag.Position);
            break;
        }
    }
}

void HandleNeutralObjectives()
{
    Debug.Log("Neutral AI: Avoiding conflicts, seeking opportunities");

    // Neutral agents might focus on power-ups and avoid combat
    var powerUps = GetVisiblePowerUpsSnapshot();
    if (powerUps.Count > 0)
    {
        Debug.Log("Neutral agent collecting power-ups");
        MoveTo(powerUps[0].Position);

        if (Vector3.Distance(transform.position, powerUps[0].Position) < 2f)
        {
            TryConsumePowerup(powerUps[0].Id);
        }
        return;
    }

    // If enemies are visible, move away
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count > 0)
    {
        Debug.Log("Neutral agent avoiding combat");

        // Calculate average enemy position and move away
        Vector3 averageEnemyPos = Vector3.zero;
        foreach (var enemy in enemies)
        {
            averageEnemyPos += enemy.Position;
        }
        averageEnemyPos /= enemies.Count;

        // Move in opposite direction
        Vector3 escapeDirection = (transform.position - averageEnemyPos).normalized;
        MoveTo(transform.position + escapeDirection * 10f);
    }
    else
    {
        Debug.Log("Neutral agent patrolling safely");
        // Move to center or safe area
        MoveTo(Vector3.zero);
    }
}
```
This multi-team game mode support example demonstrates comprehensive team-aware AI architecture using the Team enum system. The switch statement provides clean handling for all possible team states, including edge cases like `Team.Both` and unknown values. Each team implementation showcases different strategic philosophies - red team favors aggressive offense, blue team prioritizes defense and coordination, while neutral agents avoid conflict entirely. The robust error handling ensures graceful behavior even with unexpected team assignments. This pattern scales well to complex game modes and provides a foundation for implementing sophisticated team-specific AI behaviors.

### Advanced Team Coordination
```csharp
protected override void ExecuteAI()
{
    Team myTeam = MyDetectable.TeamID;
    var allies = GetVisibleAlliesSnapshot();
    var enemies = GetVisibleEnemiesSnapshot();

    Debug.Log($"Team {myTeam} agent sees {allies.Count} allies and {enemies.Count} enemies");

    // Calculate team strength ratios
    float teamStrengthRatio = CalculateTeamStrength(allies, enemies);

    if (teamStrengthRatio > 1.5f)
    {
        // We have significant advantage
        ExecuteAdvantageStrategy(myTeam, enemies);
    }
    else if (teamStrengthRatio < 0.7f)
    {
        // We are at disadvantage
        ExecuteDisadvantageStrategy(myTeam, allies, enemies);
    }
    else
    {
        // Roughly equal strength
        ExecuteBalancedStrategy(myTeam, allies, enemies);
    }
}

float CalculateTeamStrength(IReadOnlyList<PerceivedAgent> allies, IReadOnlyList<PerceivedAgent> enemies)
{
    int allyCount = allies.Count + 1; // +1 for ourselves
    int enemyCount = enemies.Count;

    if (enemyCount == 0) return float.MaxValue; // No enemies = infinite advantage

    return (float)allyCount / enemyCount;
}

void ExecuteAdvantageStrategy(Team myTeam, IReadOnlyList<PerceivedAgent> enemies)
{
    Debug.Log($"Team {myTeam} has numerical advantage - executing aggressive strategy");

    if (enemies.Count > 0)
    {
        // With advantage, we can afford to be aggressive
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

        Debug.Log($"Team {myTeam} engaging enemy {closestEnemy.Id} with advantage");
        SetTarget(closestEnemy);
        MoveTo(closestEnemy.Position);
    }
    else
    {
        // No enemies visible, push for objectives
        var flags = GetVisibleFlagsSnapShot();
        foreach (var flag in flags)
        {
            if (flag.Team != myTeam)
            {
                Debug.Log($"Team {myTeam} pushing for enemy objective with advantage");
                MoveTo(flag.Position);
                break;
            }
        }
    }
}

void ExecuteDisadvantageStrategy(Team myTeam, IReadOnlyList<PerceivedAgent> allies, IReadOnlyList<PerceivedAgent> enemies)
{
    Debug.Log($"Team {myTeam} at disadvantage - executing defensive strategy");

    if (allies.Count > 0)
    {
        // Group up with allies for mutual support
        var closestAlly = allies[0];
        float closestDistance = Vector3.Distance(transform.position, closestAlly.Position);

        foreach (var ally in allies)
        {
            float distance = Vector3.Distance(transform.position, ally.Position);
            if (distance < closestDistance)
            {
                closestAlly = ally;
                closestDistance = distance;
            }
        }

        Debug.Log($"Team {myTeam} grouping with ally {closestAlly.Id} for support");
        MoveTo(closestAlly.Position);

        // If grouped, help defend against nearby threats
        if (closestDistance < 5f)
        {
            var nearbyEnemies = new List<PerceivedAgent>();
            foreach (var enemy in enemies)
            {
                if (Vector3.Distance(enemy.Position, transform.position) < 10f)
                {
                    nearbyEnemies.Add(enemy);
                }
            }

            if (nearbyEnemies.Count > 0)
            {
                Debug.Log($"Team {myTeam} defending with ally against nearby threats");
                SetTarget(nearbyEnemies[0]);
            }
        }
    }
    else
    {
        // No allies visible - retreat to safety
        Debug.Log($"Team {myTeam} retreating to safety - no allies available");

        // Move away from enemies
        if (enemies.Count > 0)
        {
            Vector3 averageEnemyPos = Vector3.zero;
            foreach (var enemy in enemies)
            {
                averageEnemyPos += enemy.Position;
            }
            averageEnemyPos /= enemies.Count;

            Vector3 retreatDirection = (transform.position - averageEnemyPos).normalized;
            MoveTo(transform.position + retreatDirection * 15f);
        }
        else
        {
            // Move toward potential ally spawn or safe area
            MoveTo(GetTeamSafeZone(myTeam));
        }
    }
}

void ExecuteBalancedStrategy(Team myTeam, IReadOnlyList<PerceivedAgent> allies, IReadOnlyList<PerceivedAgent> enemies)
{
    Debug.Log($"Team {myTeam} in balanced situation - executing tactical strategy");

    // Look for tactical advantages
    var flags = GetVisibleFlagsSnapShot();
    var powerUps = GetVisiblePowerUpsSnapshot();

    // Priority 1: Contest objectives if we have slight advantage locally
    foreach (var flag in flags)
    {
        if (flag.Team != myTeam)
        {
            // Count allies and enemies near this flag
            int alliesNearFlag = 0;
            int enemiesNearFlag = 0;

            foreach (var ally in allies)
            {
                if (Vector3.Distance(ally.Position, flag.Position) < 8f)
                    alliesNearFlag++;
            }

            foreach (var enemy in enemies)
            {
                if (Vector3.Distance(enemy.Position, flag.Position) < 8f)
                    enemiesNearFlag++;
            }

            float myDistanceToFlag = Vector3.Distance(transform.position, flag.Position);
            if (myDistanceToFlag < 8f) alliesNearFlag++; // Count ourselves

            if (alliesNearFlag >= enemiesNearFlag)
            {
                Debug.Log($"Team {myTeam} has local advantage at flag - contesting");
                MoveTo(flag.Position);
                return;
            }
        }
    }

    // Priority 2: Collect power-ups for advantage
    if (powerUps.Count > 0 && GetActiveBuffs().Count == 0)
    {
        var closestPowerUp = powerUps[0];
        Debug.Log($"Team {myTeam} collecting power-up for tactical advantage");
        MoveTo(closestPowerUp.Position);

        if (Vector3.Distance(transform.position, closestPowerUp.Position) < 2f)
        {
            TryConsumePowerup(closestPowerUp.Id);
        }
        return;
    }

    // Priority 3: Support allies in combat
    if (allies.Count > 0 && enemies.Count > 0)
    {
        Debug.Log($"Team {myTeam} providing tactical support");
        MoveTo(allies[0].Position);

        if (enemies.Count > 0)
        {
            SetTarget(enemies[0]);
        }
    }
}

Vector3 GetTeamSafeZone(Team team)
{
    // Return team-specific safe zone coordinates
    // This would typically be based on spawn areas or base locations
    switch (team)
    {
        case Team.Red:
            return new Vector3(-20, 0, 0); // Red team safe zone
        case Team.Blue:
            return new Vector3(20, 0, 0);  // Blue team safe zone
        default:
            return Vector3.zero; // Neutral center
    }
}
```
This advanced team coordination example demonstrates sophisticated tactical AI using team identification and numerical analysis. The system calculates team strength ratios to determine strategic posture - advantage scenarios enable aggressive play, disadvantage triggers defensive grouping, while balanced situations require tactical decision-making. The local advantage calculation for objectives shows how team awareness enables micro-tactical decisions, counting allied and enemy forces near specific targets. The retreat-to-safety mechanism uses team-specific safe zones, demonstrating how `MyDetectable.TeamID` enables location-aware strategic behavior. This comprehensive approach showcases how the Detectable system enables complex, team-aware AI architectures.

## How Detectable Enables AI Perception

### The Detection Chain
1. **Objects Get Detectable Components**: All interactive objects (agents, power-ups, flags) have Detectable components
2. **BaseAI Perception Methods Use Detectables**: Methods like `GetVisibleEnemiesSnapshot()` filter objects based on Detectable properties
3. **Team Filtering Happens Automatically**: BaseAI methods compare `TeamID` values to separate friends from enemies
4. **Your AI Gets Filtered Results**: You receive pre-categorized lists based on team relationships

### Example of Automatic Filtering
```csharp
// When you call this method:
var enemies = GetVisibleEnemiesSnapshot();

// Behind the scenes, BaseAI:
// 1. Gets all Detectable objects in vision range
// 2. Filters for Agent/Player types only
// 3. Compares their TeamID with your MyDetectable.TeamID
// 4. Returns only objects with different TeamID values
```

## Key Points

- **Universal Component**: Every interactive object has a Detectable component for identification
- **Team Foundation**: `TeamID` is the core property used for friend-or-foe identification
- **Automatic Filtering**: BaseAI methods use Detectable properties to pre-filter perception results
- **Your Agent Has One**: Access your agent's Detectable via `MyDetectable.TeamID`
- **Four Team States**: Red, Blue, None (neutral), and Both (contested/shared)
- **Consistent Identification**: The same system works for agents, flags, power-ups, and all game objects

## Best Practices

### Always Use Team Comparison for Custom Logic
```csharp
// Good: Use team comparison for custom identification logic
protected override void ExecuteAI()
{
    Team myTeam = MyDetectable.TeamID;
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team == myTeam)
        {
            // Handle friendly flag
        }
        else if (flag.Team != Team.None && flag.Team != Team.Both)
        {
            // Handle enemy flag
        }
    }
}

// Bad: Making assumptions about team relationships
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team == Team.Red) // Assumes we know which team we're on
        {
            // This logic breaks if we're on Blue team
        }
    }
}
```
**Why This Matters**: Always compare against your own team (`MyDetectable.TeamID`) rather than hardcoding team values. This makes your AI work correctly regardless of which team it's assigned to.

### Handle All Team States
```csharp
// Good: Comprehensive team state handling
protected override void ExecuteAI()
{
    Team myTeam = MyDetectable.TeamID;
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        switch (flag.Team)
        {
            case Team.Red:
            case Team.Blue:
                if (flag.Team == myTeam)
                {
                    HandleFriendlyFlag(flag);
                }
                else
                {
                    HandleEnemyFlag(flag);
                }
                break;

            case Team.None:
                HandleNeutralFlag(flag);
                break;

            case Team.Both:
                HandleContestedFlag(flag);
                break;

            default:
                Debug.LogWarning($"Unknown team state: {flag.Team}");
                break;
        }
    }
}

// Bad: Ignoring special team states
protected override void ExecuteAI()
{
    var flags = GetVisibleFlagsSnapShot();

    foreach (var flag in flags)
    {
        if (flag.Team == MyDetectable.TeamID)
        {
            // Handle friendly
        }
        else
        {
            // This incorrectly treats Team.None and Team.Both as enemies
        }
    }
}
```
**Why This Matters**: Team.None and Team.Both represent special states that require different handling than standard enemy teams. Proper handling of all team states prevents incorrect tactical decisions.

Remember: The Detectable system is the foundation of all AI perception - understanding how it works helps you create more sophisticated and reliable AI behaviors!