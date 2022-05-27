# Using the ECS framework

If you haven't already, check out [[ECS Basics]] before reading this!

## Scene Setup

The ECS framework is capable of providing an almost complete alternative to Unity GameObjects. At the level of the Unity scene editor, therefore, not much typically happens. In order for the ECS framework to run, the scene must contain a single object with a "Main" MonoBehaviour script attached, which takes care of setting up the ECS framework and initializing Systems. Work with the ECS is then mostly done through C# classes and structs that are not MonoBehaviours.

One significant exception is anything to do with user input, which will typically be processed by a MonoBehaviour script (whether the Main script or a separrate one) and interact with ECS Systems through ECS Events. Another one is the Standard Object Render System, which uses Unity GameObjects dynamically-created at runtime in order to render 3D models. There is also a Standard Mesh Render System which renders meshes efficiently without making use of Unity GameObjects or the Unity Scene graph, but using the built-in Unity GameObject system can allow for animation support and other advanced features.

It is recommend that you load up the demonstration sample from the Vodeo ECS project package, as it provides a useful example of how to use the framework.

## The Main Script and ECS World

To start with, let’s take a look at how a typical "Main" MonoBehaviour game script is structured and how it initializes the ECS framework:

```csharp
public class Main : MonoBehaviour
{
    public World world;

    public void Awake ( )
    {
        world = new World( );

        new MeshRenderSystem( world );
        new PhysicsSystem( world );
    }

    void Start ()
    {
        world.InitializeSystems( );
    }

    void Update()
    {
        world.Systems.FrameUpdate( );
    }

    private void LateUpdate ( )
    {
        world.Systems.CompleteUpdate( );
    }

    public void OnDestroy ( )
    {
        world.Dispose( );
    }
}
```

The script needs a “World” object, which is the core of our ECS framework. In order to read from or write to the data stored by the ECS framework, you will need to access that World object.

The world object needs to be initialized and updated with the appropriate methods, on the associated MonoBehaviour calls.

Note that the Vodeo ECS API is documented through XML comments, so description of any core and standard classes or methods can be easily accessed if your editor supports it.


## Component Types

There are 3 main categories of Components in the Vodeo ECS framework:

* Data Components
* List Components
* Filter Components

### Data Components

Data Components are the most basic component type. They are structs for storing values. Each Entity can only have one Data Component of a given type.

### List Components

List Components are variable-length lists of Elements. These Elements are similar to Data Components, but a single List Component can store any number of them.

### Filter Components

Filter Components are similar to Data Components, except that they are used to classify and filter Entities according to their Filter Component values. Think of Filter Component values as representing “categories” an Entity can belong to and share with other Entities, as opposed to individual data specific to that Entity.

### Component Pools

ECS Components are stored in Pools of the appropriate type for the type of Component. Here are some examples of how to request pools from the World:

```csharp
// Request the pool for the StaticPositionComponent Data Components.
DataComponentPool<StaticPositionComponent> positionPool = world.GetDataComponentPool<StaticPositionComponent>();

// Request the pool for the RoadConnectionElement List Components.
ListComponentPool<RoadConnectionElement> connectionPool = world.GetListComponentPool<RoadConnectionElement>();

// Request the pool for the MaterialFilterFilter Components.
FilterComponentPool<MaterialFilter> materialPool = world.GetFilterComponentPool<MaterialFilter>();
```

In order to access components in the pools, we need to know the Entity the components are attached to. Here is a simple way of iterating through all Entities that have a given component attached to it:

```csharp
List<Entity> list = new List<Entity>();
foreach (Entity entity in pool.Entities)
{
    list.Add(entity);
}
```

This will work with all pool types. You can also iterate through the values of all components in a Filter or Data Component pool:

```csharp
foreach (var componentValue in pool.Values) { }
```

You can also test whether a pool has a component associated with a given Entity:

```csharp
If (pool.HasComponent(entity)) { }
```

To read the value of a Data Component associated with an entity, use:

```csharp
StaticPositionComponent component = positionPool[entity].Value;
```

This is slightly different for Filter Components, as the pool returns the value directly rather than an accessor:

```csharp
MaterialFilter filter = materialPool[entity];
```

For accessing Elements in a List Component, use the following:

