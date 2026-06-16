
## Raw vs. Semantic Spatial Projection

In the Scanline Engine, _**spatial topology**_ serves two different masters: the rendering geometry and the text parser. To handle this without compromising either, the engine maintains _**two**_ distinct but related models: the Raw Spatial Hierarchy and the Semantic Spatial Projection .
Understanding the difference between these two layers is critical for designing scenes, containers, and puzzles that respond naturally to player commands.

### 1. Raw Spatial Hierarchy (The Geometric Truth)

The Raw Spatial Hierarchy represents the strict physical structure and geometric placement of objects in the scene.
Every scene object can have an optional spatial placement defined by two properties:

*   `parentNodeId`: Points to the parent object.
*   ` relation`: Describes the spatial relationship to the parent.

<img width="457" height="158" alt="spatial" src="https://github.com/user-attachments/assets/ddaa91cc-ecfe-4997-87cf-f92d2d76eaab" />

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


## Visibility & Actionability: Managing Access and Hidden Items

In the Scanline, the text parser and semantic world model strictly distinguish between whether an object is _**visible**_ (known to the player) and whether it is _**actionable**_ (accessible for interactions like TAKE, PUT, USE, or EXAMINE). An object might be visible but too far away, or visible but physically blocked by a transparent container.
To build puzzles and interactive environments, developers can manage this access using _**Blocker**_ components, _**Switch**_ objects, and the _**hidden**_ state of entities.

### 1. Restricting Access: Blockers and Switches

Access to nested spatial descendants can be restricted using specific components that act as semantic barriers.

**The Blocker Component**

A `Blocker` is an always-active semantic barrier. It prevents the player from interacting with objects that are spatially contained within or around it.

**The Switch Component**

A `Switch` acts exactly like a` Blocker`, but its state can be toggled between closed (State 1) and open (State 2). When a `Switch` is closed, it blocks access to its contents; when open, the contents become fully visible and actionable. Even if the object holding the `Switch` component has no `Title` (meaning it is invisible to the parser), it still acts as a logical barrier for its visible descendants.

<img width="920" height="268" alt="blocker" src="https://github.com/user-attachments/assets/5ef712d5-a6db-4a37-a3a1-7a4dfb56cd03" />

> Why two types of components if a non-openable Switch is sufficient? They actually serve different functions. The `Switch` component gives the scene object it's attached to the ability to detect mouse clicks and toggle visible scene objects (for example, swapping a closed drawer sprite with an opened one). This is its primary function, while blocking access is secondary, preventing objects from being removed from closed drawers and cabinets.
The `Blocker`, on the other hand, is simply a spatial placeholder to restrict access without requiring the extensive functionality provided by the Switch.


**Configuring Barriers (`transparent` and `blockedRelation`)**

Both `Blocker` and `Switch` components rely on two main properties to determine how they restrict access:

 * `blockedRelation`: Specifies which [spatial relation](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#1-raw-spatial-hierarchy-the-geometric-truth) is being blocked (`in`, `on`, `under`, `behind`, or `none`). For instance, a desk drawer might block in, while a heavy rug might block under. 
 * `transparent`: Determines whether the player can still see the blocked objects.
   - Opaque (`transparent: false`): The blocked descendants are completely hidden from the semantic world model and are inaccessible.
   - Transparent (`transparent: true`): The blocked descendants remain visible for `LOOK` commands, but are excluded from actionability scopes (they cannot be taken, examined, used, or opened). The parser will respond acknowledging the object's presence but stating it cannot be interacted with.

<img width="445" height="252" alt="blocker_inv" src="https://github.com/user-attachments/assets/1826dce8-6164-4361-b196-1c1b857dadc9" />

**The `clearlyOpenable` Flag (Switches Only)**

For closed, transparent containers, the engine needs to know how to phrase the rejection when a player tries to interact with the contents. The `clearlyOpenable` flag handles this:

 * If `true`, the engine explicitly states the container is closed (e.g., "_The drawer is closed._" or "_You can't reach that while it is inside something closed_.").
 * If `false`, the engine gives a more generic rejection (e.g., "_You can't reach it_.").

### 2. Discovering Hidden Items (lookable and examinable)

Sometimes you want an object to be completely absent from the parser's world model until the player actively discovers it. Titled objects feature a hidden semantic field that manages this discovery process.
Directly typing `LOOK <hidden object>` or `EXAMINE <hidden object>` before it is discovered will result in a "not found" response, preventing players from blindly guessing an object's existence. The object must be revealed through its spatial _**anchor**_ (the visible parent object it relates to).

`hidden: "lookable"`
A lookable object remains invisible until the player explicitly looks at the spatial area where it is hidden.

 * **How to reveal**: The player must perform a relation-aware look on the anchor object (e.g., `LOOK UNDER DESK`), or reveal the object via the mouse title reveal.
 * **Messaging**: Upon the first successful discovery, the engine uses a special discovery phrasing (e.g., "_Under the desk you discover: a key._"). Once revealed, it becomes a standard visible object for the remainder of the runtime session and subsequent checks will simply say "_you see ...".

`hidden: "examinable"`
An examinable object requires closer inspection and will not be revealed by a simple `LOOK` command.

* **How to reveal**: The player must successfully `EXAMINE` the visible spatial anchor that holds the object. For example, if "audio cables" are hidden behind a "boombox" with the examinable property, the player must `EXAMINE BOOMBOX` to find them.

**First-Level Semantic Reveal Rule**
When revealing spatial contents via `LOOK` or `EXAMINE`, the engine only reveals and describes **first-level direct titled children**. If an anchor contains a titled box, and inside that box is a hidden key, examining the anchor will only reveal the box. Grandchildren or deeply nested hidden items must be discovered by inspecting their immediate titled parent.

**Save/Load Persistence**
Because the discovery of hidden objects represents actual gameplay progress, the `revealedHiddenEntities` state is tracked as runtime progress and will be serialized with the game-state save files, rather than being part of the static scene authoring data.


