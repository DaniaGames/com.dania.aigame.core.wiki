## Description
An Immutable snapshot of an agent that can be safely cached and passed around without refering to the actual agent.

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
## API

### Fields

| Field      | Type      | Description                                                      |
|-----------:|-----------|------------------------------------------------------------------|
| `Id`       | `int`     | Unique agent identifier at runtime. Use as a stable lookup key. |
| `Position` | `Vector3` | Agent’s world-space position when the snapshot was taken.       |
| `Frame`    | `int`     | `Time.frameCount` at the moment of capture.                     |