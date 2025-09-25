# Agent

This page documents the **Agent** base class that all game characters inherit from, including the **BaseAI** class that student AI implementations extend. Understanding Agent helps students grasp the foundation of their AI agents and the core functionality available to them.

## Overview

Agent is an abstract base class that provides fundamental functionality for all game characters, including players, NPCs, and AI agents. The BaseAI class that students work with inherits from Agent, which means all Agent properties and methods are available in your AI implementations.

**Important Note**: Since BaseAI inherits from Agent, all the properties and methods documented here are directly accessible in your AI code via `this.PropertyName` or simply `PropertyName`.

## Inheritance Hierarchy

```
MonoBehaviour
    ↳ Agent (abstract base class)
        ↳ BaseAI (your AI extends this)
            ↳ YourAI (your implementation)
```

## Key Properties

### IsAlive
```csharp
public bool IsAlive { get; }
```
Indicates whether this agent is currently alive in the game. When an agent dies, this becomes `false` and all active buffs are automatically cleared.

### MyDetectable
```csharp
public Detectable MyDetectable { get; }
```
The Detectable component attached to this agent, used for AI sensing and targeting. This component contains the agent's `TeamID` and `Type` information that other agents use for identification.

### AgentID
```csharp
public int AgentID { get; }
```
Unique identifier assigned to this agent instance. Each agent gets a sequential ID starting from 1. This ID persists for the agent's lifetime and is used in targeting and tracking systems.

## Key Methods

### GetActiveBuffs()
```csharp
public virtual IReadOnlyList<Buff> GetActiveBuffs()
```
Returns a read-only list of all currently active power-up buffs on this agent. Use this to check what enhancements the agent currently has.

### TryConsumePowerup(int id)
```csharp
public bool TryConsumePowerup(int id)
```
Attempts to consume a power-up with the specified ID. Returns `true` if successful, `false` if the power-up doesn't exist, is too far away, or has already been consumed by another agent.

## Usage Examples

### Basic Agent Information Access
```csharp
protected override void ExecuteAI()
{
    // Access inherited Agent properties
    Debug.Log($"Agent ID: {AgentID}");
    Debug.Log($"Is Alive: {IsAlive}");
    Debug.Log($"Team: {MyDetectable.TeamID}");

    // Check if we're still alive before making decisions
    if (!IsAlive)
    {
        Debug.Log("Agent is dead, skipping AI logic");
        return;
    }

    // Normal AI logic continues...
    var enemies = GetVisibleEnemiesSnapshot();
    if (enemies.Count > 0)
    {
        Debug.Log($"Agent {AgentID} found {enemies.Count} enemies");
    }
}
```
This basic example demonstrates how to access fundamental agent information inherited from the Agent base class. The `IsAlive` check is crucial for preventing AI logic from executing on dead agents, which could cause unexpected behaviors. The `AgentID` provides unique identification for logging and debugging, while `MyDetectable.TeamID` gives access to team affiliation. This information forms the foundation for all AI decision-making processes.

### Power-Up Management
```csharp
protected override void ExecuteAI()
{
    // Check current buff status using inherited method
    var activeBuffs = GetActiveBuffs();

    Debug.Log($"Agent has {activeBuffs.Count} active buffs");

    // List all active buffs for debugging
    foreach (var buff in activeBuffs)
    {
        Debug.Log($"Active buff: {buff.GetType().Name}");
    }

    // Only collect power-ups if we don't have too many buffs
    if (activeBuffs.Count < 2)
    {
        var powerUps = GetVisiblePowerUpsSnapshot();
        if (powerUps.Count > 0)
        {
            var closestPowerUp = powerUps[0];
            float closestDistance = Vector3.Distance(transform.position, closestPowerUp.Position);

            // Find the closest power-up
            foreach (var powerUp in powerUps)
            {
                float distance = Vector3.Distance(transform.position, powerUp.Position);
                if (distance < closestDistance)
                {
                    closestPowerUp = powerUp;
                    closestDistance = distance;
                }
            }

            // Move toward the closest power-up
            MoveTo(closestPowerUp.Position);

            // Try to consume it when close enough (using inherited method)
            if (closestDistance < 2f)
            {
                bool consumed = TryConsumePowerup(closestPowerUp.Id);
                if (consumed)
                {
                    Debug.Log($"Agent {AgentID} successfully consumed power-up {closestPowerUp.Id}");
                }
                else
                {
                    Debug.Log("Power-up consumption failed - may have been taken by another agent");
                }
            }
        }
    }
    else
    {
        Debug.Log("Agent already has enough buffs, focusing on other objectives");
    }
}
```
This power-up management example showcases intelligent buff monitoring and acquisition using inherited Agent functionality. The system uses `GetActiveBuffs()` to prevent buff overaccumulation, maintaining optimal enhancement levels without waste. The `TryConsumePowerup()` method provides safe power-up consumption with automatic race condition handling - if another agent takes the power-up first, the method fails gracefully without errors. The buff count limitation (< 2) demonstrates strategic resource management, preventing agents from hoarding power-ups when they could be more valuable to teammates.

