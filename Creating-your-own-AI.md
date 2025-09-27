# How to create your own AI

## Creating the script 

The first thing you need to do, is to create a new script that inherits from BaseAI. BaseAI is located in the AIGame.Core namespace. Remember to implement the abstract methods. Also make sure to pick a unique name for your namespace. See the [BaseAI](https://github.com/DaniaGames/com.dania.aigame.core/wiki/BaseAI) section to learn how to use the specific methods.

_**Important:** Remember to your a **unique namespace.**_

```csharp 
using AIGame.Core;

namespace Awesome.AI
{
    public class MyAI : BaseAI
    {
        protected override void ConfigureStats()
        {

        }

        protected override void ExecuteAI()
        {

        }

        protected override void StartAI()
        {

        }

    }
}
```
## Creating the factory

You need a factroy to be able to spawn your AI. Create a new class that inherits from AgentFactory. Also make sure to add the CreateAssetMenu tag on top of the class, so that you can create the asset later. Place the factory in the same namespace. You have to return the exact number of agents that the game framework dictates. For the tournement we are going to ask for 5 agents. You do not have to return 5 of the same agent, you can return 5 different agents if you want to. As long as the method returns an array of agents that inherit from BaseAI everything is fine.

```csharp 
namespace Awesome.AI
{
    [CreateAssetMenu(menuName = "Factories/MyFactory")]
    class MyFactory : AgentFactory
    {
        protected override BaseAI[] CreateAgents(GameObject agentPrefab, int teamSize)
        {
            var created = new BaseAI[teamSize];

            for (int i = 0; i < created.Length; i++)
            {
                created[i] = GameObject.Instantiate(agentPrefab)
                                        .AddComponent<MyAI>();
            }

            return created;
        }
    }
}
```
## Creating the scriptable object
Save your script and jump into the Unity Editor. Click on the little + on the project folder and find the factory menu, then select the factory you just created.

<img width="413" height="696" alt="image" src="https://github.com/user-attachments/assets/63214798-9482-408c-b9f0-eed959cc7028" />

Place the new asset under Resources/Factories and name it Factory_TheNameOfYourAI. This will make the game load your AI when it starts.

<img width="194" height="116" alt="image" src="https://github.com/user-attachments/assets/a28d931b-72af-437f-b232-bffc47bd3527" />

Select the newly created asset and set a name in the inspector. This is the name that will be visible ingame when selecting which AI to spawn.

<img width="454" height="135" alt="image" src="https://github.com/user-attachments/assets/7c90e0f6-7a79-4da5-b8f3-3757b8640058" />

If you run the game, the AI should be visible on the list of AI's to spawn.

<img width="353" height="283" alt="image" src="https://github.com/user-attachments/assets/4e7ffba7-ddbc-4593-97a2-07b2fe424e4c" />

