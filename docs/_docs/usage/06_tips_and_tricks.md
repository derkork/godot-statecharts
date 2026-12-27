---
layout: page
title: Tips & Tricks
permalink: /usage/tips-and-tricks
description: "Here you can find tips and tricks that can help you using the plugin."
---

# {{ page.title }}

## Table of Contents
- [Keep state and logic separate](#keep-state-and-logic-separate)
- [Reuse a character scene and its state chart](#reuse-a-character-scene-and-its-state-chart)
- [Remember that events bubble up in the chart tree](#remember-that-events-bubble-up-in-the-chart-tree)
- [Give everything meaningful names](#give-everything-meaningful-names)
- [Use the built-in "Editor Description" feature](#use-the-built-in-editor-description-feature)

## Keep state and logic separate

State charts work best when you keep the state and the logic separate. This means that the state charts should contain all the rules for changing states while your code should only contain the logic that is executed when being in a state or when entering or leaving a state. You should not track the current state in your code, that is the responsibility of the state chart. Also, be aware that there can be multiple active states at the same time, so there is no single "current state" that you can track in your code.

Instead, use the provided state events to trigger logic in your code. Many times you don't even need to write any code. For example if you have a bomb that explodes and you want to play a sound when it enters the _Exploding_ state, you can simply link up the `state_entered` signal of the _Exploding_ state to the `play` function of your audio player.

![Running code when a state is entered.]({{ site.baseurl }}/assets/img/manual/running_code_on_state_entering.png)

If you only want to allow input in certain states, connect the `state_processing` or `state_physics_processing` signals to the same method of your code for all the states where the input is allowed. You can see one example of this in the platformer example, where jumping is only allowed in certain states:

![Running the same code in multiple states]({{ site.baseurl }}/assets/img/manual/running_same_code_in_multiple_states.png)

The way this is set up the code doesn't need to know which states may exist or when you are allowed to jump. The state chart takes care of that and the jumping code is only executed when the state chart is in a state where jumping is allowed.

```gdscript
## Called in states that allow jumping, we process jumps only in these.
func _on_jump_enabled_state_physics_processing(_delta):
	if Input.is_action_just_pressed("ui_accept"):
		velocity.y = JUMP_VELOCITY
		_state_chart.send_event("jump")
```

Or in C#:

```csharp
private void OnJumpEnabledStatePhysicsProcessing(float delta)
{
    if (Input.IsActionJustPressed("ui_accept"))
    {
        velocity.y = JUMP_VELOCITY;
        stateChart.SendEvent("jump");
    }
}
```

## Reuse a character scene and its state chart

If a player and several enemies share movement and animation logic, they can
also share a scene containing a state chart. One way to organise this is to
separate the character (the **pawn**) from the code that decides what it should
do (the **controller**). The player controller reads input, while an enemy
controller might use navigation or its own state chart. Both call the same
methods on their pawn instead of implementing movement twice.

For example, create a reusable `CharacterBody2D` scene with a collision
shape and a visual. Add a `StateChart` named `MovementChart` (mark it as a
scene-unique node). Give the chart a
compound root with three atomic child states: Idle (initial), Walk and Run.
From each state, add transitions to the other two states using the event names
`idle`, `walk` and `run` for their respective destinations. Connect each
state's `state_physics_processing` signal to the corresponding method below.
The pawn does not need to read input or know which controller owns it.

```gdscript
extends CharacterBody2D

@export var walk_speed: float = 100.0
@export var run_speed: float = 200.0

@onready var _chart: StateChart = %MovementChart

var _direction: Vector2 = Vector2.ZERO


func request_motion(direction: Vector2, running: bool) -> void:
	_direction = direction.limit_length(1.0)
	if _direction.is_zero_approx():
		_chart.send_event(&"idle")
	elif running:
		_chart.send_event(&"run")
	else:
		_chart.send_event(&"walk")


func _on_idle_state_physics_processing(_delta: float) -> void:
	velocity = Vector2.ZERO
	move_and_slide()


func _on_walk_state_physics_processing(_delta: float) -> void:
	velocity = _direction * walk_speed
	move_and_slide()


func _on_run_state_physics_processing(_delta: float) -> void:
	velocity = _direction * run_speed
	move_and_slide()
```

A controller calls `request_motion()` with the desired direction and whether
to run, after the pawn is ready. This simple example uses top-down movement;
a platformer might apply gravity or handle jumping in the pawn instead.
Animation and sound can be connected to the state signals in the shared scene
too. Instantiate that scene once for each character so that each character has
its own state chart and runtime state. A controller can have a separate chart
for decisions such as patrolling or chasing, but it does not need to duplicate
the pawn's Idle, Walk and Run states.

## Remember that events bubble up in the chart tree

When you have multiple states that need to react on the same event, you can handle the event in the parent state. For example in the platformer demo, the frog can be in multiple different states while it is airborne.

![Sub-states of the airborne state]({{ site.baseurl }}/assets/img/manual/airborne_substates.png){:class="native-width centered"}

However no matter in which specific airborne state the frog is, once it lands on the ground it always should transition back to the _Grounded_ state. Therefore the transition for handling this has been added to the _Airborne_ state. This way the transition will be taken no matter in which specific airborne state the frog is. Since no sub-state of _Airborne_  (_CoyoteJumpEnabled_, _DoubleJumpEnabled_, _CannotJump_) handles the event, the event will bubble up to the parent state _Airborne_ and the transition will be taken.

## Give everything meaningful names

Because both states and transitions are nodes, it is very easy to rename them in the editor. Use this to provide meaningful names for your states and transitions. This makes it easier to understand what is going on in your state chart and also makes it easier to find the right node in the editor. Transitions should have the event they react on in their name, for example _On Jump_ or _On Attack_.  State names should be descriptive, for example _Grounded_, _Airborne_, _CoyoteJumpEnabled_, _DoubleJumpEnabled_, _CannotJump_. Since you will never type a state name or transition name directly in your code, you can use longer names that are easy to understand.

## Use the built-in "Editor Description" feature

Godot has a very nice built-in comment field named "Editor Description". Use this to write down some thoughts about why a state or transition exists and how it works in conjunction with other states and transitions. This is especially useful when you have a complex state chart with many states and transitions. Just like you write comments for your code, it is a good idea to write comments for your state charts.

![An example of the editor description]({{ site.baseurl }}/assets/img/manual/editor_description.png){:class="native-width centered"}
