# Animation
# Animation Controller
```go
package main

import (
	"github.com/respectZ/glowstone"
)

var MoveQuery = "(q.modified_move_speed > 0.14)"
var btrue = true

func RP_Animation_Controller(g *glowstone.Project) {
	file := g.RP.AnimationController.New("controller.animation.mutant_zombie.json")
	ac := file.AnimationControllers.New("controller.animation.mutant_zombie")

	state_default := ac.States.New("default")
	state_default.Animations.AddString("idle")
	state_default.BlendTransition = 0.2
	state_default.BlendViaShortestPath = &btrue
	state_default.Transitions.Add("move", MoveQuery)

	state_move := ac.States.New("move")
	state_move.Animations.AddString("move")
	state_move.BlendTransition = 0.2
	state_move.BlendViaShortestPath = &btrue
	state_move.Transitions.Add("default", "!"+MoveQuery)
	particle := state_move.ParticleEffects.Add("move")
	particle.Locator = "leg"
}
```
# Attachable
# Entity
# Model
# Particle
# Render Controller
# sound_definitions.json
# Lang
# item_texture.json
# terrain_texture.json
# Manifest