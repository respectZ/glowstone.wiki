# Animation Controller
## New
```go
package main

import (
	"github.com/respectZ/glowstone"
)

func TestAnimationController(project *glowstone.Project) {
	// Create a new file for animation controller.
	// Automatically saves to the project definition.
	acFile := project.BP.AnimationController.New("weapon/netherite_dual_sword.animation_controllers.json")

	// Create a new animation controller
	ac := acFile.AnimationControllers.New("controller.animation.weapon.netherite_dual_sword")
	ac.InitialState = "initial"

	// Create a new state named "initial"
	stateInitial := ac.States.New("initial")
	// Adding transitions to default
	stateInitial.Transitions.Add("default", "q.is_item_name_any('slot.weapon.mainhand', 'glowstone:netherite_dual_sword')")
	// Alternatively, you can also do setter
	stateInitial.Transitions.Set([]map[string]string{
		{"default": "q.is_item_name_any('slot.weapon.mainhand', 'glowstone:netherite_dual_sword')"},
		// Some other transitions
	})

	stateDefault := ac.States.New("default")
	stateDefault.Transitions.Add("default", "!q.is_item_name_any('slot.weapon.mainhand', 'glowstone:netherite_dual_sword')")
	stateDefault.Animations.AddString("netherite_dual_sword.passive")
	stateDefault.OnEntry.Add("/say I'm holding Netherite Dual Sword !")
	stateDefault.OnExit.Add("/say I'm no longer holding Netherite Dual Sword!")
}

```
## Load
## Get
# Animation
# Block
# Entity
# Item
# Loot Table
# Manifest
# Recipe