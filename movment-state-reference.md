# MOVMENT — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `movment.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 100`** | **Run forward** | — |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, Build Meter`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`101, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,5` |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 101** |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 101** |
| **`[Statedef 101`** | **Run Stop** | — |
| └── *`100, 1`* | `type = playsnd` | Plays sound asset: `101,0` |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 2`* | `type = ctrlset` | Executes `ctrlset` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 105`** | **Backdash** | — |
| └── *`106, Invul`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`101, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,5` |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, VelAdd`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 106** |
| **`[Statedef 106`** | **Backdash land** | — |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S5,1` |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5220`** | **Wall Bounce Shake** | — |
| └── *`5220, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` (*value = pos y*) |
| └── *`5220, State`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5227`** | **Wall Slide - Hit Wall** | — |
| └── *`0, MapSet`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5232, Stop moving`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`5232, Spark`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5232, Anim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5232, Sound`* | `type = PlaySnd` | Plays sound asset: `F7,0` |
| └── *`1027, State`* | `type = ChangeState` | Redirects player to **State 5228** |
| **`[Statedef 5230`** | **Custom Move/State** | — |
| └── *`5230, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1025, State`* | `type = ChangeState` | Redirects player to **State 5231** |
| **`[Statedef 5255`** | **Ground Bounce Shake** | — |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` |
| └── *`5020, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5256** |

***
[<-Back to Wiki Home](Home)
