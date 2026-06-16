
## Raw vs. Semantic Spatial Projection

In the Scanline Engine, _**spatial topology**_ serves two different masters: the rendering geometry and the text parser. To handle this without compromising either, the engine maintains _**two**_ distinct but related models: the Raw Spatial Hierarchy and the Semantic Spatial Projection .
Understanding the difference between these two layers is critical for designing scenes, containers, and puzzles that respond naturally to player commands.

### 1. Raw Spatial Hierarchy (The Geometric Truth)

The Raw Spatial Hierarchy represents the strict physical structure and geometric placement of objects in the scene.
Every scene object can have an optional spatial placement defined by two properties:

*   `parentNodeId`: Points to the parent object.
*   ` relation`: Describes the spatial relationship to the parent.

The engine supports five raw spatial relations: `in` (inside), `on` (on top of), `under` (beneath), `behind`, and `near` (proximity).
This raw hierarchy is used by the Scene Editor for visual grouping, calculating relative coordinates, and managing point-and-click logic. However, the text parser does not use this raw tree directly. Relying purely on raw geometry would expose ugly implementation details to the player, forcing them to interact with invisible technical nodes like desk_surface or under-chair-slot.

### 2. Semantic Spatial Projection (The Text-Facing Model)
To provide a natural language experience, the engine dynamically calculates a _Semantic Spatial Projection_ via a read-only system called the `SceneTextLayer`. This is the world model that the text parser, LLM Game Master, and player actually interact with.
The projection works by filtering the raw hierarchy using _Semantic Anchors_:

* **Titled Objects**: Any object with a `Title` text asset is considered semantically meaningful and becomes a Semantic Anchor.
* **Technical Nodes**: Objects without a `Title` are considered technical or geometric nodes.
* **Collapsing**: The SceneTextLayer collapses untitled technical nodes in the text model. If an untitled object has titled descendants, those descendants are projected upward and visually attached to the nearest titled ancestor.

<img width="1420" height="311" alt="spatial_1" src="https://github.com/user-attachments/assets/cf840de3-c394-4842-a5b0-bf8ff88e86fe" />


**Example**: Imagine a desk (Titled: "Desk") containing a technical surface (Untitled), which in turn holds a key (Titled: "Key").
*   _Raw Truth_: Key is `on` -> Technical Surface is `in` -> Desk.
*   _Semantic Projection_: The parser ignores the technical surface. To the player, the Key is simply `in` the Desk.

If the technical surface contained a titled "Drawer", the Drawer would become a new Semantic Anchor, and the Key would be described relative to the Drawer instead of the Desk.

<img width="1417" height="364" alt="spatial_2" src="https://github.com/user-attachments/assets/9ce24539-eb6f-4a47-956b-aa789f66a7cf" />

### 3. The Anchor-Relative Rule

Because technical nodes collapse, spatial queries (`LOOK IN`, `TAKE FROM`) evaluate spatial relations relative to the specific anchor being queried. This is known as the _**Anchor-Relative Rule**_.
The rule dictates that the effective relation of an object is determined by the _first semantic relation on the path from the queried anchor to the descendant_. Internal relations between deeper nested objects are preserved but do not override their relationship to the outer anchor.
The Classic Example: Assume a Cabinet (Titled) contains Book A (Titled) `in` it, and Book B (Titled) is placed `on` Book A.
 * Relative to the Cabinet: Both books are considered `in` the Cabinet, because the first relation from the Cabinet to the chain is in. Asking `LOOK IN CABINET` will successfully show both Book A and Book B.
 * Relative to Book A: Book B is considered `on` Book A, because the first relation from Book A to Book B is `on`. Asking `LOOK ON BOOK` A will show Book B.

This ensures that players can naturally say TAKE BOOK B FROM CABINET or TAKE BOOK B FROM BOOK A, and both commands will perfectly resolve the target without confusing the parser.

### 4. Visibility, Storage, and `near`

The semantic projection also strictly separates visual proximity from actionable storage:
 * **Container Requirements**: A spatial relation of in or on does not automatically make an object an interactive storage. Storage must be explicitly granted by attaching an `Inventory` or `Surface` component to the object (container component). Containers allow players and NPCs to store items in them. The type and quantity of items (capacity) are specified in the container settings.
 * Spatial placement without container: For flexible scene creation, you can spatially place objects in the editor by attaching them to any semantically meaningful parent object without a container, but this will result in them only being able to be picked up and/or used in the game, but not placed back.
 * **The `near` Relation**: The near relation is recognized by the parser for proximity and text grouping, but it is strictly forbidden to be used as a storage slot. The` SceneSpatialValidator` will reject `near` if it is configured inside an _Inventory_ or `Surface` component, because an item cannot be "stored" in the abstract space "near" something.

<img width="286" height="436" alt="spatial_container" src="https://github.com/user-attachments/assets/e12f03bf-abbb-4a00-b846-5e916c22e8fe" />