# CharacterBody3D 
This is the node that will represent the character's physical body.
# CollisionShape3D
This is the node that will specify the shapes that get used for player collisions.
# MeshInstance3D
This is the node that will display the 3D meshes for the characters and arena.
# Skeleton3D
This is the node that will contain the bones that comprise the gorilla rig.
# AnimationPlayer
This node will store character animations for the gorilla.
# AnimationTree
This node will control transitions between the gorilla's various animations.
# BoneAttachment3D 
This node forces its children to copy the transform of a particular skeleton bone. It will allow the gorilla's hitboxes to move with its limbs.
# AudioStreamPlayer
This is a non-directional audio source that will be used for music and menu sound effects.
# AudioStreamPlayer3D
This is a directional audio source that will be used for sound effects emitted by the gorillas.
# StaticBody3D
This is a node used to create unmoving colliders, like the boundaries of the arena.
# Camera3D
This is the node that will control how the viewer sees the fight.
# DirectionalLight3D
This is a 3D light source that will be used to illuminate the arena.
# WorldEnvironment
This is a node that configures the background, ambient lighting, and overall appearance of a scene.
# Marker3D
This is a node that will be used to mark each player's starting position and direction.
# Timer
This is a node that handles timed events, including attack cooldowns, delays between rounds, and more.
# CanvasLayer
This is a node that provides a 2D layer for the HUD, allowing it to overlay the 3D scene.
# Label
This is a node used to display text, such as the players' names.
# Button
This is a node used for menu options, like single-player and versus, settings, and quit.
# HboxContainer/ VBoxContainer/ MarginController
These are nodes used to position UI elements within the screen.
# TextureRect / ColorRect
This is a node used to create solid backgrounds for menus
# fighter.gd
This is the script that controls how each fighter plays. The player_controller.gd and ai_controller.gd scripts indirectly manipulate the player by going making requests to this one.
# player_controller.gd
This is the script that reads the human player's input and makes requests to the fighter.
# ai_controller.gd
This is the script that chooses the AI's actions and makes requests to the fighter.
# match_manager.gd
This is the script that tarts and resets rounds, tracks round wins, and determines the winner of each match.
# camera.gd
This is the script that positions the camera to follow the fighters and keep both visible.
# hud.gd
This is the script that updates the three health points, round-win indicators, and announcements.
# menu.gd
This is the script that handles menu navigation and starts the selected game mode.
# settings.gd
This is the script that handles button remapping and saves/loads player settings.