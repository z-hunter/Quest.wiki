Welcome to the Scanline wiki!

*** WORK IN PROGRESS ***


##  0. Introduction & Engine Architecture

[About Scanline](https://github.com/z-hunter/Quest/wiki/About-Scanline-Engine): Overview of the hybrid 2.5D interface (Point-n-Click + Text Parser), retro CRT aesthetics, and the AI-driven Game Master.

[Tech Stack & Rendering Pipeline](https://github.com/z-hunter/Quest/wiki/Tech-Stack-&-Rendering-Pipeline): Exploring the React + Vite + TypeScript foundation, HTML5 Canvas rendering, WebGL post-processing, and the Entity-Component System (ECS) architecture.


[Installation & Deployment](https://github.com/z-hunter/Quest/wiki/Installation-&-Deployment): Setting up the Node.js environment, hosting via web servers, and building native desktop applications using Tauri (Rust).

[Codebase Map](https://github.com/z-hunter/Quest/wiki/Codebase-Map): A high-level guide to the src/ directory, covering mechanics, systems, scene, and core.

##  1. [Main Elements of the Game World: Scenes and Objects](https://github.com/z-hunter/Quest/wiki/Main-Elements-of-the-Game-World:-Scenes-and-Objects)
* Scenes,  Scene Object Hierarchy
* Types of Scene Objects: Static, Actor, Quad, Triggerbox, Walkbox
* Common Object Properties


## 2. [World Model & Spatial System](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System) 

* [Raw vs. Semantic Spatial Projection](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#raw-vs-semantic-spatial-projection): Understanding the difference between strict geometric object placement and the text-facing semantic model.
*  [Anchor-Relative Rules](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#3-the-anchor-relative-rule): How the engine evaluates spatial relations (in, on, under, behind) relative to titled semantic anchors while collapsing untitled technical nodes.
* [Containers & Storage](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#4-visibility-storage-and-near): Rules for explicitly defining storage using Inventory and Surface components, and why the near relation is restricted.
* [Visibility & Actionability](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#visibility--actionability-managing-access-and-hidden-items): Managing access through Blocker components, closed Switch objects, and discovering lookable/examinable hidden items.
* [Subscenes](https://github.com/z-hunter/Quest/wiki/World-Model-&-Spatial-System#subscenes-activating-close-up-modal-views-virtual-spatial-nodes-and-item-scaling): Activating close-up modal views, managing virtual spatial nodes, and handling subscene-specific item scaling.

## 3. [Entities & Component System](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System)
[Core Components Overview](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#core-components-overview)

[1. Shadow Component (Shadow)](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#1-shadow-component-shadow)

[2. Transition Components (Exit & Entry)](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#2-transition-components-exit--entry)

[3. State Machine Component (Switch)](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#3-state-machine-component-switch)

[State Event System](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#state-event-system)

[Mutation and Event Pipeline](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#mutation-and-event-pipeline)

[Scene Load Dispatch](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#scene-load-dispatch)

[Correctional vs. Portable Scale](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#correctional-vs-portable-scale)

[1. Scene Correctional Scale (scene.correctionalScale)](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#1-scene-correctional-scale-scenecorrectionalscale)

[2. Portable / Reference Scale (entity.scale / refScale)](https://github.com/z-hunter/Quest/wiki/3.-Entities-&-Component-System#2-portable--reference-scale-entityscale--refscale)

## 4. Text Parser & UI

    The 3-Stage Parser Cascade: How input flows sequentially through Regex (Stage 1.1) ➔ NLP.js (Stage 1.2) ➔ LLM Game Master (Stage 2)

.
Parser Core Orchestrator: Handling target resolution, resolving ambiguities through numbered clarification loops, and dispatching valid actions to the Game API
.
Unified Parser DSL: The declarative ParserPlannedAction format used to securely send linear execution plans to the engine without executing raw code
.
Custom Command Assets: Creating data-driven parser commands (like TELEPORT WITH) using JSON configurations
.
Text Assets & Lore: Configuring JSON text assets, injecting semanticTags and relationFacts, and handling multi-line descriptions
.
Console & Inventory UI: The closed/open state of the text console, multiline modal output, input history, and image-only inventory previews

    .

## 5. Artificial Intelligence & NPCs

    The LLM Game Master: Leveraging Anthropic's Claude to orchestrate atmospheric fallbacks for unsupported intents and enforce "Spoiler Protection" for hidden entities

.
Prompt Caching & Splitting: Splitting the LLM payload into a scene-static system block and a dynamic per-call user block to minimize token latency
.
Parser Notes (PN): Using runtime-only, private memory for the AI to track invented facts, along with the parserNoteNeedsCheck stale-flag mechanic
.
NPC Puppet Master System: The architecture of autonomous NPCs, scene logs, dialog generation (SAY), background timer events, and DSL execution (MOVE_TO, TAKE)

    .

## 6. 3D Audio Environment

    Web Audio API Integration: The routing graph utilizing DSP effects and HRTF panning

.
2.5D Spatial Mathematics: Mapping visual parallax and camera zoom into acoustic Z-depth for 3D positional audio
.
Proximity EQ & Crossfading: Implementing +6dB bass boosts at close ranges and true dry/wet convolution reverb crossfades governed by Reverb Drown Distances

    .

## 7. [Scripting System](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System)

[7.1: How to Create Your First Script](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#1-how-to-create-your-first-script)

[7.1.1 Create the Script File](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#11-create-the-script-file)

[7.1.2 Attach the Script in the Editor](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#12-attach-the-script-in-the-editor)

[7.1.3 Test the Script](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#13-test-the-script)

[7.2: API Reference](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#2-api-reference)

[7.2.1 QuadObject Methods](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#21-quadobject-methods)

[7.2.2 Entity Properties (Common for all objects)](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#22-entity-properties-common-for-all-objects)

[7.2.3 Actor Methods (Player & NPC)](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#23-actor-methods-player--npc)

[7.3: Lifecycles, Scopes, and Async Timing](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#3-lifecycles-scopes-and-async-timing)

[7.3.1 Pausing and Resuming](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#31-pausing-and-resuming)

[7.3.2 Global Scripts](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#32-global-scripts)

[7.3.3 Async/Await and Native Promises](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#33-asyncawait-and-native-promises)

[7.4: Debugging & Undo](https://github.com/z-hunter/Quest/wiki/7.-Scripting-System#4-debugging--undo)

## 8. Editor Tools & Testing

    Integrated Editors (F1/F5): Using the React/Zustand-powered Scene Editor and Sprite Editor, dynamic SVG component icons, and prefab exporting

.
Debugging Console: Utilizing developer preprocessors like #PEEK-ON, #PEEKLLM-ON, #PEEKPN-ON, and #VALIDATE-SPATIAL
.
Autotests Framework: Running isolated Node.js/Vitest programmatic fixtures for parser resolution, game semantic logic, and scene boundaries
.


