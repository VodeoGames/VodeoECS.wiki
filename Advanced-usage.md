# Advanced usage: Indices, Taxa and the Burst compiled Job System

If you haven't already, check out [[Using the ECS Framework]] before reading this!

## Component Indices

So far we've used the Entity itself as an index in order to access associated components in Component Pools. However, there is a slightly more efficient way to access different components of a single Entity, if it is known in advance that all these components are part of a single Archetype which matches the Entity. This is by using the Entity to obtain a shared index, and used the shared index in subsequent component accesses.

Here is an example of Component Index usage:

```csharp
    public override void UpdateEntity ( Entity entity, float time ) 
    {
        ComponentIndex index = flyingPool.GetIndex( entity );

        DataAccessor<FlyingComponent> flyingAccessor = flyingPool[index];
        DataAccessor<RotationComponent> rotationAccessor = rotations[index];
        DataAccessor<TrajectoryComponent> trajectoryAccessor = trajectories[index];
        FlyingComponent flyingComponent = flyingAccessor.Value;
        RotationComponent rotation = rotationAccessor.Value;
        TrajectoryComponent trajectory = trajectoryAccessor.Value;

        //use the values
        //[...]
    }
```

## Jobs

If you want to take advantage of the performance gains that are made possible by using the Unity parallel and burst-compiled job system, this is where an additional level of complexity in using the ECS framework comes in.

Most of the specific quirks of how this framework is implemented (such as relying on Native collections and Components being required to be blittable) are due to needing to ensure that the framework can be used in "unmanaged code" to be compatible with the Burst-compiled job system.

Burst jobs are defined through structs with an “Execute” method. They can be entirely abstracted and hidden away in Systems and they only use data that is explicitly passed to them on creation. The Jobhandles they return however can be used to manage job prerequisites and timing, at a higher level.

