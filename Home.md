
***
This Wiki explains how the Vodeo ECS (Entity Component System) framework for Unity functions, and how to use its API for game development.

As of this writing Unity is developing its own official ECS framework as part of the "DOTS" project, which is likely to continue undergoing significant changes in the near future. The Vodeo ECS is a separate project which was custom-built in the context of commercial game production as a more stable alternative to the Unity ECS.

What the Vodeo ECS framework does use however is the Unity Jobs system and the Burst compiler, two pieces of "DOTS" functionality that the Unity ECS is also built on top of, but which are much more stable than the Unity ECS framework itself. Some of the quirks in the implementation of our ECS framework are due to supporting the use of “unmanaged” Burst code within the framework, and the need to work around certain limitations related to that.

It’s possible to use the Vodeo ECS framework at different levels of abstraction: from the surface level using regular C# without worrying about using Burst parallel jobs for optimization, to extending the ECS framework itself. For most applications, the more complicated inner workings are abstracted away by the API.

### Table of Contents:

* [[ECS Basics]]
* [[Using the ECS Framework]]
* [[The Entity View]]
* [[Serialization]]
* [[Advanced usage]]
* [[Directions for improvement]]

## Features

* Supports Burst compilation and the DOTS job system, but can also be used without any knowledge of these features. 

* Moddability out of the box through runtime loading of .json files defining all basic Entity "prototypes", which are instantiated by the game.

* Saving and loading system supporting serialization and deserialization of the entire game state automatically including any user-defined data.

* A custom Unity editor view for inspecting and modifying Component data in play mode. 

* The Vodeo ECS architecture is based on a unique "best-of-both worlds" solution to the problem of choosing between the "Archetypal" and "Sparse sets" approaches to component storage.

## How to install the framework?

<img align="right" src="https://user-images.githubusercontent.com/65035652/151412713-75dde5d4-5b57-4e0b-80ff-9260747704a3.png">

1. Create a new Unity project

2. In the Package Manager click on the "+" button then "Add package from git URL" and copy paste this URL: https://github.com/VodeoGames/VodeoECS/

3. If you'd like to check out the sample demonstration (recommended if you're new to the framework!) Open the "Samples" dropdown and import the sample. Then load up the imported scene in your Samples folder!


<img align="right" src="https://user-images.githubusercontent.com/65035652/151412845-8d271233-9428-4f19-95f3-fa1cd93e0b69.png">