```csharp
If (index < connectionPool[entity].Length)
{
    RoadConnectionElement element = connectionPool[entity].ReadElement(index);
}
```

Chances are that you’ll need to go further than simply reading data from the ECS framework. In the next section we’ll see how to start actually manipulating that data.

## Making your own Systems and Components

To get most things done with the ECS framework you don’t necessarily need to get into unmanaged code or to know how things work internally. Most goals can be achieved by API classes that efficiently abstract the details away, until more advanced control is needed.

Working with the ECS framework at this level means creating your own custom structs and classes for:

* Components
* Systems
* Events

It also means defining

* Entities
* Prototypes
* Archetypes

Let’s go back to the previously mentioned “Main” MonoBehaviour game script we use to set up the ECS framework. We create Systems in the “Awake” MonoBehaviour call, then initialize them on "Start":


```csharp
    public void Awake ( )
    {
        world = new World( );

        new MeshRenderSystem( world );
        new PhysicsSystem( world );
    }

    void Start ()
    {
        world.InitializeSystems( );
    }
```

Here’s what we’re doing here:

* First we create a new World object. Under normal circumstances there should only ever be one World object in existence.
* Then we create our various ECS Systems, and pass the World to them. In most cases we don’t need to store System references in a variable because the Systems register themselves with the World on creation, and the World takes care of updating them.
* Finally, on Start() we call InitializeSystems() on the World object. This must be called after all Systems have been constructed, and will finalize the World’s initialization by setting up the Archetypes defined by the Systems, loading Prototypes from the json files, and letting all Systems update themselves based on this information.

Although much of the heavy lifting is being done by the World class here, it’s important that Systems be properly defined for all this to work correctly. We’ll see how to create new Systems soon.

Note what the OnDestroy() MonoBehaviour call does:

```csharp
    public void OnDestroy ( )
    {
        world.Dispose( );
    }
```

The Dispose() method is something that we need to remember to call because, in order to support Burst-compiled jobs, the ECS Framework makes use of “native” (unmanaged) memory. If we don’t properly free it after we’re done using it, **we can get memory leaks**! (Thankfully the Unity editor can catch them and give you errors.) Systems need to have their own Dispose() method, which is called by the World when it is disposed itself.

## Systems

To create your own System class, you must inherit from one of the abstract System classes and implement specific methods depending on which one you choose. There are 3 such classes, representing different kinds of systems:

* FrameSystemECS
* ScheduledSystemECS
* PassiveSystemECS

All Systems must implement the following methods:

```csharp
public abstract void Initialize ( );
public abstract void ProcessEvents ( );
public abstract void Dispose ( );
```

### FrameSystemECS

These systems update every time a frame needs to be rendered. Mostly intended for systems that have to do with rendering.

All FrameSystems must implement the following methods:


```csharp
public abstract void UpdateFrame ( float t );
public abstract void CompleteUpdate ( );
```

### ScheduledSystemECS

These systems schedule updates at specific and arbitrary times, and when a frame needs to be rendered they make sure that they are fully up to date and that all updates up to the current time have been processed. Useful for systems that have to do with continuous simulation.

All ScheduledSystems must implement the following method:

```csharp
public abstract void UpdateEntity ( Entity entity, float time );
```

### PassiveSystemECS

These systems do not update automatically, but can still process events.

### Defining a System

Let’s take a look at a System class and its constructor:

```csharp
public class PathFindingSystem : ScheduledSystemECS
{
    private int pathBufferSize;

    //Component Pools used by this System
    private DataComponentPool<TrajectoryComponent> trajectories;
    private DataComponentPool<RotationComponent> rotations;
    private DataComponentPool<RoadComponent> roads;
    private DataComponentPool<StaticPositionComponent> positions;
    private DataComponentPool<PathComponent> paths;
    private ListComponentPool<RoadConnectionElement> connectionLists;
    private ListComponentPool<PathNodeElement> pathLists;

    //Event Emitter used by this System
    private EventEmitter<PathCompleteEvent> pathCompleteEvents;

    //Constructor calls the base ScheduledSystem constructor, defining the name of the associated ScheduleQueue
    public PathFindingSystem ( World world, int pathBufferSize = 64 ) : base( world, "PathFinding" )
    {
        this.trajectories = world.GetDataComponentPool<TrajectoryComponent>( );
        this.rotations = world.GetDataComponentPool<RotationComponent>( );
        this.roads = world.GetDataComponentPool<RoadComponent>( );
        this.positions = world.GetDataComponentPool<StaticPositionComponent>( );
        this.paths = world.GetDataComponentPool<PathComponent>( );
        this.pathLists = world.GetListComponentPool<PathNodeElement>( );
        this.connectionLists = world.GetListComponentPool<RoadConnectionElement>( );

        this.pathCompleteEvents = world.Events.GetEmitter<PathCompleteEvent>( this );

        this.pathBufferSize = pathBufferSize;
    }
}
```

