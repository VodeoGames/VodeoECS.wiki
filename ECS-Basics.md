# ECS Basics

## Components

Components are the most basic building blocks of an ECS framework. They simply serve as a way to store and organize data. Individual Component types are ideally supposed to be very modular and specific in their concern. (Although they are somewhat analogous, ECS components are not the same as the Unity GameObject components!)

For example, the spatial coordinates of an object in the game could be a Component. The hit points of a character could be another one.

## Entities

Entities are unique identifiers, which multiple components can belong to. Combining components into entities to define the various elements of the game with their specific behaviors and functionality is the basic way you achieve everything in an ECS framework!

Entities can be used as the equivalent of “GameObjects” in Unity, but they can represent anything else! You can have entities containing components that have nothing to do with being an “object” in a scene. For example they can be used to represent something abstract like a relationship between objects, etc.

## Systems

“Systems” are the part of the ECS framework that actually makes something happen with all the component data. Each system is responsible for a specific process, and is concerned with acting upon a specific subset of components.

Systems can update on every frame in a main loop, or they can be called only when needed. It all depends on what the system does!

## Archetypes

In the Vodeo ECS framework, Archetypes represent a “category” of Entities. Systems register Archetypes that define the specific Entities that they act upon. For example a 3D rendering System might define an Archetype for Entities that have both a Mesh Component and a 3D coordinates Component. This allows us to optimize how Systems access these specific Entities. 

Limiting archetypes to only the ones that are explicitly-defined as being needed by Systems is a unique hybrid solution to the problem of choosing between typical "archetypal" or "sparse set" approaches to component storage, letting us have the best of both worlds in terms optimization. Only components that belong to entities which match a System's declared archetype will be grouped together in memory, while all others will be packed together, thus minimizing cache misses and memory fragmentation.


## Prototypes

In the Vodeo ECS framework, Prototypes are special entities which are ignored by systems, and serve as the equivalent of “prefabs” that can be instantiated into the game. New Entities are created by instantiating Prototypes. Prototypes definitions are dynamically loaded from json text files.