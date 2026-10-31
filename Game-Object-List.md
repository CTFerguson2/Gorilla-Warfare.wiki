Note: "Relevant Components" means inherited properties referenced by scripts. Prefab refers to a reusable Godot scene.

## Fighter (Prefab)
Type: CharacterBody3D<br>
Relevant Components: Transform, Velocity<br>
Sub-Nodes: CollisionShape3D, Node3D, MeshInstance3D, Skeleton3D, AnimationPlayer, Area3D hurtboxes with CollisionShape3D children<br>
Dev Notes: Shared character scene used by both fighters. Handles movement, collision, health, and action execution. Stores the available actions and current fighter state. Plays character animations and emits a dead signal when defeated. The body's CollisionShape3D handles physical collision, while separate hurtbox areas detect attacks. BoneAttachment3D nodes can make hurtboxes follow animated bones.<br>

## HumanFighter (Prefab)
Type: CharacterBody3D, inherited from Fighter<br>
Relevant Components: Transform, Velocity<br>
Sub-Nodes: Inherits Fighter sub-nodes<br>
Dev Notes: Fighter variant controlled by a human player. Reads the assigned keyboard or controller inputs and maintains an input buffer. Converts input into movement and action requests using the shared Fighter behavior. Two instances are used for versus mode.<br>

## AIFighter (Prefab)
Type: CharacterBody3D, inherited from Fighter<br>
Relevant Components: Transform, Velocity<br>
Sub-Nodes: Inherits Fighter sub-nodes<br>
Dev Notes: Fighter variant controlled by the computer. References the opponent and selects movement and actions based on the current situation. Uses the same movement and action rules as HumanFighter. Used as the opponent in single-player mode.<br>

## Match (Non-Prefab)
Type: Node<br>
Relevant Components: n/a<br>
Sub-Nodes: Round<br>
Dev Notes: Tracks each fighter's score and the current round number. Stores a reference to the selected stage scene. Starts rounds, receives round results, and determines the winner of the best-of-five match.<br>

## Round (Prefab)
Type: Node3D<br>
Relevant Components: n/a<br>
Sub-Nodes: Fighter x2, Camera3D, Stage<br>
Dev Notes: Contains the two fighters and the arena for one round. Uses two HumanFighters for versus mode, or one HumanFighter and one AIFighter for single-player mode. Connects to each fighter's dead signal and emits a round_end signal when a fighter is defeated.<br>

## Stage (Prefab)
Type: Node3D<br>
Relevant Components: n/a<br>
Sub-Nodes: MeshInstance3D, StaticBody3D with CollisionShape3D, Marker3D x2, DirectionalLight3D, WorldEnvironment<br>
Dev Notes: Contains the arena's visible geometry, floor collision, lighting, and background settings. Marker3D nodes define the fighters' starting positions and orientations. Instantiated from the stage PackedScene referenced by Match.<br>

## Fight Camera (Non-Prefab)
Type: Camera3D<br>
Relevant Components: Transform<br>
Sub-Nodes: n/a<br>
Dev Notes: Displays the fight. A camera script adjusts its position and orientation based on the fighters' positions to keep both visible as they move and sidestep.<br>

## Title Screen (Non-Prefab)
Type: Control<br>
Relevant Components: n/a<br>
Sub-Nodes: TextureRect, VBoxContainer, Button x4<br>
Dev Notes: Displays the title-screen background and buttons for Versus, Single Player, Settings, and Quit. The selected game mode determines whether the match uses two human fighters or a human fighter and an AI fighter.<br>

## Settings Menu (Non-Prefab)
Type: Control<br>
Relevant Components: n/a<br>
Sub-Nodes: TextureRect, VBoxContainer, HSlider x3, Label x3, Button<br>
Dev Notes: Provides sliders for master, music, and sound-effect volume. Changes are passed to the global Settings script. The exit button returns to the previous menu.<br>

## Settings (Non-Prefab)
Type: Node, configured as an Autoload<br>
Relevant Components: n/a<br>
Sub-Nodes: n/a<br>
Dev Notes: Stores master, music, and sound-effect volume values and applies them to the corresponding audio buses. Remains available when switching between menus and gameplay. Uses FileOperations to save and load settings.<br>

## FileOperations (Non-Prefab)
Type: Node, configured as an Autoload<br>
Relevant Components: n/a<br>
Sub-Nodes: n/a<br>
Dev Notes: Provides shared methods for loading data from and saving data to a specified file path. Used to preserve settings between game sessions.<br>
Sub-Nodes: n/a<br>
Dev Notes: Defines an attack hitbox's start time, end time, local position, radius, and damage. Action execution uses this data to activate and position attack detection areas or perform collision queries during the appropriate part of the animation.<br>

