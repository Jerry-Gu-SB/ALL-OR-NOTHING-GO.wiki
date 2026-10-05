# BULLET_BB — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Bullet_BB.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 110`** | **Air Dash (Forward)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `110, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 4` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 111** |
| **`[Statedef 111`** | **Air Dash End (Forward)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 115`** | **Air Dash (Backward)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `115, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 5` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 116** |
| **`[Statedef 116`** | **Air Dash End (Backward)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 170`** | **Lose by Time Over** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `170, var(1)+(10*(helper(9999),var(56)))` |
| **`[Statedef 175`** | **Draw Game (Time Over)** | — |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 170** |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 180`** | **Win Selection** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 189** |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`180, 2`* | `type = ChangeState` | Redirects player to **State 181** |
| └── *`180, 2`* | `type = ChangeState` | Redirects player to **State 182** |
| └── *`180, 2`* | `type = ChangeState` | Redirects player to **State 183** |
| **`[Statedef 181`** | **Round Win** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `180, var(1)+(10*(helper(9999),var(56)))` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| **`[Statedef 182`** | **Match Win 1** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `181, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 1` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| **`[Statedef 183`** | **Match Win 2** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `182, var(1)+(10*(helper(9999),var(56)))` |
| **`[Statedef 189`** | **Match Win (Hard Kill Bringer)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `189, var(1)+(10*(helper(9999),var(56)))` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| **`[Statedef 190`** | **Intro Selection** | — |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`190, 2`* | `type = ChangeState` | Redirects player to **State 191** |
| └── *`190, 2`* | `type = ChangeState` | Redirects player to **State 192** |
| **`[Statedef 191`** | **Intro 1** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `190, 0+(var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `190, 1+(var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 2` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 192`** | **Intro 2** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `191, 0+(var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `191, 1+(var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 3` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 195`** | **Taunt** | — |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `195, var(1)+(10*(helper(9999),var(56)))` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 811`** | **810 Camera Helper** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 890`** | **Ground Throw Rejection** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `152, var(1)+(10*(helper(9999),var(56)))` |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 891`** | **Ground Throw Rejected** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `153, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 0` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 895`** | **Air Throw Rejection** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `152, var(1)+(10*(helper(9999),var(56)))` |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 896`** | **Air Throw Rejected** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `153, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 0` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 900`** | **High Jump** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 3` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 40** |
| **`[Statedef 920`** | **Guard Break Shake** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `920, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State ifelse(statetype = A, 922, 921)** |
| **`[Statedef 921`** | **Guard Break Slide** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | anim = 5007 |
| **`[Statedef 922`** | **Guard Break Air Slide** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 923** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 923`** | **Guard Break Air Wallbounce Bind** | — |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 924** |
| **`[Statedef 924`** | **Guard Break Air Wallbounce Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 1352`** | **1350 Camera Helper** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PlayP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 2000`** | **Assault Counter** | — |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2000, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 3` |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2001`** | **Assault Counter Helper** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`BindToP, 1`* | `type = BindToParent` | Executes `BindToParent` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 2200`** | **Rapid Cancel (Ground)** | — |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `6000, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `306, 11` |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2210`** | **(Air) Rapid Cancel** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `6000, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `306, 11` |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 2400`** | **Overdrive** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 10` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2405`** | **Overdrive Cancel** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 10` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2410`** | **(Air) Overdrive** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 10` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 2415`** | **(Air) Overdrive Cancel** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 10` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 2500`** | **Burst (Start)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `2500, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 2510** (*2501*) |
| **`[Statedef 2501`** | **Burst (Shake)** | — |
| └── *`HitOverR, 1`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 2510** |
| **`[Statedef 2505`** | **Burst Helper** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `6000, 1` |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 2510`** | **Burst (End)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `306, 10` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 5200`** | **Ground Recovery (Neutral)** | — |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5201, 4`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5200, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 5205`** | **Ground Recovery (Forward)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5205, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 5206`** | **Ground Recovery (Backward)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5205, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 5207`** | **Recovery Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 5210`** | **Air Recovery (Neutral)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5210, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 45** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 5211`** | **Air Recovery (Forward)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5211, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 45** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 5212`** | **Air Recovery (Backward)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5212, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 45** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 5400`** | **Hit Stagger (Shake)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 5401** |
| **`[Statedef 5401`** | **Hit Stagger (Slide)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeState, 1`* | `type = ChangeState` | Redirects player to **State 5100** |
| **`[Statedef 5402`** | **Hit Stagger (Fall)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 5405** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State ifelse(alive, 5110, 5150)** |
| **`[Statedef 5402`** | **Hit Stagger (Fall)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State ifelse(alive, 5110, 5150)** |
| **`[Statedef 5405`** | **Hit Stagger (Recovery)** | — |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5405, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 15` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 6600`** | **Guard Break Helper** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `306, 1` |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 6602`** | **6600 Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 6603`** | **6600 Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 6605`** | **6600 Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`AngleS, 1`* | `type = AngleSet` | Executes `AngleSet` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7150`** | **Barrier** | — |
| └── *`ParentVarS, 1`* | `type = ParentVarSet` | Executes `ParentVarSet` routine. |
| └── *`ParentVarA, 1`* | `type = ParentVarAdd` | Executes `ParentVarAdd` routine. |
| └── *`ParentVarA, 1`* | `type = ParentVarAdd` | Executes `ParentVarAdd` routine. |
| └── *`BindToR, 1`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`BindToR, 1`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7151`** | **Barrier Pushback** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | NA, SA, HA, NT, ST, HT |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7230`** | **Counter** | — |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `6000, 1 + floor(root,fvar(6))` |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7500`** | **Lock-On Helper** | — |
| └── *`BindToR`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`AngleS, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`AppendToC, 1`* | `type = DisplayToClipboard` | Executes `DisplayToClipboard` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7502`** | **Lock-On Target** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7503`** | **Lock-On Target Fade** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PalF, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7505`** | **Power Up Helper** | — |
| └── *`BindToR`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 20188`** | **Camera Helper (Left)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 20189`** | **Camera Helper (Right)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |

***
[<-Back to Wiki Home](Home)
