# Architecture

- Engine: Unity LTS, 2D project
- Platform: Windows PC build, released on itch.io
- Input: mouse and keyboard only
- Destructible terrain: tiles (small destructible grid tiles)
- Missile flight and aim line: own trajectory maths with cast-based hit checks; the aim line and real flight share one function
- Target and terrain physics: all static; targets and terrain do not fall
- Level setup and data: one prefab per level, loaded into a shared game scene; missile count and star thresholds in a ScriptableObject
- How parts talk: a level manager with direct references and C# events; it owns missiles left, targets left, and win or lose
- Missile and pickup stats: ScriptableObject assets, read by the aim line and the flight
- Saving stars and progress: PlayerPrefs
- UI system: uGUI
- Folders: Assets/_Game/Scripts, Assets/_Game/Prefabs, Assets/_Game/Levels, Assets/_Game/Data, Assets/_Game/Art, Assets/_Game/Audio
