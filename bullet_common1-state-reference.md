# BULLET_COMMON1 — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Bullet_common1.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 0`** | **Stand** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, 3`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1, (var(1)-1)+(10*(helper(9999),var(56)))` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`0, 4`* | `type = ChangeState` | Redirects player to **State 5400** |
| **`[Statedef 10`** | **Stand to Crouch** | — |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 21** |
| └── *`10, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`10, 2`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 11`** | **Crouching** | — |
| └── *`11, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 5400** |
| **`[Statedef 12`** | **Crouch to Stand** | — |
| └── *`12, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 20`** | **Walk** | — |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 21** |
| └── *`20, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`20, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 21`** | **AI Walk** | — |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 120** |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 40`** | **Jump Start** | — |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 21** |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`40, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`45, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`45, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 41`** | **AI Jump Start (610)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 43`** | **AI Jump Start (Guard)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 44`** | **AI Jump Start (Air Dash Forward)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 45`** | **Air Jump Start** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 5`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`45, 7`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 50`** | **Jump Up** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 45** |
| └── *`50, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`50, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`50, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, 3`* | `type = ChangeAnim` | anim + 3 |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `50, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `43, var(1)+(10*(helper(9999),var(56)))` |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| **`[Statedef 51`** | **Jump Down** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 45** |
| └── *`50, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`50, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`50, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5, var(2)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 52`** | **Jump Land** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2`* | `type = ChangeState` | Redirects player to **State 120** |
| └── *`52, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`52, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 100`** | **Dash (Forward)** | — |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 101** |
| **`[Statedef 101`** | **Dash Stop (Forward)** | — |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 105`** | **Dash (Backward)** | — |
| └── *`105, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `105, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`105, 3`* | `type = ChangeState` | Redirects player to **State 106** |
| **`[Statedef 106`** | **Dash Land (Backward)** | — |
| └── *`106, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`106, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`106, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 120`** | **Guard (Start)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`120, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`120, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 5`* | `type = ChangeState` | Redirects player to **State 130 + (statetype = C) + (statetype = A)*2** |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`120, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 130`** | **Stand Guard (Guarding)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`130, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`130, Hi to Lo`* | `type = ChangeState` | Redirects player to **State 131** |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`130, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 131`** | **Crouch Guard (Guarding)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`131, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`131, Lo to Hi`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`130, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 132`** | **Air Guard (Guarding)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`132, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`132, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`132, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`132, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`132, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`132, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`132, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 140`** | **Guard (End)** | — |
| └── *`140, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`140, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 5`* | `type = ChangeState` | Redirects player to **State (statetype = C)*11 + (statetype = A)*51** |
| **`[Statedef 150`** | **Stand Guard Hit (Shaking)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`150, 0`* | `type = ChangeState` | Redirects player to **State 154** |
| └── *`150, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`150, 3`* | `type = ChangeState` | Redirects player to **State 151 + 2*(command = "holddown")** |
| └── *`150, 3`* | `type = ChangeState` | Redirects player to **State 151 + 2*(fvar(38) = 1)** |
| └── *`150, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`150, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| **`[Statedef 151`** | **Stand Guard Hit 2 (Knocked back)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`151, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`151, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`151, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`151, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`151, 4`* | `type = ChangeState` | Redirects player to **State 130** |
| **`[Statedef 152`** | **Crouch Guard Hit (Shaking)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`152, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`152, 3`* | `type = ChangeState` | Redirects player to **State 151 + 2*(command = "holddown")** |
| └── *`152, 3`* | `type = ChangeState` | Redirects player to **State 151 + 2*(fvar(38) = 1)** |
| └── *`152, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`152, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| **`[Statedef 153`** | **Crouch Guard Hit 2 (Knocked back)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`153, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`153, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`153, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`153, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`CtrlS, 1`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`153, 4`* | `type = ChangeState` | Redirects player to **State 131** |
| **`[Statedef 154`** | **Air Guard Hit (Shaking)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`154, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`154, 2`* | `type = ChangeState` | Redirects player to **State 155** (*AGUARDHIT2*) |
| **`[Statedef 155`** | **Air Guard Hit 2 (Knocked away)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`155, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`155, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`155, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`155, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`155, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`155, 6`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 901`** | **AI High Jump** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 3` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 41** |
| **`[Statedef 5000`** | **Hit Shake (Ground)** | — |
| └── *`5000, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 2`* | `type = ChangeAnim` | 5030 |
| └── *`5000, 3`* | `type = ChangeAnim` | 5047 + GetHitVar(animtype) ;5051 - 4 + type |
| └── *`5000, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5000, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5000, 6`* | `type = ChangeState` | Redirects player to **State 5001** (*HITG_SLIDE*) |
| └── *`5000, 7`* | `type = ChangeState` | Redirects player to **State 5030** |
| **`[Statedef 5001`** | **Hit Slide (Ground)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5001, 2`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5001, 3`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5001, 4`* | `type = DefenceMulSet` | Executes `DefenceMulSet` routine. |
| └── *`5001, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5010`** | **Hit Shake (Crouch)** | — |
| └── *`5010, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 2`* | `type = ChangeAnim` | 5030 |
| └── *`5000, 3`* | `type = ChangeAnim` | 5047 + GetHitVar(animtype) ;5051 - 4 + type |
| └── *`5010, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5010, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5010, 6`* | `type = SelfState` | HITC_SLIDE |
| └── *`5010, 7`* | `type = ChangeState` | Redirects player to **State 5030** |
| **`[Statedef 5011`** | **Hit Slide (Crouch)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5011, 2`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5011, 3`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5011, 4`* | `type = DefenceMulSet` | Executes `DefenceMulSet` routine. |
| └── *`5011, 5`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 5020`** | **Hit Shake (Air)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5020, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | 5030 |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5030** |
| **`[Statedef 5030`** | **Hit Up (Air) (Initial going up)** | — |
| └── *`5030, 1`* | `type = VelAdd` | Gravity |
| └── *`5030, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5030, 3`* | `type = ChangeState` | Redirects player to **State 5050** (*5040 ;HITA_RECOV*) |
| └── *`5030, 4`* | `type = ChangeState` | Redirects player to **State 5050** (*HITA_FALL*) |
| └── *`5030, 5`* | `type = ChangeState` | Redirects player to **State 5035** (*HITA_UP (transition)*) |
| **`[Statedef 5035`** | **Hit Up Transition (Air Transition)** | — |
| └── *`5035, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5035, 2`* | `type = VelAdd` | type = ChangeState |
| └── *`5035, 4`* | `type = ChangeState` | Redirects player to **State 5050** (*HITA_FALL*) |
| **`[Statedef 5040`** | **Hit Recovery (Air; Recovering in air, not falling)** | — |
| └── *`5040, 1`* | `type = ChangeState` | Redirects player to **State 5050** |
| └── *`5040, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5040, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`5040, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5040, 5`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5040, 6`* | `type = ChangeState` | Redirects player to **State 52** (*JUMPLAND*) |
| **`[Statedef 5050`** | **Hit Fall (Air; Knocked up, falling)** | — |
| └── *`5050, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 3`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5210** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5211** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5212** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 5`* | `type = SelfState` | HIT_BOUNCE |
| **`[Statedef 5070`** | **Hit Trip (Shaking)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5070, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5070, 2`* | `type = SelfState` | ChangeState |
| **`[Statedef 5071`** | **Hit Trip 2 (Fall through air)** | — |
| └── *`5071, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5071, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5071, 3`* | `type = ChangeState` | Redirects player to **State 5100** |
| **`[Statedef 5080`** | **Hit Shake (Lie Down)** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | 5030 |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5081** |
| **`[Statedef 5081`** | **Hit Slide (Lie Down)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`5030, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5035, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5035, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5035, 4`* | `type = ChangeState` | Redirects player to **State 5082** |
| **`[Statedef 5082`** | **Hit Fall (Air; Knocked up, falling)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`5050, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 3`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5210** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 4`* | `type = ChangeState` | Executes `ChangeState` routine. |
| └── *`5050, 4`* | `type = ChangeState` | Executes `ChangeState` routine. |
| └── *`5050, 5`* | `type = ChangeState` | Redirects player to **State 5100** (*HIT_BOUNCE*) |
| **`[Statedef 5100`** | **Hit Bounce (Hit ground)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitB, 1`* | `type = HitBy` | type = VelSet |
| └── *`5100, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`5100, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5100, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5100, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5100, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5100, 7`* | `type = VelMul` | value = 5110 ;HIT_LIEDOWN |
| └── *`5100, 9`* | `type = HitFallDamage` | Executes `HitFallDamage` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` (*type = PosFreeze*) |
| └── *`5100, 12`* | `type = ChangeState` | Redirects player to **State 5101** |
| **`[Statedef 5101`** | **Hit Bounce (Bounce into air)** | — |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`5101, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5101, 2`* | `type = ChangeAnim` | type = PosSet |
| └── *`5101, 6`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5101, 7`* | `type = ChangeState` | Redirects player to **State 5110** |
| **`[Statedef 5110`** | **Hit Lie Down** | — |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5110, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`5110, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 4`* | `type = HitFallDamage` | Executes `HitFallDamage` routine. |
| └── *`5110, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5110, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5110, 7`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5110, 8`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 9`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 10`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 11`* | `type = ChangeState` | Redirects player to **State 5150** |
| └── *`5110, 12`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5110, 13`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5110, 14`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 5120** |
| **`[Statedef 5120`** | **Hit Get Up** | — |
| └── *`StateTypeS`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 1a`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 1b`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 2`* | `type = VelSet` | type = HitFallSet |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5120, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5121, var(1)+(10*(helper(9999),var(56)))` |
| └── *`5120, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5150`** | **Hit Lie Dead** | — |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 5`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 6`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5150, 7`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`FallEnvS, 1`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5150, 8`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 5500`** | **Continue?** | — |
| └── *`5500, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 5900`** | **Initialize (At the start of the round)** | — |
| └── *`5900, 1`* | `type = VarRangeSet` | Executes `VarRangeSet` routine. |
| └── *`5900, 2`* | `type = VarRangeSet` | Executes `VarRangeSet` routine. |
| └── *`5900, 3`* | `type = RemapPal` | Executes `RemapPal` routine. |
| └── *`5900, 4`* | `type = ChangeState` | Redirects player to **State 190** |

***
[<-Back to Wiki Home](Home)
