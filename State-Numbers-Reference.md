# States Numbers Reference

This page documents MUGEN/Ikemen GO state conventions alongside custom additions for the project.

## System Background Loops
These run constantly in the background to process inputs, timer, and custom global logic. They do NOT have associated animations.

| State Number | Name | Description |
| :--- | :--- | :--- |
| **`[Statedef -1]`** | Command Input Handler | Reads keyboard/controller input and translates into move triggers. |
| **`[Statedef -2]`** | Constant Background Loop | Runs every single frame regardless of current state. |
| **`[Statedef -3]`** | Persistent State Loop | Runs every frame *unless* the character is trapped in a custom enemy `p2stateno` state. |

---

## Standard Actions & Movement (0 - ...)
Basic locomotion, neutral stances

| State Range | Action | Notes / Sub-States |
| :--- | :--- | :--- |
| **`0`** | Stand | Default neutral standing idle state. Clears temporary combo variables. |
| **`10 - 12`** | Crouching States | Includes Stand-to-Crouch (`10`), Crouching Idle (`11`), and Crouch-to-Stand (`12`). |
| **`20`** | Walk | Handles both forward and backward walking physics using `holdfwd`/`holdback` command checks. |
| **`40`** | Jump Start (Squat) | Jump pre-jump frames. Sets the `JC` (Jump Cancel) map to 0 and evaluates the `NeutralJump` map status. |
| **`45 - 46`** | Air Jumping | AirJump Start (`45`), Air Jump Up (`46`). Directly *decreases* the `DoubleJump` map capacity by 1. |