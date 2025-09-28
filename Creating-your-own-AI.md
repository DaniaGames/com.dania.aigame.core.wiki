# How to create your own AI

## Creating the script 

The first thing you need to do is to create an AI Script. Luckily we have a template, that makes our life a bit easier. To do so you need to Right click in your asset folder -> Create --> AIGame -> AI Agent. This will create a script that inherits from the abstract class BaseAI and implements the nessacery abstract methods. It also includes the AIGame.Core and  UnityEngine namespaces. You will get a couple of erros in the console, but that's because you havent set a namespace yet. To Learn more about the base AI classe please see the [BaseAI](https://github.com/DaniaGames/com.dania.aigame.core/wiki/BaseAI). 

_**Important:** Remember to your a **unique namespace.**_

The template will look like this after the namespace has been set
```csharp 
using UnityEngine;
using UnityEngine.AI;
using AIGame.Core;

namespace Pacifist.AI
{
    /// <summary>
    /// PacifistAI AI implementation.
    /// TODO: Describe your AI strategy here.
    /// </summary>
    public class PacifistAI : BaseAI
    {
        /// <summary>
        /// Configure the agent's stats (speed, health, etc.).
        /// </summary>
        protected override void ConfigureStats()
        {
            // TODO: Configure your agent's stats
        }

        /// <summary>
        /// Called once when the agent starts.
        /// Use this for initialization.
        /// </summary>
        protected override void StartAI()
        {
            // TODO: Initialize your AI here
        }

        /// <summary>
        /// Called every frame to make decisions.
        /// Implement your AI logic here.
        /// </summary>
        protected override void ExecuteAI()
        {
            // TODO: Implement your AI decision-making logic here
        }
    }
}
```
## Setting the stats
When you create an AI you have to give it some stats, if you forget to set the stats, it will run with default values, and be very weak. You can spend a maximum of 20 statpoints per agent. These are the stats that you can configure. To learn more about stats see [BaseAI](https://github.com/DaniaGames/com.dania.aigame.core/wiki/BaseAI)

### Supported Stat Types
| StatType         | Effect (from implementation)                                                                 | Notes |
|------------------|-----------------------------------------------------------------------------------------------|-------|
| `Speed`          | Increases the agent's movement speed | Movement cap enforced at 10 points. 1 point = 1 m/s|
| `VisionRange`    | Increases the agent's range of vision | Makes the vision longer, 1 point = 10 meters|
| `ProjectileRange`| Increases the distance that the agent can throw a ball | Longer throw/attack reach, 1 point = 10 meters |
| `ReloadSpeed`    | Increases the agent's reload speed | The time between throws is reduced, 1 point = 0.1 sec reduction |
| `DodgeCooldown`  | Reduce the agent's dodge cooldown | Lowers the cooldown by 1 second for each point, capped at 5 second (5 points) |

We are going to be making a pacifist agent, that doesn't attack anything. It only walks randomly around. Therefore we will only be spending our statpoints on speed. We need to call AllocateStat to give the agent some statpoints. This is done inside ConfigureStats. It is not possible to allocate too many statpoints, the system in BaseAI will not allow it. The whole allocation will fail and you will end up with a weak agent if you try to allocate too many points.
```csharp 
protected override void ConfigureStats()
{
    AllocateStat(StatType.Speed, 20);
}

```
## Wandering

The agent needs to pick a random location and walk to it, when it reaches the location it needs to pick another one. To do this, we need to create a method for picking a Random destination.

First we need to add these two field variables. They can be adjusted as you see fit.

```csharp 
/// <summary>
/// How many times will we try to find a  random location before we give up
/// </summary>
private int maxAttempts = 30;

/// <summary>
/// The radius we will wander
/// </summary>
private float wanderRadius = 200f;
```
You also have to include this namespace in the top of your file to be able to use the code from Unity's NavMesh system.

```csharp 
using UnityEngine.AI;
```

Then we need to add the helper method for picking a random destination

```csharp 
/// <summary>
/// Picks a random destination that the AI can walk to using NavMesh.
/// </summary>
/// <returns>A random walkable position, or the current position if no valid destination found</returns>
private Vector3 PickRandomDestination()
{
    Vector3 currentPosition = transform.position;

    for (int attempt = 0; attempt < maxAttempts; attempt++)
    {
        // Generate a random direction
        Vector3 randomDirection = Random.insideUnitSphere * wanderRadius;
        randomDirection += currentPosition;

        // Try to find a valid NavMesh position near the random point
        if (NavMesh.SamplePosition(randomDirection, out NavMeshHit hit, wanderRadius, NavMesh.AllAreas))
        {
            // Additional check: make sure we can actually path to this destination
            NavMeshPath path = new NavMeshPath();
            if (NavMesh.CalculatePath(currentPosition, hit.position, NavMesh.AllAreas, path))
            {
                if (path.status == NavMeshPathStatus.PathComplete)
                {
                    return hit.position;
                }
            }
        }
    }

    return currentPosition;
}
```
We need to add this field variable so that we have an arrival threshold.
```csharp 
/// <summary>
/// How far away from your destination we will accept as arrived
/// </summary>
private const float ARRIVAL_THRESHOLD = 0.5f;
```

We also need to know, if we have reached  our destination, so that we know when to find the next random point and walk towards it. We need to add another helper method to handle this.
```csharp 
/// <summary>
/// Checks if we have arrived at our destination
/// </summary>
/// <returns>true if we have arrived</returns>
private bool HasReachedDestination()
{

    if (NavMeshAgent.remainingDistance <= ARRIVAL_THRESHOLD)
    {
        return true;
    }
    else if (!NavMeshAgent.pathPending && !NavMeshAgent.hasPath && Vector3.Distance(transform.position, currentDestination) <= ARRIVAL_THRESHOLD)
    {
        return true;
    }

    return false;

}
```
We are almost ready to test out our agent. We need to add a field variable that keeps t rack of our current destination
```csharp 
/// <summary>
/// The current destination this agent is walking towards
/// </summary>
private Vector3 currentDestination;
```
Now we can set the destination in execute and move towards it, by using the MoveTo method from BaseAI.
```csharp 
protected override void ExecuteAI()
{
    if (HasReachedDestination())
    {
        currentDestination = PickRandomDestination();
        MoveTo(currentDestination);
    }
}
```
## Creating the factory

You need a factroy to be able to spawn your AI. To do this we are going to use another template from the AI Game menu. Right click in your asset folder -> Create --> AIGame -> Agent Factory. This  will create a class that inherits from AgentFactory and implements an abstract method for creating your AIAgents. Name the factory like this [YourAI]Factory, in this case we name it PacifistFactory. Remember to set the same namespace as your AI class and set the factory name in the ResisterFactory tag(This is the name we see in game).

```csharp 
using System;
using AIGame.Core;
using UnityEngine;

namespace Pacifist.AI
{
    /// <summary>
    /// Factory that spawns PacifistFactory agents.
    /// Creates a full team of agents using custom AI behaviour.
    /// </summary>
    [RegisterFactory("PACIFIST")]
    public class PacifistFactory : AgentFactory
    {
        /// <summary>
        /// Returns the agent types this factory wants to spawn.
        /// </summary>
        /// <returns>An array containing the AI types to spawn.</returns>
        protected override System.Type[] GetAgentTypes()
        {
            return new System.Type[] { typeof(PacifistAI) };
        }
    }
}

```
The CreateAgents methods needs to return an array of the agents you want to spawn. The team size is set when the game starts  it could be any integer number but in the tournement we will be using 5 agents per team.

*   - If team size is 6 and you return 3 types, you'll get: Type1, Type2, Type3, Type1, Type2, Type3
*   - If team size is 4 and you return 2 types, you'll get: Type1, Type2, Type1, Type2
*   - If team size is 3 and you return 5 types, you'll get: Type1, Type2, Type3 (cycles through first 3)

In this case we are just returning a single AI type, but there is nothing stopping you from returning multiple ai types to create hybrid teams. Returning multiple types could look like this
```csharp 
  protected override System.Type[] GetAgentTypes()
  {
      return new System.Type[] {
          typeof(ReactiveAI),
          typeof(FinitStateAI),
          typeof(ModelBasedAI)
      };
  }

```
If you run the game now, you shoud be able to see the Pacifist ai on the list of AI's in the drop down. Select it and spawn 1 ai on both teams to test it. Start the game and observe the ai running randomly around.

<img width="490" alt="image" src="https://github.com/user-attachments/assets/be30d5b3-9986-4e32-ad64-ff89b0a717b5" />
