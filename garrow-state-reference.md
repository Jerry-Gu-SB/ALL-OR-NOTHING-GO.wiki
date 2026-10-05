# GARROW — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Garrow.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef -3`** | **States that are executed when in self's state file (use statedef -3)** | — |
| └── *`-3, Landing Sound`* | `type = PlaySnd` | Plays sound asset: `40, 0` |
| **`[Statedef 170`** | **Custom Move/State** | — |
| └── *`170, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 180`** | **Win state decider** | — |
| └── *`180, ChangeState`* | `type = ChangeState` | Redirects player to **State 181** |
| **`[Statedef 181`** | **Custom Move/State** | — |
| └── *`181, 1`* | `type = playsnd` | Plays sound asset: `180, ifelse(Random < 500, 0, 1)` |
| └── *`181, AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| **`[Statedef 190`** | **==================================================** | — |
| └── *`190, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`191, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`191, Say 1st if P1`* | `type = varset` | Executes `varset` routine. |
| └── *`191, Say 1st if P1 release`* | `type = varset` | Executes `varset` routine. |
| └── *`191, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`191, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`190, Voice`* | `type = PlaySnd` | Plays sound asset: `190,0` |
| **`[Statedef 195`** | **Taunt** | — |
| └── *`181, 1`* | `type = playsnd` | Plays sound asset: `180, 0` |
| └── *`195, 2`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1000`** | **you HitDefs.** | — |
| └── *`1000, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1000, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1000, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1000, 4`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1000, 5`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1000, 6`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1000, 6`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1010`** | **CNS difficulty: medium** | — |
| └── *`1010, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1010, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1010, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1010, 4`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1010, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1010, 6`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1010, 7`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1010, 8`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1020`** | **palette effects as well as after-image effects.** | — |
| └── *`1020, Friction`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`1020, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1020, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1020, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1020, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1020, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1020, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1020, 4`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1020, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1020, 6`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1020, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1025`** | **See State 1020 for details** | — |
| └── *`1025, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1025, State`* | `type = ChangeState` | Redirects player to **State 1026** |
| **`[Statedef 1026`** | **(a custom gethit state)** | — |
| └── *`1026, Velocity`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`1026, Gravity`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1026, No scroll`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`1026, Hit wall`* | `type = ChangeState` | Redirects player to **State 1027** |
| └── *`1026, Hit ground`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 1027`** | **(a custom gethit state)** | — |
| └── *`1027, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`1027, Pos`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1027, Stop moving`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`1027, No scroll`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`1027, Spark`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1027, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1027, Sound`* | `type = PlaySnd` | Plays sound asset: `F7,0` |
| └── *`1027, State`* | `type = ChangeState` | Redirects player to **State 1028** |
| **`[Statedef 1028`** | **(a custom gethit state)** | — |
| └── *`1028, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`1028, Vel Y`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1028, Vel X`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1028, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`1028, Gravity`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1028, Anim 5050`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`1028, Anim 5052`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`1028, Anim 5060`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`1028, Anim 5062`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`1028, Hit ground`* | `type = SelfState` | has KFM starting on the ground (note that type = S in the Statedef). |
| **`[Statedef 1050`** | **states.** | — |
| └── *`1050, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`1050, 2`* | `type = null` | PosAdd |
| └── *`1050, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1050, 4`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1050, 5`* | `type = ChangeState` | Redirects player to **State 1051** (*6 pixels/tick upwards. Since this is an aerial state, the type is set*) |
| **`[Statedef 1051`** | **hitdefpersist, the HitDef will be turned off between state changes.** | — |
| └── *`1051, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1051, 2`* | `type = ChangeState` | Redirects player to **State 1055** |
| └── *`1051, 3`* | `type = ChangeState` | Redirects player to **State 1052** |
| **`[Statedef 1052`** | **level. That is what controller 1052,1 is for.** | — |
| └── *`1052, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1052, 2`* | `type = PlaySnd` | Plays sound asset: `40, 0` |
| └── *`1052, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`1052, 4`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1052, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1055`** | **Kung Fu Knee - kick** | — |
| └── *`1055, 1`* | `type = PlaySnd` | Plays sound asset: `100,0` |
| └── *`1055, 2`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1055, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1055, 4`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1055, 5`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1055, 6`* | `type = ChangeState` | Redirects player to **State 1056** |
| **`[Statedef 1056`** | **Kung Fu Knee - land from kick** | — |
| └── *`1056, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1056, 2`* | `type = PlaySnd` | Plays sound asset: `40, 0` |
| └── *`1056, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1060`** | **Strong Kung Fu Knee** | — |
| └── *`1060, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`1060, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1060, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1060, 4`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1060, 5`* | `type = ChangeState` | Redirects player to **State 1061** |
| **`[Statedef 1061`** | **Strong Kung Fu Knee - jump** | — |
| └── *`1061, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1061, 2`* | `type = ChangeState` | Redirects player to **State 1055** |
| └── *`1061, 3`* | `type = ChangeState` | Redirects player to **State 1052** |
| **`[Statedef 1070`** | **the kick).** | — |
| └── *`1070, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1070, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1070, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1070, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`1070, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1070, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1070, 4`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1070, 5`* | `type = ChangeState` | Redirects player to **State 1071** |
| **`[Statedef 1071`** | **Fast Kung Fu Knee - jump** | — |
| └── *`1071, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1071, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1071, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1071, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1071, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1071, 4`* | `type = ChangeState` | Redirects player to **State 1075** |
| └── *`1071, 5`* | `type = ChangeState` | Redirects player to **State 1052** |
| **`[Statedef 1075`** | **Fast Kung Fu Knee - kick** | — |
| └── *`1075, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1075, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1075, 1`* | `type = PlaySnd` | Plays sound asset: `100,0` |
| └── *`1075, 2`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1075, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1075, 4`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1075, 5`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1075, 6`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1075, 7`* | `type = ChangeState` | Redirects player to **State 1056** |
| **`[Statedef 1200`** | **move look stronger.** | — |
| └── *`1200, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1200, Width 1`* | `type = Width` | Executes `Width` routine. |
| └── *`1200, Width 2`* | `type = Width` | Executes `Width` routine. |
| └── *`1200, Shake Screen`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1200, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1210`** | **CNS difficulty: easy** | — |
| └── *`1210, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1210, Width 1`* | `type = Width` | Executes `Width` routine. |
| └── *`1210, Width 2`* | `type = Width` | Executes `Width` routine. |
| └── *`1210, Shake Screen`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1210, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1220`** | **CNS difficulty: easy** | — |
| └── *`1220, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1220, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1220, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1220, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1220, Width 1`* | `type = Width` | Executes `Width` routine. |
| └── *`1220, Width 2`* | `type = Width` | Executes `Width` routine. |
| └── *`1220, Shake Screen`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1220, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1220, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1400`** | **CNS difficulty: easy** | — |
| └── *`1400, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1400, Friction`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`1400, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1400, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1400, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1400, 5`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1400, 6`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1410`** | **CNS difficulty: easy** | — |
| └── *`1410, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1410, Friction`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`1410, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1410, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1410, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1410, 5`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1410, 6`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1420`** | **CNS difficulty: easy** | — |
| └── *`1420, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1420, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1420, Blink Yellow`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1420, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`1420, Friction`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`1420, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1420, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1420, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1420, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1420, 5`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`1420, 6`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3000`** | **trigger on two animation elements.** | — |
| └── *`3000, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`3000, Super A`* | `type = SuperPause` | Executes `SuperPause` routine. |
| └── *`3000, Super B`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`3000, Super C`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`3000, Super D`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`3000, Super E`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`3000, 1`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`3000, 2`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`3000, 3`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`3000, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3000, 4`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`3000, 5`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`3000, 6`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`3000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3050`** | **up longer for a dramatic effect.** | — |
| └── *`3050, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`3050, Super A`* | `type = SuperPause` | Executes `SuperPause` routine. |
| └── *`3050, Super B`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`3050, Super C`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`3050, Super D`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`3050, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`3050, 2`* | `type = HitDef` | Make p2 use "Up" type animation on hit |
| └── *`3050, 4`* | `type = ChangeState` | Redirects player to **State 3051** |
| └── *`3050, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3051`** | **longer, then changes back to his idle stand state.** | — |
| └── *`3051, 1`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`3051, 2`* | `type = ChangeState` | Redirects player to **State 0** |

***
[<-Back to Wiki Home](Home)
