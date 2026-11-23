# NORMALS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `normals.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 200`** | **5A** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`200, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 210`** | **5B** | — |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`230, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 215`** | **F.5B** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 220`** | **F.5C** | — |
| └── *`-2, No 2C Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`210, 1`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 221`** | **5C~C** | — |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`430, 1`* | `type = PlaySnd` | Plays sound asset: `220,2` |
| └── *`210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 225`** | **5C** | — |
| └── *`210, 1`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `220, Random % 2` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 230`** | **4C** | — |
| └── *`3001,`* | `type = afterimage` | Executes `afterimage` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`101, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,5` |
| └── *`106, Invul`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`0, el`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`210, 1`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`610, 2`* | `type = varset` | Executes `varset` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 231** |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 231`** | **4[C]** | — |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 232`** | **66B** | — |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `220, Random % 2` |
| └── *`621, 1`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`610, 2`* | `type = varset` | Executes `varset` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, Wallbounce Velocity Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, Wallbounce Type Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 233** |
| **`[Statedef 233`** | **land** | — |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`611,2`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 400`** | **2A** | — |
| └── *`400, 1`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`400, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`400, ChangeState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 410`** | **2B** | — |
| └── *`410, 1`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`410, 4`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 420`** | **2C** | — |
| └── *`-2, No 5C Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`430, 1`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`430, 1`* | `type = PlaySnd` | Plays sound asset: `220,2` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`430, 3`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 440`** | **3C** | — |
| └── *`440, 2`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `440, Random % 3` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 450`** | **6B** | — |
| └── *`210, 1`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`210, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 460`** | **6A** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`200, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 500`** | **assault** | — |
| └── *`500, Set Assault Flag`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`220`* | `type = PlaySnd` | Plays sound asset: `200, 0` |
| └── *`1120, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1120, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1120, Blink blue`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`220`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`220`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`220`* | `type = Velset` | Executes `Velset` routine. |
| └── *`220`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 600`** | **JA** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`600, 1`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`600, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`600, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 51** |
| **`[Statedef 610`** | **JB** | — |
| └── *`610, 2`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `200, Random % 2` |
| └── *`610, Assault HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, Normal HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, Clear Flag on Hit`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 51** |
| **`[Statedef 611`** | **JB-b** | — |
| └── *`610, 2`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`610, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| **`[Statedef 615`** | **JC start** | — |
| └── *`610, 2`* | `type = varset` | Executes `varset` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 620** |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 621** |
| **`[Statedef 620`** | **JC** | — |
| └── *`640, 2`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `220, Random % 2` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`0, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`0, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`640, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| **`[Statedef 621`** | **J[C]** | — |
| └── *`640, 2`* | `type = PlaySnd` | Plays sound asset: `0, 4` |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `440,2` |
| └── *`50, 2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| **`[Statedef 630`** | **J.6C** | — |
| └── *`610, 2`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| **`[Statedef 800`** | **Throw** | — |
| └── *`0, AttackDist`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`800, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,0` |
| └── *`-1, Random Voice`* | `type = PlaySnd` | Plays sound asset: `800, Random % 3` |
| └── *`800, 2`* | `type = ChangeState` | Redirects player to **State 803** |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 801`** | **Throw attack** | — |
| └── *`0, TargetBind`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`-1, Random Voice`* | `type = PlaySnd` | Plays sound asset: `801, Random % 3` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 90% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 84% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, LifeAdd`* | `type = LifeAdd` | Executes `LifeAdd` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, TargetState`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,1` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `669,7` |
| └── *`802, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 802`** | **back throw attack** | — |
| └── *`0, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`0, TargetBind`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`0, PosAdd`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`-1, Random Voice`* | `type = PlaySnd` | Plays sound asset: `801, Random % 3` |
| └── *`1000, LifeAdd`* | `type = LifeAdd` | Executes `LifeAdd` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, TargetState`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `669,6` |
| └── *`802, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 821`** | **Custom Move/State** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `820, Random % 4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `672,0` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `672,0` |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`230, 3`* | `type = SelfState` | Executes `SelfState` routine. |

***
[<-Back to Wiki Home](Home)