There are different kinds of jobs, used for purposes such as iterating over an array for example. This is a great explanation of the different kinds of jobs and what they are used for: [http://blog.s-schoener.com/2019-04-26-unity-job-zoo/](http://blog.s-schoener.com/2019-04-26-unity-job-zoo/)

Some of the ones most relevant ones for us are “IJob”, “IJobParallelFor”, and “IJobParallelForTransform”

The Burst system is a built-in Unity feature, so I won’t go in too much detail here as there is a lot of information available.

Here is an example of how a job is defined:

```csharp
        [BurstCompile]
        private struct Render : IJobParallelFor
        {
            [ReadOnly]
            public float currentTime;

            [ReadOnly]
            [NoAlias]
            public DataTaxonSlice<TrajectoryComponent> trajectories;

            [ReadOnly]
            [NoAlias]
            public DataTaxonSlice<RotationComponent> rotations;

            [ReadOnly]
            [NoAlias]
            public DataTaxonSlice<ScaleComponent> scales;

            [WriteOnly]
            [NoAlias]
            public NativeSlice<Matrix4x4> output;

            public void Execute ( int i )
            {
                float4 quaternion = rotations[i].quaternion;
                TrajectoryComponent trajectory = trajectories[i];
                float4 start = trajectory.start;
                float4 end = trajectory.end;

                float denominator = end.w - start.w;
                float numerator = currentTime - start.w;

                if ( denominator == 0 ) Debug.Log( "Invalid trajectory component caused division by 0" );

                float ratio = numerator / denominator;

                float3 pos = math.lerp(
                    new float3( start.x, start.y, start.z ),
                    new float3( end.x, end.y, end.z ),
                    ratio );

                Quaternion rot = new Quaternion(quaternion.x, quaternion.y, quaternion.z, quaternion.w);
                output[i] = Matrix4x4.TRS( new Vector3( pos.x, pos.y, pos.z ), rot, scales[i].scale );
            }
        }
```

The job can then be called this way:

```csharp

DataTaxonSlice<TrajectoryComponent> trajectoryComponents = trajectories.GetDataSlice( taxon );
DataTaxonSlice<RotationComponent> rotationComponents = rotations.GetDataSlice( taxon );
DataTaxonSlice<ScaleComponent> scaleComponents = scales.GetDataSlice( taxon );

Render renderJob = new Render( )
{
    trajectories = trajectoryComponents,
    rotations = rotationComponents,
    scales = scaleComponents,
    currentTime = time,
    output = outputMatrices[outputCount].AsArray( )
};

JobHandle handle = renderJob.Schedule( length, batchSize );
job = JobHandle.CombineDependencies( job, handle );
```

For best results, make sure to use [NoAlias] on any collection or anything containing pointers, if it can guaranteed to not overlap with a different collection/pointer. Otherwise there are expensive safety checks performed. If you use [NoAlias] on something that does have aliasing though, you’ll get nightmare bugs!

Similarly you can use [ReadOnly] and [WriteOnly] where appropriate.

Notice that we pass something called a "DataTaxonSlice" to the job. More on this next.

## Accessors

You can find a lot of good info on the Unity job system online, but there are some specific things about our ECS framework that you should know about. One such thing is that Component Pools are managed classes, and therefore cannot be passed to jobs themselves. However, all Component Pools have methods that return different types of accessors intended to allow jobs to access Components. (Creation and destruction of Components can only happen outside of jobs however.)

### Taxa

One such category of accessors are the “TaxonSlices”, as used for the trajectory components in the above example of a job. Here is an example of how Taxa can be used:

```csharp
foreach ( Taxon taxon in world.MakeQuery( staticMeshArchetype, materialFilter ) )
{
    DataTaxonSlice<StaticPositionComponent> positionComponents = positions.GetDataSlice( taxon );
    DataTaxonSlice<RotationComponent> rotationComponents = rotations.GetDataSlice( taxon );
    DataTaxonSlice<ScaleComponent> scaleComponents = scales.GetDataSlice( taxon );
    FilterTaxonSlice<MeshRenderFilter> meshes = meshFilters.GetFilterSlice( taxon );

    if ( meshes.Length > 0 )
    {
        for ( int i = 0; i < positionComponents.Length; i++ )
        {
            float4 quaternion = rotationComponents[i].quaternion;
            this.outputMatrices[staticCount].Add( Matrix4x4.TRS( positionComponents[i].position, new Quaternion(quaternion.x, quaternion.y, quaternion.z, quaternion.w), scaleComponents[i].scale ) );
        }
    }
}
```

The results of Queries are divided into a number of “Taxa”. A taxon is simply a subset of Components that all share the same Archetypes and combination of Filters. By passing TaxonSlices to Burst jobs, the results of Queries can be accessed by the jobs.

Dealing with Taxa is entirely unnecessary unless Burst Jobs are being used, as queries can normally be iterated over using `Matching(query)`, `MatchingValues(query)`, and `MatchingEntities(query)`. It is only in Burst-compiled jobs that this is impossible and Taxa and TaxonSlices must be used instead.

Beyond the `DataTaxonSlice` and `FilterTaxonSlice` shown above, `ListTaxonSlice` and `EntityTaxonSlice` can also bee requested.


### Pool Accessors

When a Burst job needs to have access to not only the results of Query, but the full functionality of a Component Pool, a special Pool Accessor can be created. Here is an example featuring `ListPoolAccessor` and `DataPoolAccessor`. Filter components have an analogous but read-only `FilterPoolReader`. (Writing to Filter Components cannot be performed inside Burst-compiled jobs. If this is needed, consider whether a Data Component might not be more suited).


```csharp
            FindPathJob job = new FindPathJob( )
            {
                bufferSize = this.pathBufferSize,

                startNodeEntity = nextStepEntity,
                endNodeEntity = component.destination,

                connections = connectionLists.NewListPoolAccessor( Allocator.TempJob ),
                roads = roads.NewDataPoolAccessor( Allocator.TempJob ),
                positions = positions.NewDataPoolAccessor( Allocator.TempJob ),
                output_reversePathNodes = new NativeList<Entity>( pathBufferSize, Allocator.TempJob ),

                range = component.range,

                openSet = new NativePriorityQueue<OpenSetEntry>( pathBufferSize, Allocator.TempJob ),
                closedSet = new NativeHashMap<Entity, Entity>( pathBufferSize, Allocator.TempJob ),

                output_path = component,
            };

            job.Schedule( ).Complete( );
```

## Native Collections

As mentioned earlier, Unity has built-in “Native” collections such as `NativeArray`, `NativeList`, `NativeDictionary` which can be used in place of the standard collections if you need to use them in unmanaged code.

Well maybe “built-in” is a bit of a stretch, as the package for these official collections is not available from the preview packages list in the package manager. You need to get it directly from (com.unity.collections).

Although you can use Native collections where you cannot use regular collections, you still can’t nest them into each other. This is why Native Collections cannot be used in components: components themselves are already stored in Component Pools! (Which are implemented using Native Collections) To get around this I created a custom Native collection named `NestedNativeContainer`, which is used for implementing ListComponents.

I also created a `NativePriorityQueue` collection, which I use for the Scheduled System update queues. You should make use of Scheduled Systems instead of iterating over components every frame if you ignore most of them! It can also be used for any application that requires a priority queue.

### Disposing and Allocators

NativeCollections need to implement the Dispose() method, and it needs to be called on any NativeCollection you create when it’s no longer in use, or you’ll get memory leaks.

When creating a NativeCollection you can usually specify which allocator to use, depending on if the allocation is persistent, lasts only as long as a single job lasts, or is temporary but over multiple frames.

Systems must implement a Dispose() method. This is where any created NativeCollections should be disposed.
