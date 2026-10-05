# DAMAGE STATES — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Damage states.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 5000`** | **Stand get-hit (shaking)** | — |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5000, Random % 7` |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` |
| └── *`5000, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5000, 6`* | `type = ChangeState` | Redirects player to **State 5001** (*Stand get-hit (knocked back)*) |
| └── *`5000, 7`* | `type = ChangeState` | Redirects player to **State 5030** |
| **`[Statedef 5011`** | **Crouch get-hit (knocked back)** | — |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5000, Random % 7` |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` |
| └── *`5011, 1`* | `type = velset` | Executes `velset` routine. |
| └── *`friction cancel`* | `type = veladd` | Executes `veladd` routine. |
| └── *`5011, 3`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5011, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5011, 5`* | `type = DefenceMulSet` | Executes `DefenceMulSet` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5011, 6`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 5020`** | **Air get-hit (shaking)** | — |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5000, Random % 7` |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` |
| └── *`5020, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5030** |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5025** (*Flip-Out*) |
| **`[Statedef 5070`** | **Tripped get-hit (shaking)** | — |
| └── *`400, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5070,0` |
| └── *`5070, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5070, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5070, 2`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5202`** | **Backroll** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `5210, Random % 4` |
| └── *`5120, 1a`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 1b`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`5120, 3`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5120, 6`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5120, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5210`** | **Air get-hit (fall recovery in air)** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `5210, Random % 4` |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5210, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`5210, 2`* | `type = Turn` | Executes `Turn` routine. |
| └── *`5210, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5210, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5210, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5210, 5`* | `type = ChangeState` | Redirects player to **State 52** (*Jump land*) |
| **`[Statedef 5220`** | **Wall Bounce Shake** | — |
| └── *`5220, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` (*value = pos y*) |
| └── *`5220, State`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5222`** | **Wall Bounce Stick** | — |
| └── *`1200, Shake Screen`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`5222, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`5222, Pos`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`5222, Stop moving`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`400, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5070,0` |
| └── *`1027, No scroll`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`1027, Spark`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5222, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1027, Sound`* | `type = PlaySnd` | Plays sound asset: `F7,0` |
| └── *`5222, State`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5227`** | **Wall Slide - Hit Wall** | — |
| └── *`0, MapSet`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5232, Stop moving`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`5232, Spark`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5232, Anim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5232, Sound`* | `type = PlaySnd` | Plays sound asset: `F7,0` |
| └── *`1027, State`* | `type = ChangeState` | Redirects player to **State 5228** |
| **`[Statedef 5230`** | **Wall Stick - Shake** | — |
| └── *`5230, Anim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1025, State`* | `type = ChangeState` | Redirects player to **State 5231** |
| **`[Statedef 5250`** | **tumble** | — |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelMul`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5000, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5000, 6`* | `type = ChangeState` | Redirects player to **State 5001** (*Stand get-hit (knocked back)*) |
| └── *`0, ChangeState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5255`** | **Ground Bounce Shake** | — |
| └── *`1, 0`* | `type = PlaySnd` | Plays sound asset: `5001, Random % 6` |
| └── *`5020, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5256** |

***
[<-Back to Wiki Home](Home)
