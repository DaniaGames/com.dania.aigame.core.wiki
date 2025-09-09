# How to Create Your Own AI

This guide will walk you through creating your own AI from scratch using the AI game framework. We'll cover everything from the basic setup to advanced techniques, using the EasyAI example as our foundation.

## Table of Contents
1. [Project Structure Overview](#project-structure-overview)
2. [Step 1: Create Your AI Class](#step-1-create-your-ai-class)
3. [Step 2: Create Your AI Factory](#step-2-create-your-ai-factory)
4. [Step 3: Implement Core Methods](#step-3-implement-core-methods)
5. [Step 4: Add State Machine Logic (Optional)](#step-4-add-state-machine-logic-optional)
6. [Step 5: Create Custom States (Advanced)](#step-5-create-custom-states-advanced)
7. [Testing Your AI](#testing-your-ai)
8. [Common Patterns and Examples](#common-patterns-and-examples)

## Project Structure Overview

The AI framework is organized as follows:

```
Assets/Scripts/
├── Core/                          # Core game systems (DO NOT MODIFY)
│   ├── Characters/BaseAI.cs       # Base class you inherit from
│   ├── GameModes/                 # Game mode implementations
│   └── Managers/                  # System managers
└── Student/                       # YOUR WORKSPACE
    ├── AI/                        # Put your AI classes here
    │   └── Examples/               # Example AI implementations
    └── Factories/                  # Put your factory classes here
```

## Step 1: Create Your AI Class

### Basic AI Structure

Create a new C# script in `Assets/Scripts/Student/AI/` and inherit from `BaseAI`:

```csharp
using AIGame.Core;

namespace AIGame.Student
{
    /// <summary>
    /// My custom AI implementation.
    /// </summary>
    public class MyCustomAI : BaseAI
    {
        /// <summary>
        /// Called once when the AI is first initialized.
        /// Set up your AI's initial configuration here.
        /// </summary>
        protected override void StartAI()
        {
            // Initialize your AI here
        }

        /// <summary>
        /// Called every frame while the game is running.
        /// Put your main AI logic here.
        /// </summary>
        protected override void ExecuteAI()
        {
            // Your AI behavior goes here
        }

        /// <summary>
        /// Allocate your AI's stat points (total: 20 points).
        /// Called once during initialization.
        /// </summary>
        protected override void ConfigureStats()
        {
            // Distribute 20 points across stats
            AllocateStat(StatType.Speed, 5);
            AllocateStat(StatType.VisionRange, 5);
            AllocateStat(StatType.ProjectileRange, 5);
            AllocateStat(StatType.ReloadSpeed, 3);
            AllocateStat(StatType.DodgeCooldown, 2);
        }
    }
}
```

### Example: Simple AI that moves to objective

Here's a basic AI that moves toward the current objective:

```csharp
using AIGame.Core;
using UnityEngine;

namespace AIGame.Student
{
    public class SimpleAI : BaseAI
    {
        protected override void StartAI()
        {
            // Subscribe to respawn events
            Respawned += OnRespawned;
        }

        protected override void ExecuteAI()
        {
            // Always move toward the objective
            if (GameManager.Instance.Objective != null)
            {
                Vector3 objectivePosition = GameManager.Instance.Objective.transform.position;
                MoveTo(objectivePosition);
            }

            // Attack any visible enemies
            var enemies = GetVisibleEnemiesSnapshot();
            if (enemies.Count > 0)
            {
                var target = enemies[0]; // Attack the first enemy we see
                FaceTarget(target.Position);
                ThrowBallAt(target);
            }
        }

        protected override void ConfigureStats()
        {
            AllocateStat(StatType.Speed, 8);          // Fast movement
            AllocateStat(StatType.VisionRange, 6);    // Good vision
            AllocateStat(StatType.ProjectileRange, 4); // Decent range
            AllocateStat(StatType.ReloadSpeed, 2);     // Slow reload
        }

        private void OnRespawned()
        {
            Debug.Log("I respawned! Moving to objective.");
        }
    }
}
```

## Step 2: Create Your AI Factory

Every AI needs a factory to spawn instances during matches. Create a new script in `Assets/Scripts/Student/Factories/`:

```csharp
using UnityEngine;
using AIGame.Core;

namespace AIGame.Student
{
    /// <summary>
    /// Factory that creates MyCustomAI agents.
    /// </summary>
    [CreateAssetMenu(menuName = "Factories/MyCustomFactory")]
    public class MyCustomFactory : AgentFactory
    {
        /// <summary>
        /// Creates agents for one team using MyCustomAI behavior.
        /// </summary>
        /// <param name="agentPrefab">The agent prefab to instantiate.</param>
        /// <returns>Array of BaseAI agents.</returns>
        protected override BaseAI[] CreateAgents(GameObject agentPrefab)
        {
            // Create an array for the team
            var agents = new BaseAI[GameManager.Instance.AgentsPerTeam];

            // Create each agent and add your AI component
            for (int i = 0; i < agents.Length; i++)
            {
                agents[i] = GameObject.Instantiate(agentPrefab)
                                     .AddComponent<MyCustomAI>();
            }

            return agents;
        }
    }
}
```

### Creating the Factory Asset

1. Right-click in your Project window
2. Go to `Create > Factories > MyCustomFactory`
3. Name it something descriptive like "MyCustomAI_Factory"
4. Set the `Factory Name` field to display in the UI

## Step 3: Implement Core Methods

### Essential Methods to Override

```csharp
public class MyAdvancedAI : BaseAI
{
    protected override void StartAI()
    {
        // One-time initialization
        // Subscribe to events, set up initial state, etc.
        
        // Subscribe to game events
        if (GameManager.Instance.CurrentMode == GameMode.CaptureTheFlag)
        {
            CaptureTheFlag.Instance.FlagPickedUp += OnFlagPickedUp;
            CaptureTheFlag.Instance.FlagDropped += OnFlagDropped;
        }
        else if (GameManager.Instance.CurrentMode == GameMode.ControlPoint)
        {
            ControlPoint.Instance.PointChanged += OnPointChanged;
        }
    }

    protected override void ExecuteAI()
    {
        // Called every frame - put your main logic here
        
        // Check if we're alive
        if (!IsAlive) return;

        // Example: React based on game mode
        if (GameManager.Instance.CurrentMode == GameMode.CaptureTheFlag)
        {
            HandleCaptureTheFlag();
        }
        else if (GameManager.Instance.CurrentMode == GameMode.ControlPoint)
        {
            HandleControlPoint();
        }
    }

    protected override void ConfigureStats()
    {
        // Allocate exactly 20 points total
        AllocateStat(StatType.Speed, 6);
        AllocateStat(StatType.VisionRange, 5);
        AllocateStat(StatType.ProjectileRange, 5);
        AllocateStat(StatType.ReloadSpeed, 2);
        AllocateStat(StatType.DodgeCooldown, 2);
    }

    private void HandleCaptureTheFlag()
    {
        // CTF-specific logic
        Flag enemyFlag = (MyDetectable.TeamID == Team.Red) 
            ? CaptureTheFlag.Instance.BlueFlag 
            : CaptureTheFlag.Instance.RedFlag;

        if (enemyFlag.CurrentStatus == Flag.FlagStatus.OnBase)
        {
            // Enemy flag is at their base - go capture it
            MoveTo(enemyFlag.transform.position);
        }
        else if (enemyFlag.CurrentStatus == Flag.FlagStatus.Dropped)
        {
            // Enemy flag is dropped - go pick it up
            MoveTo(enemyFlag.transform.position);
        }
    }

    private void HandleControlPoint()
    {
        // Control Point-specific logic
        var controlPoint = ControlPoint.Instance;
        
        if (controlPoint.CurrentTeam != MyDetectable.TeamID)
        {
            // We don't control the point - contest it
            MoveTo(controlPoint.transform.position);
        }
        
        // Attack enemies while near the point
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            var target = enemies[0];
            FaceTarget(target.Position);
            ThrowBallAt(target);
        }
    }

    // Event handlers
    private void OnFlagPickedUp(Team team)
    {
        Debug.Log($"Flag picked up by {team}!");
    }

    private void OnFlagDropped(Team team)
    {
        Debug.Log($"Flag dropped by {team}!");
    }

    private void OnPointChanged(CPState newState)
    {
        Debug.Log($"Control point changed to {newState}");
    }
}
```

## Step 4: Add State Machine Logic (Optional)

For more complex AIs, you can use the state machine pattern like the ExampleAI class. This is useful for AIs that need different behaviors in different situations.

### Using the ExampleAI Base Class

```csharp
using AIGame.Examples;

namespace AIGame.Student
{
    public class MyStateMachineAI : ExampleAI
    {
        protected override void StartAI()
        {
            // Create states
            Idle idle = new Idle(this);
            MoveToObjective moveToObjective = new MoveToObjective(this);
            Combat combat = new Combat(this);

            // Set up event listeners
            moveToObjective.DestinationReached += () => SetCondition(AICondition.Idle);
            combat.NoMoreEnemies += () => SetCondition(AICondition.MoveToObjective);
            Respawned += () => SetCondition(AICondition.MoveToObjective);

            // Define state transitions
            AddTransition(idle, AICondition.MoveToObjective, moveToObjective);
            AddTransition(idle, AICondition.SeesEnemy, combat);
            AddTransition(moveToObjective, AICondition.Idle, idle);
            AddTransition(moveToObjective, AICondition.SeesEnemy, combat);
            AddTransition(combat, AICondition.MoveToObjective, moveToObjective);

            // Start in movement state
            ChangeState(moveToObjective);
        }

        protected override void ConfigureStats()
        {
            AllocateStat(StatType.Speed, 7);
            AllocateStat(StatType.VisionRange, 6);
            AllocateStat(StatType.ProjectileRange, 4);
            AllocateStat(StatType.ReloadSpeed, 2);
            AllocateStat(StatType.DodgeCooldown, 1);
        }

        // You can override ExecuteAI to add condition checking
        protected override void ExecuteAI()
        {
            // Check for enemies and set conditions
            var enemies = GetVisibleEnemiesSnapshot();
            if (enemies.Count > 0)
            {
                SetCondition(AICondition.SeesEnemy);
            }

            // Let the state machine handle the rest
            base.ExecuteAI();
        }
    }
}
```

## Step 5: Create Custom States (Advanced)

You can create your own custom states by inheriting from `ExampleAIState`:

```csharp
using AIGame.Examples;
using UnityEngine;

namespace AIGame.Student
{
    /// <summary>
    /// Custom state that patrols around a specific area.
    /// </summary>
    public class PatrolArea : ExampleAIState
    {
        private Vector3 centerPoint;
        private float patrolRadius;
        private Vector3 currentTarget;
        private bool hasTarget = false;

        public PatrolArea(ExampleAI parent, Vector3 center, float radius) 
            : base(parent, "Patrol Area")
        {
            centerPoint = center;
            patrolRadius = radius;
        }

        public override void Enter()
        {
            // Set a new random patrol target
            SetNewPatrolTarget();
            base.Enter();
        }

        public override void Execute()
        {
            if (!hasTarget || HasReachedTarget())
            {
                SetNewPatrolTarget();
            }

            base.Execute();
        }

        private void SetNewPatrolTarget()
        {
            Vector2 randomOffset = Random.insideUnitCircle * patrolRadius;
            currentTarget = centerPoint + new Vector3(randomOffset.x, 0, randomOffset.y);
            parent.MoveTo(currentTarget);
            hasTarget = true;
        }

        private bool HasReachedTarget()
        {
            return Vector3.Distance(parent.transform.position, currentTarget) < 2f;
        }
    }

    /// <summary>
    /// Custom state for defending a specific position.
    /// </summary>
    public class DefendPosition : ExampleAIState
    {
        private Vector3 defendPoint;
        private float defendRadius;

        public DefendPosition(ExampleAI parent, Vector3 position, float radius) 
            : base(parent, "Defend Position")
        {
            defendPoint = position;
            defendRadius = radius;
        }

        public override void Execute()
        {
            // Stay within defend radius
            float distance = Vector3.Distance(parent.transform.position, defendPoint);
            if (distance > defendRadius)
            {
                parent.MoveTo(defendPoint);
            }

            // Attack any visible enemies
            var enemies = parent.GetVisibleEnemiesSnapshot();
            if (enemies.Count > 0)
            {
                var closest = enemies[0];
                float minDist = Vector3.Distance(parent.transform.position, closest.Position);
                
                foreach (var enemy in enemies)
                {
                    float dist = Vector3.Distance(parent.transform.position, enemy.Position);
                    if (dist < minDist)
                    {
                        closest = enemy;
                        minDist = dist;
                    }
                }

                parent.FaceTarget(closest.Position);
                parent.ThrowBallAt(closest);
            }

            base.Execute();
        }
    }
}
```

## Testing Your AI

### 1. Create Factory Asset
- Right-click in Project window
- Create > Factories > [YourFactoryName]
- Set the Factory Name field

### 2. Test in Game
- Add your factory to the game's factory list
- Start a match and observe your AI's behavior
- Use `Debug.Log()` statements to debug your logic

### 3. Common Debugging Tips

```csharp
protected override void ExecuteAI()
{
    // Debug current state
    Debug.Log($"AI {name}: Health={Health}, IsAlive={IsAlive}");
    
    // Debug vision
    var enemies = GetVisibleEnemiesSnapshot();
    Debug.Log($"AI {name}: Can see {enemies.Count} enemies");
    
    // Debug movement
    if (NavMeshAgent.hasPath)
    {
        Debug.Log($"AI {name}: Moving to {NavMeshAgent.destination}");
    }
    
    // Debug target
    if (TryGetTarget(out var target))
    {
        Debug.Log($"AI {name}: Targeting enemy at {target.Position}");
    }
}
```

## Common Patterns and Examples

### Pattern 1: Role-Based Team Composition

Create different AI behaviors for different roles:

```csharp
[CreateAssetMenu(menuName = "Factories/TeamRoleFactory")]
public class TeamRoleFactory : AgentFactory
{
    protected override BaseAI[] CreateAgents(GameObject agentPrefab)
    {
        var agents = new BaseAI[GameManager.Instance.AgentsPerTeam];

        for (int i = 0; i < agents.Length; i++)
        {
            GameObject agent = GameObject.Instantiate(agentPrefab);
            
            // Assign roles based on index
            switch (i % 3)
            {
                case 0: // Attacker
                    agents[i] = agent.AddComponent<AttackerAI>();
                    break;
                case 1: // Defender
                    agents[i] = agent.AddComponent<DefenderAI>();
                    break;
                case 2: // Support
                    agents[i] = agent.AddComponent<SupportAI>();
                    break;
            }
        }

        return agents;
    }
}
```

### Pattern 2: Adaptive AI Based on Game State

```csharp
protected override void ExecuteAI()
{
    if (GameManager.Instance.CurrentMode == GameMode.CaptureTheFlag)
    {
        HandleCTFStrategy();
    }
    else if (GameManager.Instance.CurrentMode == GameMode.ControlPoint)
    {
        HandleControlPointStrategy();
    }
}

private void HandleCTFStrategy()
{
    Flag myFlag = (MyDetectable.TeamID == Team.Red) 
        ? CaptureTheFlag.Instance.RedFlag 
        : CaptureTheFlag.Instance.BlueFlag;
    
    Flag enemyFlag = (MyDetectable.TeamID == Team.Red) 
        ? CaptureTheFlag.Instance.BlueFlag 
        : CaptureTheFlag.Instance.RedFlag;

    // Strategy: If our flag is taken, defend. Otherwise, attack.
    if (myFlag.PickedUp)
    {
        // Our flag is taken - chase the carrier
        if (myFlag.FlagCarrier != null)
        {
            MoveTo(myFlag.FlagCarrier.transform.position);
        }
    }
    else
    {
        // Our flag is safe - go for enemy flag
        MoveTo(enemyFlag.transform.position);
    }
}
```

### Pattern 3: Coordinated Team Behavior

```csharp
public class CoordinatedAI : BaseAI
{
    private static List<CoordinatedAI> teamMembers = new List<CoordinatedAI>();
    private static Vector3 rallyPoint;
    
    protected override void StartAI()
    {
        teamMembers.Add(this);
        
        // Set rally point to objective
        if (GameManager.Instance.Objective != null)
        {
            rallyPoint = GameManager.Instance.Objective.transform.position;
        }
    }

    protected override void ExecuteAI()
    {
        // Coordinate with team members
        Vector3 averageTeamPosition = CalculateAverageTeamPosition();
        
        // Stay within reasonable distance of team
        float distanceFromTeam = Vector3.Distance(transform.position, averageTeamPosition);
        if (distanceFromTeam > 15f)
        {
            MoveTo(averageTeamPosition);
        }
        else
        {
            MoveTo(rallyPoint);
        }

        // Standard combat behavior
        HandleCombat();
    }

    private Vector3 CalculateAverageTeamPosition()
    {
        Vector3 sum = Vector3.zero;
        int count = 0;
        
        foreach (var member in teamMembers)
        {
            if (member != null && member.IsAlive && member.MyDetectable.TeamID == MyDetectable.TeamID)
            {
                sum += member.transform.position;
                count++;
            }
        }
        
        return count > 0 ? sum / count : transform.position;
    }

    private void HandleCombat()
    {
        var enemies = GetVisibleEnemiesSnapshot();
        if (enemies.Count > 0)
        {
            var target = enemies[0];
            FaceTarget(target.Position);
            ThrowBallAt(target);
        }
    }

    protected override void ConfigureStats()
    {
        AllocateStat(StatType.Speed, 5);
        AllocateStat(StatType.VisionRange, 7);
        AllocateStat(StatType.ProjectileRange, 5);
        AllocateStat(StatType.ReloadSpeed, 2);
        AllocateStat(StatType.DodgeCooldown, 1);
    }

    private void OnDestroy()
    {
        teamMembers.Remove(this);
    }
}
```

## Key Tips for Success

1. **Start Simple**: Begin with a basic AI that can move and attack, then add complexity.

2. **Use Debug.Log**: Add logging to understand what your AI is thinking and doing.

3. **Test Incrementally**: Test each new feature before adding the next one.

4. **Balance Your Stats**: Remember you only have 20 points total - choose wisely based on your strategy.

5. **Consider Game Modes**: Design your AI to handle both Capture the Flag and Control Point modes.

6. **Use Events**: Subscribe to game events to react to important changes.

7. **Handle Edge Cases**: Always check if objects exist before using them (null checks).

8. **Think About Team Play**: Consider how your AI will work with teammates.

Remember: The best AI is one that can adapt to different situations and work effectively as part of a team. Start with the basics and gradually add more sophisticated behaviors as you learn the system!