Notice that our constructor calls the base ScheduledSystemECS constructor, defining "PathFinding" as the name of the associated Schedule Queue. This is so other systems can request the Schedule Queue and schedule updates to this system. More on this later.

Typically a system starts by requesting and storing the resources it needs from the World. In this example, the System is requesting various Component Pools and an Event Pool that are necessary for its work. If the pools do not already exist, the World will create them on request, otherwise they will be shared with other Systems making use of them.

Notice also that the EventEmitter is requested from the Event Manager (world.Events), which is itself requested from the World class. The World automatically takes care of creating managers such as the Event Manager.

Another important thing that Systems can do on construction is define the Archetypes they will use if any. Those will be useful for making filtered Queries of Entities (we'll explain this later on). Here’s an example of defining an Archetype:

```csharp
    public PlayerSystem ( World world ) : base( world ) 
    {
        this.world = world;

        this.playerPool = world.GetFilterComponentPool<PlayerFilter>( );
        this.flyerPool = world.GetDataComponentPool<FlyingComponent>( );

        this.playerFlyer = world.DefineArchetype( flyerPool, playerPool );
    }
```

As you can see, archetypes are defined by calling the World’s DefineArchetype method, and passing the Component Pools of each Component type the Archetype should include (in this case, PlayerFilter and FlyingComponent).

There are some steps to creating a System that must be performed after all Systems have been constructed, because they might depend on other Systems being constructed. This is what the Initialize method is for:

```csharp
public class AgentSystem : ScheduledSystemECS
{    public override void Initialize ( )
    {
        pathfindingQueue = world.ScheduleQueues.GetQueue( "PathFinding", this );
        agentPrototype = world.Prototypes.GetPrototype( "Agent" );
    }
}
```

What the AgentSystem does in this case is request another ScheduledSystemECS’s Schedule Queue by name (“PathFinding”) and request a Prototype by name (“Agent”). Prototypes are loaded from json files, and the reason these calls must be made in the Initialize function after all Systems have been constructed, is that they require the Component Pools associated with the Prototype, as well as the ScheduledSystemECS with the Queue we are requesting, to have been defined already.

We’ll see more on using Prototypes, Events, Schedule Queues, and Archetypes Later. But for now let’s look at how to define your own Component Types.

## Defining Component Types

Here are examples of how to define Data Component types:

```csharp
public struct FlyingComponent : IDataComponent
{
    public float pitchAxis;
    public float yawAxis;
    public float rollAxis;
    public float throttle;

    public float maxSpeed;
    public float turnspeed;
    public float acceleration;

    public float velocity;
}
```

```csharp
public struct RoadConnectionElement : IElementComponent
{
    public Entity road;
}
```

```csharp
public struct MaterialFilter : IFilterComponent<MaterialFilter>
{
    public RegistryIndex<Material> material;
    public bool Equals ( MaterialFilter other )
    {
        return ( this.material == other.material );
    }
    public override int GetHashCode ( ) { return ( material ).GetHashCode( ); }
}
```

Components are structs that must inherit from IFilterComponent, IDataComponent, or IElementComponent, based on the type of Component. 
**In the case of Filter Components they must also implement the Equals and GetHashCode methods**, otherwise performance will suffer.

### Unmanaged Math Types

One important constraint on Components is that they must be “blittable” - this means that they can only use base value types or other blittable structs. Unity provides a number of types for this purpose, such as the “float3” type shown above. The reason we have to adhere to this restriction is for our ECS components to be compatible with Burst-compiled jobs, should Systems make use of them.

The usual standard types such as Vector3 are not value types and therefore are also unavailable in unmanaged code.

Unity.Mathematics provides some types you can use instead such as int3 or float4 etc.

These types also take advantage of SIMD acceleration in Burst jobs!

### Data Components

Data Components are individually accessed through a “Data Accessor”. We’ve already seen some basic ways of reading Component Data - here’s how you can write to Components:

```csharp
DataAccessor<PathComponent> path = paths[pathEntity];
path.Write( component );
```

### Elements and List Components

ListComponents are lists of a variable number of elements instead of a single struct.

Here is an example of how elements can be appended to a ListComponent:

```csharp
roadConnectionLists[node].AppendElement( new RoadConnectionElement( ) { road = roadEntity } );
```

And here is how to write to an element:

```csharp
mapObjects[entity].WriteElement( i, new MapObjectElement( ) );
```

### Filter Components

The third type of component are "FilterComponents", which hold data that is shared across Entities. They work more like “categories” or “tags” than individual data, and are most useful for iterating over specific subsets of archetypes in an optimized way, according to how they are "filtered".

Here’s how to set an Entity’s Filter Component in a pool:

```csharp
materials.SetFilter( agent, material );
```

### Naming convention

To keep things from becoming too confusing, it is suggested that all Data Component type namess end with “Component”, all Filter Components with "Filter", and all Elements with “Element”. Events should also end with “Event”, and Systems with “System”.

## Defining and Using Events

The most common way that Systems communicate with each other in the ECS framework should be simply through the data that is stored in Components they access. However when more direct interaction is needed between Systems, the main way to achieve this is through Events.

Here is how a new Event type can be defined:

```csharp
public struct PathCompleteEvent : IEventECS
{
    public Entity entity;
    public float time;
}
```

Then, using an Event Emitter (requested from the world's event manager in the System’s constructor for example) events can be created in this way:

```csharp
pathCompleteEmitter = world.Events.GetEmitter<PathCompleteEvent>( this );
```

```csharp
pathCompleteEmitter.CreateEvent( new PathCompleteEvent( ) { entity = agent, time = newdeadline } );
```

All types of Systems must implement a “ProcessEvents” method (even if it’s empty). This is where the System should process the events from the Event Listeners it’s interested in, if any. Here’s an example:

```csharp
pathCompleteListener = world.Events.GetListener<PathCompleteEvent>( this );
```

```csharp
    public override void ProcessEvents ( )
    {
        foreach ( PathCompleteEvent e in this.pathCompleteListener )
        {
            this.ScheduleQueue.Schedule( e.entity, e.time );
        }
    }
```

A common response to an Event is for the System to Schedule an update on its own ScheduleQueue, as above.

The Event Pools are regularly cleared so that for each System any single event will only be available once per call to ProcessEvents. The next time ProcessEvents is called, entirely new events will be in the pool (if any).

## Input Processing and interaction with MonoBehaviour scripts

Because input processing in Unity is typically reliant on the MonoBehaviour functionality, the simplest way for ECS Systems to receive input is through Events created by a MonoBehaviour script. Here's an example of how this can be achieved:

```csharp
public class PlayerInputs : MonoBehaviour
{
    private EventEmitter<InputEvent> inputEmitter;

    // Start is called before the first frame update
    void Start()
    {
        this.inputEmitter = this.GetComponent<Main>( ).world.Events.GetEmitter<InputEvent>( null );
    }

    // Update is called once per frame
    void Update ( ) 
    {
        InputEvent e = new InputEvent( );
        e.yawAxis = Mathf.Clamp( Input.GetAxis( "Mouse X" ), -0.5f, 0.5f ) * 2.0f;
        e.pitchAxis = Mathf.Clamp( Input.GetAxis( "Mouse Y" ), -0.5f, 0.5f ) * 2.0f;
        e.rollAxis = ( Input.GetKey( KeyCode.A ) ? 1 : 0 ) - ( Input.GetKey( KeyCode.D ) ? 1 : 0 );
        e.throttle = ( Input.GetKey( KeyCode.W ) ? 1 : 0 ) - ( Input.GetKey( KeyCode.S ) ? 1 : 0 );

        inputEmitter.CreateEvent( e );
    }
}

```

Similarly, MonoBehaviour scripts can also listen to events that are emitted by ECS Systems, allowing for two-way interactions. This can be useful for example if your project relies on built-in Unity functionality that is only available when using GameObjects, or if you use the ECS framework for simulation but MonoBehaviour scripts for UI, etc.


## Using Prototypes

### Defining Prototypes

Prototypes are defined through *.json files stored in your project's "Assets\StreamingAssets\Prototypes" folder. Each component in the Prototype is defined in a separate entry in the json file. Fields that are omitted will default to being zeroed out.

Here's an example of a json Prototype definition:

```json
{
    "TrajectoryComponent": {},
    "RotationComponent": {
        "quaternion": {
            "x": 1.0,
            "y": 0.0,
            "z": 0.0,
            "w": 0.0
        }
    },
    "ObjectRendererComponent": {
        "objectType": "Capsule"
    },
    "RenderLayerFilter": {},
    "FlyingComponent": {
        "pitchAxis": 0.0,
        "yawAxis": 0.0,
        "rollAxis": 0.0,
        "throttle": 0.0,
        "maxSpeed": 200.0,
        "turnspeed": 300.0,
        "acceleration":  120.0,
        "velocity": 0.0
    }
}
```

Prototype definitions can inherit from each other. For example, the above file is named "Capsule.json", so the following Prototype definition will inherit its components, in addition to adding a new "AIFilter" component:

```json
{
    "ParentPrototype": "Capsule",
    "AIFilter": {}
}
```

The Vodeo ECS framework automatically generates json Component format references on startup, to make it easier to correctly define Components in Prototype definitions. These are stored in the "Assets\StreamingAssets\ComponentFormats" folder. For example here is the auto-generated reference for the "TrajectoryComponent" Component type:


```json
{
  "start": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0,
    "w": 0.0
  },
  "end": {
    "x": 0.0,
    "y": 0.0,
    "z": 0.0,
    "w": 0.0
  }
}
```

### Instantiating Prototypes

Here’s an example of how the InstantiatePrototype method is used to create an instance Entity based on a given Prototype.

```csharp
            Entity agent = world.InstantiatePrototype( agentPrototype );

            travelStates.WriteInstantiated( new TravelStateComponent( ) { returning = 0, home = home } );
```

We can also see the use of the WriteInstantiated, SetInstantiatedFilter and AppendElementToInstantiatedList methods to write directly to the components of the latest instantiated Entity.

```csharp
mapFilters.SetInstantiatedFilter( new MapFilter( ) { map = entity } );
```

```csharp
pathLists.AppendElementToInstantiatedList( new PathNodeElement( ) { node = startNode } );
```

This is simply a slightly more efficient way of writing to the components of an instantiated Entity than the usual way of writing to an Entity's components. (It is more error-prone though, so when using it watch out and make sure the last instantiated Entity is the one you expect!)

## Using Schedule Queues

The main use for Schedule Queues is for Scheduled Systems to Schedule their own future updates. All Scheduled Systems can use their own Schedule Queue like so:

```csharp
this.ScheduleQueue.Schedule( entity, time );
```

This will ensure that a call to `UpdateEntity( Entity entity, float time )` will be made on this Scheduled System, at the specified time and with the given Entity as parameter.

Normally Systems can communicate with each other through Events without knowing about each other, and only knowing about the events themselves. This keeps everything modular and encapsulated, as multiple Systems can listen to or create the same types of events. However sometimes you might want a System to directly Schedule an update on another, specific ScheduledSystem’s ScheduleQueue. 

We’ve already seen above how a Scheduled System’s Queue can be requested from outside that system, and updates can be Scheduled onto it:

```csharp
pathfindingQueue = world.ScheduleQueues.GetQueue( "PathFinding", this );
```

```csharp
pathfindingQueue.Schedule( agent, time );
```

This will ensure that the Scheduled System with the Queue named "PathFinding" will receive an update at the specified time and on the specified Entity.

Note that when calling `GetQueue()` a reference to the calling System is passed. This is to ensure that Systems are updated in dependency order.

## Using Archetypes and Queries

The main use of defining Archetypes is so filtered Queries can be made over them. Here’s how it’s done:

```csharp
Query staticQuery = this.world.MakeQuery( staticRenderableArchetype, layerFilter );
IEnumerator<DataAccessor<StaticPositionComponent>> positionComponents = positions.Matching( staticQuery ).GetEnumerator( );
IEnumerator<DataAccessor<RotationComponent>> rotationComponentsStatic = rotations.Matching( staticQuery ).GetEnumerator( );
foreach ( Entity entity in renderers.MatchingEntities( staticQuery ) )
{
    positionComponents.MoveNext( );
    rotationComponentsStatic.MoveNext( );
    StaticPositionComponent position = positionComponents.Current.Value;
    RotationComponent rotation = rotationComponentsStatic.Current.Value;

    GameObject o = GetObject( entity, StaticTransformArrays[layerFilter.layer], StaticEntityArrays[layerFilter.layer], StaticIndices[layerFilter.layer] );
    o.transform.localPosition = new Vector3( position.position.x, position.position.y, position.position.z );
    o.transform.localRotation = new Quaternion( rotation.quaternion.x, rotation.quaternion.y, rotation.quaternion.z, rotation.quaternion.w );
}
```

Calls to MakeQuery must receive an Archetype as argument, as well as any number of Filter Components (as long as those Filter types are included in the Archetype). The resulting Query will include any Entity that matches the Archetype and Filter values.

When iterating over the results of a Query, it’s guaranteed that the components of any pool that is included in the Archetype are in the same order. This is a useful property of Archetypes! We take advantage of it in the example above by creating two `IEnumerator<DataAccessor<T>>`.

The results of Queries are iterated over using `Matching(query)`, `MatchingValues(query)`, and `MatchingEntities(query)` Here is another example of a query in action:

```csharp
    public override void ProcessEvents ( ) 
    {
        foreach (InputEvent e in listener)
        {
            PlayerFilter filter = new PlayerFilter( );
            Query query = world.MakeQuery( playerFlyer, filter );

            foreach ( DataAccessor<FlyingComponent> accessor in flyerPool.Matching(query))
            {
                FlyingComponent component = accessor.Value;
                component.pitchAxis = e.pitchAxis;
                component.rollAxis = e.rollAxis;
                component.yawAxis = e.yawAxis;
                component.throttle = e.throttle;
                accessor.Write(component);
            }
        }
    }
```

## Named Registries and Registry Indices

Sometimes, there are situations where you might want Systems to work with arbitrary C# types which cannot be reduced to simple blittable types suitable for Component representations, but you still want Components associated with individual Entities to store "references" to such objects. A typical case is when working with loaded assets such as meshes and materials for example. C# object references are not compatible with unmanaged code and cannot be stored in Components, so another solution is needed. This is where Named Registries and Registry Indices come in.

Another advantage of Named Registries is that although indices are not stored as strings, in json files defining prototypes they are simply represented by the name string of the registered object they refer to.

This is how Named Registries are created in the System's constructor:

```csharp
this.meshRegistry = new NamedRegistry<Mesh>( new MeshLoader( ) );
this.materialRegistry = new NamedRegistry<Material>( new MaterialLoader( ) );
world.Prototypes.GetSerializer( ).Converters.Add( new NamedRegistryConverter<Mesh>( this.meshRegistry ) );
world.Prototypes.GetSerializer( ).Converters.Add( new NamedRegistryConverter<Material>( this.materialRegistry ) );
```

As seen above, "NamedRegistryConverters" are registered with the Serializer associated with the World's prototype manager, ensuring that Prototype definitions can be correctly loaded.

The NamedRegistry constructors can be passed an "IRegistryLoader<T>" as argument. This loader will execute a custom Load method to load an object into the registry when a name that hasn't been registered yet is requested from the Registry. Here is the definition for a Mesh Loader, which loads Mesh Assets into the registry:

```csharp
public class MeshLoader : IRegistryLoader<Mesh>
{
    public Mesh Load ( string name )
    {
        return Resources.Load<Mesh>( "Meshes/" + name );
    }
}
```

These named registries can then be indexed to access the registered objects, as in the following example:

```csharp
Graphics.DrawMeshInstanced( this.meshRegistry[meshIndex], sm, this.materialRegistry[materialIndex], matricesSlice, count );
```