### Team-Based Decision Making
```csharp
protected override void ExecuteAI()
{
    if (!IsAlive) return; // Always check life status first

    // Use inherited Detectable information for team logic
    Team myTeam = MyDetectable.TeamID;

    var allAgents = GetVisibleEnemiesSnapshot();
    var allies = GetVisibleAlliesSnapshot();

    Debug.Log($"Agent {AgentID} (Team {myTeam}) sees {allAgents.Count} enemies and {allies.Count} allies");

    // Make team-specific strategic decisions
    if (myTeam == Team.Red)
    {
        HandleRedTeamStrategy(allAgents, allies);
    }
    else if (myTeam == Team.Blue)
    {
        HandleBlueTeamStrategy(allAgents, allies);
    }
    else
    {
        Debug.LogWarning($"Agent {AgentID} has no team assignment!");
        HandleNeutralStrategy(allAgents);
    }
}

void HandleRedTeamStrategy(IReadOnlyList<PerceivedAgent> enemies, IReadOnlyList<PerceivedAgent> allies)
{
    Debug.Log($"Red Team Agent {AgentID} executing team strategy");

    // Red team might prioritize aggressive tactics
    if (enemies.Count > 0)
    {
        var target = enemies[0];
        SetTarget(target);
        MoveTo(target.Position);
        Debug.Log($"Red Agent {AgentID} engaging enemy {target.Id}");
    }
    else if (allies.Count > 0)
    {
        // Move to support allies when no enemies visible
        var closestAlly = allies[0];
        MoveTo(closestAlly.Position);
        Debug.Log($"Red Agent {AgentID} supporting ally at {closestAlly.Position}");
    }
}

void HandleBlueTeamStrategy(IReadOnlyList<PerceivedAgent> enemies, IReadOnlyList<PerceivedAgent> allies)
{
    Debug.Log($"Blue Team Agent {AgentID} executing team strategy");

    // Blue team might prioritize defensive tactics
    if (enemies.Count > allies.Count)
    {
        Debug.Log($"Blue Agent {AgentID} outnumbered, seeking allies for support");
        if (allies.Count > 0)
        {
            var closestAlly = allies[0];
            MoveTo(closestAlly.Position);
        }
        else
        {
            // Retreat to a safer position
            MoveTo(Vector3.zero); // Move toward center/safe zone
        }
    }
    else
    {
        // Engage when we have numerical advantage
        if (enemies.Count > 0)
        {
            var target = enemies[0];
            SetTarget(target);
            MoveTo(target.Position);
        }
    }
}

void HandleNeutralStrategy(IReadOnlyList<PerceivedAgent> enemies)
{
    Debug.Log($"Neutral Agent {AgentID} avoiding conflicts");

    // Neutral agents might avoid combat entirely
    if (enemies.Count > 0)
    {
        // Move away from enemies
        Vector3 averageEnemyPosition = Vector3.zero;
        foreach (var enemy in enemies)
        {
            averageEnemyPosition += enemy.Position;
        }
        averageEnemyPosition /= enemies.Count;

        // Move in opposite direction
        Vector3 escapeDirection = (transform.position - averageEnemyPosition).normalized * 10f;
        MoveTo(transform.position + escapeDirection);
    }
}
```
This team-based decision making example demonstrates sophisticated strategic AI using inherited Agent properties for team identification. The system uses `MyDetectable.TeamID` to access team affiliation and implement team-specific behaviors - red team agents might favor aggressive tactics while blue team agents employ defensive strategies. The unique `AgentID` enables detailed logging and debugging of individual agent behaviors within team contexts. The life status check (`IsAlive`) prevents dead agents from executing strategy logic, maintaining game state consistency. This approach showcases how Agent inheritance provides the foundation for complex, team-aware AI behaviors.

