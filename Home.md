Welcome to the UTW wiki!
Here is folder structure of UTW

```mermaid
graph LR 
    classDef default fill:#1d1d1d,stroke:#fafafa,color:#fafafa

    %%subgraph Legenda
    %%    L1[Folder]
    %%    L2[Placeholder folder name]
    %%end

    Root["Assets"]
    
    %% StreamingAssets
    Root --> StreamingAssets
    StreamingAssets --> Factions
    StreamingAssets --> Presets
    StreamingAssets --> Users

    %% _Art
    Root --> Art["_Art"]
    Art --> Material
    Material --> Generic
    Material --> Specific
    Art --> Models
    Models --> Environment1["Environment"]
    Models --> Tanks
    Art --> Prefabs
    Prefabs --> Environment2["Environment"]
    Prefabs --> PTS
    Prefabs --> Tank
    Art --> Sprite
    Art --> Tarrain
    Art --> Textures

    %% _Config
    Root --> Config["_Config"]

    %% _Core
    Root --> Core["_Core"]
    Core --> CorePrefabs["Prefabs"]
    CorePrefabs --> ThreeD["3D"]
    CorePrefabs --> Empty
    Core --> Render
    Core --> Scripts
    Scripts --> Editor
    Editor --> Roads
    Scripts --> Runtime
    Runtime --> Data
    Runtime --> Enum
    Runtime --> Factions2["Factions"]
    Runtime --> Garage
    Runtime --> Lobby
    Runtime --> Managers
    Runtime --> Map
    Runtime --> Parts
    Runtime --> PlayerControl
    Runtime --> Shard
    Runtime --> Utils

    %% _Dev
    Root --> Dev["_Dev"]
    Dev --> UserName["|your user name|"]
    UserName --> DevMess["|your dev mess|"]

    %% _Features
    Root --> Features["_Features"]
    Features --> Logger
    Logger --> LoggerPrefabs["Prefabs"]
    Logger --> Resources
    Resources --> ResourceSprites["Sprites"]
    Logger --> LoggerScripts["Scripts"]
    Logger --> LoggerSprites["Sprites"]
    Features --> Plugins
    Plugins --> ParrelSync1["ParrelSync"]
    ParrelSync1 --> ScriptableObjects

    %% _Scenes
    Root --> Scenes["_Scenes"]
    Scenes --> StillMess["|still mess|"]

    %% _ThirdParty
    Root --> ThirdParty["_ThirdParty"]
    ThirdParty --> FishNet
    ThirdParty --> ParrelSync2["ParrelSync"]
    ThirdParty --> PhysicsTankMaker["Physics Tank Maker"]
    ThirdParty --> TextMeshPro["TextMesh Pro"]

    classDef placeholder fill:#bada55,stroke:#1d1d1d,stroke-width:4px,color:#1d1d1d
    class StillMess,DevMess,UserName,L2 placeholder
```