# Scene Diagram
<img width="826" height="519" alt="Blank diagram (1)" src="https://github.com/user-attachments/assets/0bf05e75-cc4d-4d1c-8195-0da84976925a" />

***

# Scene List

## Title (title.tscn)
* The title scene will allow the user to start a single-player match against AI, start a versus match against another player, access settings, or quit the application.
* Outgoing Transitions:
  * TO Match when "SINGLE PLAYER" pressed, passing single-player mode
  * TO Match when "VERSUS" pressed, passing versus mode
  * TO Settings when "SETTINGS" pressed
  * EXIT application when "QUIT" pressed
* Game Objects:
  * Button
  * TextureRect (logo)
  * Label
* Comments:
  * Both game modes use the same Match scene.

## Settings (settings.tscn)
* The settings scene will allow the user to modify button mappings.
* Outgoing Transitions:
  * TO Title when "BACK" pressed
* Game Objects:
  * Button
  * Label
  * Input mapping controls
* Comments:
  * N/A

## Match (match.tscn)
* The match scene will be the main scene for gameplay. It will receive the selected game mode and create either a player-versus-AI match or a two-player match.
* Outgoing Transitions:
  * TO Pause when pause button pressed
  * TO Results when either player wins three rounds
* Game Objects:
  * Gorilla fighters (two instances)
  * Stage
  * Camera3D
  * Match HUD (health and round scores)
  * Round manager
* Comments:
  * Each fighter starts each round with three health points.
  * Matches are best of five rounds.
  * Between rounds, fighters are reset within the Match scene.
  * The second fighter uses AI control in single-player mode.

## Pause popup (pause.tscn)
* The pause scene is a popup within Match that pauses gameplay. It will allow the user to resume the current match or return to the title screen.
* Outgoing Transitions:
  * TO Match when "RESUME" pressed
  * TO Title when "MAIN MENU" pressed and the confirmation popup is accepted
* Game Objects:
  * Button
  * Label
  * Panel
  * ConfirmationDialog
* Comments:
  * Resuming closes the popup and continues the current round.
  * Canceling the confirmation keeps the pause popup open.
  * Returning to Title ends the current match and clears the paused state.

## Results (results.tscn)
* The results scene will display the match winner and final round score. It will allow the user to start a rematch or return to the title screen.
* Outgoing Transitions:
  * TO Match when "REMATCH" pressed, preserving the selected game mode
  * TO Title when "MAIN MENU" pressed
* Game Objects:
  * Button
  * Label (winner)
  * Label (final round score)
* Comments:
  * A rematch resets both fighters' health and all round scores.