### Buff-Aware Combat Strategy
```csharp
protected override void ExecuteAI()
{
    if (!IsAlive) return;

    var activeBuffs = GetActiveBuffs();
    var enemies = GetVisibleEnemiesSnapshot();

    // Adjust combat behavior based on active buffs
    bool hasSpeedBuff = HasBuffOfType<MushroomBuff>(activeBuffs);
    bool hasDebuff = HasBuffOfType<MushroomDebuff>(activeBuffs);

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

        if (hasSpeedBuff)
        {
            Debug.Log($"Agent {AgentID} has speed buff - engaging aggressively");
            SetTarget(closestEnemy);
            MoveTo(closestEnemy.Position);
        }
        else if (hasDebuff)
        {
            Debug.Log($"Agent {AgentID} is debuffed - playing defensively");

            if (closestDistance < 8f)
            {
                // Too close while debuffed - retreat
                Vector3 retreatDirection = (transform.position - closestEnemy.Position).normalized * 5f;
                MoveTo(transform.position + retreatDirection);
            }
            else
            {
                // Maintain distance and look for power-ups to counter debuff
                var powerUps = GetVisiblePowerUpsSnapshot();
                if (powerUps.Count > 0)
                {
                    var closestPowerUp = powerUps[0];
                    MoveTo(closestPowerUp.Position);

                    float powerUpDistance = Vector3.Distance(transform.position, closestPowerUp.Position);
                    if (powerUpDistance < 2f)
                    {
                        TryConsumePowerup(closestPowerUp.Id);
                    }
                }
            }
        }
        else
        {
            Debug.Log($"Agent {AgentID} has no special buffs - standard combat");

            if (closestDistance < 10f)
            {
                SetTarget(closestEnemy);
                MoveTo(closestEnemy.Position);
            }
            else
            {
                // Look for buffs before engaging distant enemies
                var powerUps = GetVisiblePowerUpsSnapshot();
                if (powerUps.Count > 0)
                {
                    var closestPowerUp = powerUps[0];
                    MoveTo(closestPowerUp.Position);

                    if (Vector3.Distance(transform.position, closestPowerUp.Position) < 2f)
                    {
                        TryConsumePowerup(closestPowerUp.Id);
                    }
                }
                else
                {
                    MoveTo(closestEnemy.Position);
                }
            }
        }
    }
    else
    {
        Debug.Log($"Agent {AgentID} has {activeBuffs.Count} buffs but no enemies visible");

        // Use buff time productively
        if (activeBuffs.Count > 0)
        {
            // Move to strategic positions while buffed
            var flags = GetVisibleFlagsSnapShot();
            if (flags.Count > 0)
            {
                foreach (var flag in flags)
                {
                    if (flag.Team != MyDetectable.TeamID)
                    {
                        Debug.Log("Moving to capture enemy flag while buffed");
                        MoveTo(flag.Position);
                        break;
                    }
                }
            }
        }
    }
}

bool HasBuffOfType<T>(IReadOnlyList<Buff> buffs) where T : Buff
{
    foreach (var buff in buffs)
    {
        if (buff is T)
        {
            return true;
        }
    }
    return false;
}
```
This buff-aware combat strategy demonstrates advanced tactical adaptation using the Agent's inherited buff management system. The algorithm uses `GetActiveBuffs()` to assess current enhancements and modify combat behavior accordingly - speed buffs trigger aggressive engagement while debuffs promote defensive positioning and power-up seeking. The `TryConsumePowerup()` method enables strategic buff acquisition to counter negative effects or enhance positive ones. The buff type checking (`HasBuffOfType<T>`) provides specific tactical responses to different enhancement types. This approach showcases how Agent inheritance enables sophisticated, adaptation-based AI behaviors that respond intelligently to changing agent capabilities.

