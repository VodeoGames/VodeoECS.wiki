## Directions for improvement

There are many possible improvements that could be made to the Vodeo ECS framework in the future! If you'd like to contribute, here are some suggestions for potential directions:

* Improvement to runtime data loading
  * Add functionality for a user folder to "shadow" the StreamingAssets folder, for platforms where users cannot modify the StreamingAssets folder.
  * Load Unity assets such as Meshes, Materials, and Prefabs from the StreamingAssets folder (probably using Asset Bundles).
  * Detect changes in data files and reload them on the fly without having to restart the application.

* Editor Entity View improvements
  * The ability to add/remove Components to an Entity from the Entity View.
  * A "Save as Prototype" button to save the selected Entity as a json Prototype definition file.
  * A "instantiate" button to create a new instance of the currently selected prototype.
  * A list of Archetypes that the selected Entity belongs to.
  * Support for displaying the associated name strings for Registry indices in the Entity View, and selecting a different index from a dropdown menu of all registered names.
  * A "Component Pool View" showing components sorted by Component type rather than by Entity.
  * An "Archetypes view" showing all defined Archetypes and meta-Archetypes.
  * An "Event View" similar to the Entity view, and allowing for the creation of Events in play mode.

* Improvements and additions to the package's standard Systems.