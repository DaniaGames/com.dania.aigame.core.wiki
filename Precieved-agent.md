## Position
The agent's world position this snapshot
```csharp 
public readonly Vector3 Position;
```
### Usage

```csharp 
Vector3 tgtPos = target.Position;
```
## Id
A unique agent identifier

```csharp 
public readonly int Id;
```
### Usage
```csharp 
if (enemy.Id == id)
{
    CurrentTarget = enemies[i];
    return;
}
```