## Agent vs BaseAI Relationship

### What Agent Provides
- **Core Identity**: `AgentID`, `IsAlive`, team affiliation via `MyDetectable`
- **Buff Management**: Power-up application, removal, and querying systems
- **Power-Up Consumption**: Safe power-up acquisition with race condition handling
- **Basic Lifecycle**: Respawn handling and death state management

### What BaseAI Adds
- **AI-Specific Methods**: `MoveTo()`, `SetTarget()`, perception methods like `GetVisibleEnemiesSnapshot()`
- **Navigation**: NavMesh integration and pathfinding capabilities
- **Combat Systems**: Targeting, shooting, and tactical behaviors
- **Perception**: Vision systems for detecting enemies, allies, flags, and power-ups

### Usage Pattern
```csharp
public class MyAI : BaseAI
{
    protected override void ExecuteAI()
    {
        // Agent inherited properties:
        if (!IsAlive) return;              // From Agent
        int myId = AgentID;                // From Agent
        var buffs = GetActiveBuffs();      // From Agent
        Team myTeam = MyDetectable.TeamID; // From Agent

        // BaseAI specific methods:
        var enemies = GetVisibleEnemiesSnapshot(); // From BaseAI
        MoveTo(somePosition);                      // From BaseAI
        SetTarget(enemy);                          // From BaseAI
    }
}
```

## Key Points

- **Agent is the Foundation**: All game characters inherit from Agent, providing core identity and buff systems
- **BaseAI Extends Agent**: Your AI classes inherit from BaseAI, which inherits from Agent, giving you access to both layers
- **Unique Identity**: Every agent has a unique `AgentID` for identification and tracking
- **Team Awareness**: Access team information via `MyDetectable.TeamID` for strategic decisions
- **Buff Management**: Use `GetActiveBuffs()` and `TryConsumePowerup()` for power-up strategies
- **Life State**: Always check `IsAlive` to prevent logic execution on dead agents
- **Thread-Safe**: Agent properties are safe to access from AI logic without synchronization concerns

## Best Practices

### Always Check Life Status
```csharp
// Good: Check life status before executing logic
protected override void ExecuteAI()
{
    if (!IsAlive) return; // Prevent dead agent logic

    // AI logic here...
}

// Bad: Executing logic on potentially dead agents
protected override void ExecuteAI()
{
    var enemies = GetVisibleEnemiesSnapshot(); // Could execute on dead agent
}
```
**Why This Matters**: Dead agents should not execute AI logic as they cannot move, fight, or interact with the game world. The `IsAlive` check prevents inconsistent behavior and potential errors.

### Efficient Buff Management
```csharp
// Good: Cache buff list and check efficiently
protected override void ExecuteAI()
{
    if (!IsAlive) return;

    var activeBuffs = GetActiveBuffs(); // Single call
    bool hasSpeedBuff = activeBuffs.Any(b => b is MushroomBuff);
    bool isDebuffed = activeBuffs.Any(b => b is MushroomDebuff);

    // Use cached results for decisions
    if (hasSpeedBuff) { /* aggressive behavior */ }
    else if (isDebuffed) { /* defensive behavior */ }
}

// Bad: Multiple calls to GetActiveBuffs()
protected override void ExecuteAI()
{
    if (GetActiveBuffs().Count > 0) // First call
    {
        if (GetActiveBuffs().Any(b => b is MushroomBuff)) // Second call - wasteful
        {
            // Logic here
        }
    }
}
```
**Why This Matters**: `GetActiveBuffs()` creates a new read-only collection each time it's called. Caching the result improves performance and ensures consistent data throughout the frame.

Remember: Understanding Agent helps you leverage the full power of the inheritance hierarchy. Your AI has access to both Agent's foundational systems and BaseAI's specialized AI capabilities!