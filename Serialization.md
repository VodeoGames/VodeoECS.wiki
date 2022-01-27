If you haven't already, check out [[Using the ECS Framework]] before reading this!

# Serialization

The Vodeo ECS framework features a complete serialization system capable of implementing the saving and loading of exact game states, automatically supporting new data types defined by the user of the framework.

To use it, an `ECS_Serializer` object must first be created:

```csharp

    //Initialization
    public void Awake ( )
    {
        //Create World
        world = new World( );

        //Create our Systems
        new LevelGeneratorSystem( world );
        new MeshRenderSystem( world );
        new AgentSystem( world );
        new PathFindingSystem( world );
        new PhysicsSystem( world );
        new SpawnerSystem( world );
        new FlyingSystem( world );
        new PlayerSystem( world );
        new AISystem( world );
        objectRenderer = new ObjectRenderSystem( world );

        //Our serializer to save/load the world
        serializer = new ECS_Serializer( world );
    }
```

Then, after all Systems have completed their updates, SerializeWorld() and DeserializeWorld() can be called to save and load the game state

```csharp
    private void LateUpdate ( )
    {
        world.Systems.CompleteUpdate( );

        if ( Input.GetKeyDown( KeyCode.Alpha5 ) )
        {
            string saveDirectory = Application.persistentDataPath + "/Saves/";
            Directory.CreateDirectory( saveDirectory );
            string path = saveDirectory + saveName + ".json";
            StreamWriter writer = new StreamWriter( path, false );
            writer.WriteLine( serializer.SerializeWorld( ) );
            Debug.Log( "State saved to " + path );
            writer.Dispose( );
        }
        else if ( Input.GetKeyDown( KeyCode.Alpha9 ) )
        {
            string saveDirectory = Application.persistentDataPath + "/Saves/";
            string path = saveDirectory + saveName + ".json";
            StreamReader reader = new StreamReader( path, false );
            serializer.DeserializeWorld( reader.ReadToEnd( ) );
            Debug.Log( "State loaded from " + path );
            reader.Dispose( );
        }
    }
```

It's as simple as this! Note that this assumes that all your game data is stored in Components and Schedule Queues. Any other data will not be automatically serialized and deserialized along with the rest. 

Note also that depending on what processes they implement some Systems might want to listen to the `WorldLoadedEvent` to perform specific tasks on world load (for example, the mesh renderer system updating static meshes).