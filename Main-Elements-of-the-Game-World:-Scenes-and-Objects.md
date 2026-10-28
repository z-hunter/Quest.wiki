In the Scanline Engine, the game world is structured hierarchically. At the top level are **Scenes**, which represent distinct locations. Inside these scenes are various **Scene Objects**, each with specific types, roles, and properties.
Here is a comprehensive overview of how scenes and their objects are constructed, managed, and utilized in the engine.

## 1. Scenes

A **Scene** is an individual 2D location in the game world, containing the player character, NPCs, and interactive or decorative elements. A scene can occupy a single physical screen or be much larger, requiring the camera to scroll and/or zoom.

**Key Scene Properties:**

 * **Depth-Scaling**: Simulates a 3D perspective by scaling down objects as they move "further away" from the camera (higher up on the Y-axis). Objects can individually opt out of depth-scaling (e.g., a character climbing a vertical ladder shouldn't shrink).
 * **Correctional Scale**: An editor-only normalization tool. Modifying this value scales the entire authored scene (including locked objects and polygons) around a shared center, preserving the relative layout of all items.
 * **Camera & Viewport**: The scene controls the camera's X/Y coordinates and zoom level. The camera has a default zoom (applied upon loading) and a current dynamic zoom. It supports automatic centering on the player character, enabling smooth scrolling when the player approaches the edge of the screen.

<img width="470" height="265" alt="scene1" src="https://github.com/user-attachments/assets/03c480b6-4683-4ea8-81b5-abddda30b204" />

## 2. Scene Object Hierarchy
From an Object-Oriented (OOP) perspective, all elements in a scene inherit from the base abstract `SceneObject` class.
The class structure is organized as follows:

 * `SceneObject`
     * `PolygonObject`
         * ` Walkbox`
             * `Triggerbox`
     * `QuadObject`
     * `Entity` (also known as Static object)
         *  `Actor`
     * `Box3d`
     * `Folder` 


## 3. Types of Scene Objects

### 3.1 Static (Entity)
<img width="500" height="250" alt="Спрайтовая колонна_ сценическая схема" src="https://github.com/user-attachments/assets/afac6d61-a39e-4928-a207-f016e4cf7566" />

The **Static** is the foundational visual object. It is represented by a rectangle with X/Y coordinates, dimensions (width/height), a fill color, and optionally a **sprite** which can also be animated.
* **Purpose**: Used for backgrounds, props, and any decorative or simple interactive items that do not move on their own.
* If you attach an **"Item"** component (see [Component System](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System)) to a Static object, it becomes a pick-up item that players and NPCs can carry in their inventories, use, and place into containers.
* **Features**: Sprites can be swapped dynamically at runtime via scripts.

### 3.2 Actor
An Actor is an extension of the `Static` object.

<img width="600" height="250" alt="Ретро-справочник_ актёр и визуальные состояния" src="https://github.com/user-attachments/assets/9fcebac6-366d-4ff9-a49d-ddf75386a8de" />


* **Purpose**: Used for the player character, NPCs, and complex animated objects.
* **Features**: Actors possess a **Direction** (`up`, `down`, `left`, `right`) and a **Visual State** (e.g., `idle`, `walk`, `talk`, etc).
Based on their current state and direction, they automatically play the corresponding animation set. 

Shown below is a typical Actor properties panel in the editor (to save space, the vertical panel has been split here into two parts, placed side by side):

<img width="450" height="300" alt="actor" src="https://github.com/user-attachments/assets/a6fa1c03-120c-431e-b165-8d62fe553f44" />

In this case, an Actor has two sets of animations corresponding to its two possible visual states: idle and walking. Since Actors have a specific orientation (direction), each set can contain up to 4 sprites (including animated ones)—one for each of the 4 possible directions. If a sprite for the left or right direction is not specified, the system will automatically use a mirrored version of the sprite from the opposite direction.

Unlike Static objects, Actors are designed to move, utilize [A* pathfinding ](https://en.wikipedia.org/wiki/A*_search_algorithm) to navigate the scene. They possess properties such as movement speed and animation speed for this purpose. "Idle" and "Walk" are standard states used during an Actor's movement: the state automatically switches to "Walk" when the Actor moves, and to "Idle" when it stops.

Furthermore, the system automatically selects the sprite from the current state's animation set that matches the Actor's current orientation and assigns it to the Actor's "Sprite" property.

In addition to the standard states used by the "WalkTo" method, an Actor can have any number of custom visual states, which can be triggered and switched between using custom scripts.

> _Editor Quirk_: In the scene editor UI, `Actor` acts as a component marker. Adding the `Actor` component to a `Static` object instantly converts it into an `Actor`; removing it safely strips Actor-only properties (like movement speed and animation sets) and reverts it back to a `Static` object.

### 3.3 Quad (QuadObject)

A Quad is a four-vertex polygon.
* **Purpose**: Used to create 2.5D perspective surfaces (like floors and walls), cast dynamic shadows, render light beams and effects like fog or glow.
* **Features**: Every single vertex of a Quad has its own independent X, Y, and Parallax (P) coordinates, allowing it to deform correctly as the camera moves, perfectly imitating 3D perspective.
Quads can also be rendered in a **Grid** Mode, displaying 80s-style wireframe grids alongside or instead of a fill color. Grid can also act for objects to be snapped to.

<img width="470" height="231" alt="scene3" src="https://github.com/user-attachments/assets/a88636cf-402a-4098-95f4-b5050ffedf16" />

### 3.4 Polygon Objects (Invisible Logic Zones)
These are invisible, closed polygonal areas that dictate game logic and movement.
 * **WalkBox**: Defines the "navigation mesh" where Actors are allowed to walk. Multiple WalkBoxes interact via modes: `add`, `subtract` (cuts holes in the walkable area), and `invert`.
 * **TriggerBox**: Defines an area that activates events, scripts, or story logic when an Actor overlaps with it. For instance, stepping into a TriggerBox can transition the player to a new scene, trigger an NPC dialogue, or open a subscene.

<img width="446" height="233" alt="scene4" src="https://github.com/user-attachments/assets/1d5bf0c2-48b7-49cd-9afd-b852ecc862a4" />

### 3.5 Box3DObject
A 3D frustum container consisting of 8 vertices and 6 managed `QuadObject` child faces. Evaluates true 3D spatial transformations ($Z \to Y \to X$ rotation order and scaling) using a shared scene perspective projection.

### 3.6 Folder
A logical organizational node in the scene hierarchy. When containing `Box3DObject` descendants, it acts as a Compound 3D group container that bakes transformations across all nested boxes.


## 4. Common Object Properties
All SceneObject instances share a core set of properties that govern their existence in the game world:
* **ID**: A unique string identifier used to reference the object in scripts, the parser, or for prefab loading. Scene IDs (and object/prefab IDs) can contain backslashes (`\`) to denote subfolders. For example, an ID of `home\room1` saves the scene as `room1.json` inside the `home` folder.

* **GroupID**: A unique tag starting with a `#` (e.g., `#lights`, `#furniture`). Objects can belong to multiple groups, allowing developers to manipulate them collectively (e.g., turning off all `#lights` at once).
<img width="580" height="280" alt="Неоновая схема группировки объектов" src="https://github.com/user-attachments/assets/f2f94663-9132-4976-b2f6-6d0ee35d1f47" />


* **Disabled**: A boolean flag. If true, the object is completely turned off—it is neither rendered nor able to react to any events.
* **Locked**: A boolean flag used purely in the editor. Locked objects cannot be selected or moved by clicking on the canvas in the editor, protecting backgrounds and large elements from accidental edits.
* **Colliders** (Width/Height): Present on `Static` and `Actor` objects. It defines a rectangular collision bounding box. If an object has a collider size greater than 0, it acts as a physical obstacle for moving Actors and interacts with WalkBox boundaries. Objects with a 0-size collider are "ghosts" and can be walked through.
* **Parallax**: Controls how fast an object moves relative to the camera.
    - 1.0 moves normally with the camera.
    - < 1.0 moves slower (used for distant backgrounds).
    - \> 1.0 moves faster (used for foreground elements passing close to the screen).
Parallax heavily influences both Z-sorting and 3D audio spatialization depth.
<img width="252" height="156" alt="parallax" src="https://github.com/user-attachments/assets/51ca326b-83e1-48a7-a785-6ef4836db359" />


* **Layer**: Controls the Z-sorting (draw order) for objects that share the same parallax. Objects with a higher layer are drawn in front of those with a lower layer.
* **Visual Effects**: Objects natively support **Opacity** (0.0 to 1.0), **Blend Mode** (e.g., `multiply`, `screen`), and a pixel **Blur** filter.