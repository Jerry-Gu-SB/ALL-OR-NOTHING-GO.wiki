# NORMALS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Normals.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef -1`** | **Custom Move/State** | — |
| └── *`-1, Random Voice`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`-1, Play Voice`* | `type = PlaySnd` | Plays sound asset: `800,var(0)` |
| **`[Statedef 200`** | **5A** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`200, Sound`* | `type = PlaySnd` | Plays sound asset: `200, Random % 3` |
| └── *`200, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 209`** | **5B start** | — |
| └── *`610, 2`* | `type = varset` | Executes `varset` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 210** |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 211** |
| **`[Statedef 210`** | **5B** | — |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`210, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `600, Random % 3` |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`210, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`210, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 211`** | **5[B]** | — |
| └── *`210, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`211, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `210,1` |
| └── *`50, 2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1,`* | `type = PlaySnd` | Plays sound asset: `220, 1` |
| └── *`100, 1`* | `type = playsnd` | Plays sound asset: `101,0` |
| └── *`211, 2`* | `type = PlaySnd` | Plays sound asset: `0, 5` |
| └── *`1,`* | `type = PlaySnd` | Plays sound asset: `3002,1` |
| └── *`211, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`211, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 0** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 215`** | **f.5B** | — |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `600, Random % 3` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`210, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`210, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 220`** | **f.5C** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`200, Sound`* | `type = PlaySnd` | Plays sound asset: `200, Random % 3` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 225`** | **5C** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`-2, Remove Effect`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 230`** | **66A** | — |
| └── *`700, True Dash Attack Flash`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`0, Vel`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`230, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 231`** | **\> 66AA** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`210, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`200, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`230, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 232`** | **..\> 66AAA** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`210, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`200, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`230, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 233`** | **....\> 66AAAA** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`210, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`200, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`230, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`240, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 240`** | **66B** | — |
| └── *`700, True Dash Attack Flash`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,2` |
| └── *`0,`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`210, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`220, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0,`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, Pick Random`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`0`* | `type = PlaySnd` | Plays sound asset: `320,var(0)` |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`3000,`* | `type = envshake` | Executes `envshake` routine. |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,7` |
| └── *`1200, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 4`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 400`** | **2A** | — |
| └── *`400, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`200, Sound`* | `type = PlaySnd` | Plays sound asset: `200, Random % 3` |
| └── *`-2, Starter Level`* | `type = MapSet` | Light Starter |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 85% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`400, ChangeState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 410`** | **2B** | — |
| └── *`410, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`410, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `410,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`410, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`410, ChangeState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 440`** | **Sweep** | — |
| └── *`440, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`440, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`440, ChangeState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 500`** | **assault** | — |
| └── *`1120, Afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`1120, Afterimage`* | `type = AfterImageTime` | Executes `AfterImageTime` routine. |
| └── *`1120, Blink blue`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`220`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`220`* | `type = PlaySnd` | Plays sound asset: `200, 0` |
| └── *`220`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`220`* | `type = Velset` | Executes `Velset` routine. |
| └── *`220`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 600`** | **j.A** | — |
| └── *`620, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,5` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `610, ifelse(Random < 500, 0, 1)` |
| └── *`620, VarSet`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 70% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`600, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 50** |
| **`[Statedef 610`** | **j.B** | — |
| └── *`600, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `600, ifelse(Random < 500, 0, 1)` |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`630, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 51** |
| **`[Statedef 615`** | **j.C** | — |
| └── *`600, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`180, Random Sound`* | `type = PlaySnd` | Plays sound asset: `600, ifelse(Random < 500, 0, 1)` |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`610, 3`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, 2`* | `type = ModifyHitDef` | Executes `ModifyHitDef` routine. |
| └── *`600, 3`* | `type = changestate` | Redirects player to **State 51** |
| **`[Statedef 620`** | **j.2C** | — |
| └── *`610, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`0, Vel`* | `type = veladd` | Executes `veladd` routine. |
| └── *`0, Vel`* | `type = veladd` | Executes `veladd` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`630, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 621** |
| **`[Statedef 621`** | **Heavy Splat** | — |
| └── *`611, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`611, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`611, Pos Set`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`620, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `1,6` |
| └── *`611,2`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 630`** | **Custom Move/State** | — |
| └── *`630, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`630, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`630, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| **`[Statedef 640`** | **Custom Move/State** | — |
| └── *`640, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,4` |
| └── *`640, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`640, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| **`[Statedef 650`** | **Custom Move/State** | — |
| └── *`650, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,5` |
| └── *`650, VarSet`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`610, 音を鳴らす`* | `type = PlaySnd` | Plays sound asset: `20,3` |
| └── *`610, 音を鳴らす`* | `type = PlaySnd` | Plays sound asset: `10,15` |
| └── *`650, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`650, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`650, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| **`[Statedef 670`** | **6A** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`0, Random Sound`* | `type = PlaySnd` | Plays sound asset: `670, Random % 3` |
| └── *`200, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 100% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 85% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Jump Cancel`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 700`** | **3C Attempt** | — |
| └── *`700, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`200, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 3` |
| └── *`700, 2`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 710`** | **3C HIT** | — |
| └── *`710, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`710, Deal Damage`* | `type = TargetLifeAdd` | Executes `TargetLifeAdd` routine. |
| └── *`710`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1611, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`710, ThrowAftermath Traansition`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`710, Cancel Window`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`710, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 720`** | **3C VICTIM TRANSITION** | — |
| └── *`720, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`720, 2: StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| **`[Statedef 721`** | **3C AFTERMATH** | — |
| └── *`721, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`721, 4`* | `type = SelfState` | Crumple |
| **`[Statedef 801`** | **Throw attack** | — |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, Starter Level`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-2, P1 Value Set`* | `type = MapSet` | 90% Starting DMG |
| └── *`-2, P2 Value Set`* | `type = MapSet` | 84% DMG For next hit |
| └── *`-2, P2 Accumulation - Scale`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, TargetState`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,1` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `810,0` |
| └── *`802, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 802`** | **back throw attack** | — |
| └── *`0, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`0, PosAdd`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`0, TargetBind`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`0`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, TargetState`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `810,0` |
| └── *`802, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 820`** | **Throw Tech** | — |
| └── *`-3, ThrowTech Announcer`* | `type = PlaySnd` | Plays sound asset: `7411, (0+(Random%2))` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `F6,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `F6,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `672,0` |
| └── *`0, Explod`* | `type = Explod` | p2,front,back,left,right |
| └── *`1200, Shake Screen`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`0, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`0, TargetState`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`230, 3`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 821`** | **Custom Move/State** | — |
| └── *`0, Random Voice`* | `type = PlaySnd` | Plays sound asset: `820, Random % 4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `672,0` |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`230, 3`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 840`** | **Air Grab** | — |
| └── *`840, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`840, Drag Reverse`* | `type = ChangeState` | Redirects player to **State 842** |
| └── *`840, Drag Normal`* | `type = ChangeState` | Redirects player to **State 841** |
| **`[Statedef 841`** | **Air Grab Drag** | — |
| └── *`841, 0`* | `type = TargetFacing` | Executes `TargetFacing` routine. |
| └── *`841, Voice Line`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`841, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`841, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`841,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`841, Vel`* | `type = veladd` | Executes `veladd` routine. |
| └── *`841`* | `type = ChangeState` | Redirects player to **State 851** |
| **`[Statedef 842`** | **Air Grab Drag Reversed** | — |
| └── *`842, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`842, 0`* | `type = TargetFacing` | Executes `TargetFacing` routine. |
| └── *`842, Voice Line`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`842, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`842, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`842,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`842, Vel`* | `type = veladd` | Executes `veladd` routine. |
| └── *`842`* | `type = ChangeState` | Redirects player to **State 851** |
| **`[Statedef 851`** | **Air Grab End** | — |
| └── *`851, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`851, VelAdd Jump Aftermath`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`851`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`851, TargetDrop`* | `type = TargetDrop` | Executes `TargetDrop` routine. |
| └── *`851, Hit Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`851, Set Air Physics`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`851, EnvShake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| **`[Statedef 860`** | **Air Grabbed** | — |
| **`[Statedef 899`** | **parryc** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,0` |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 5` |
| └── *`1055, Assert`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`1055, Assert`* | `type = hitoverride` | Executes `hitoverride` routine. |
| └── *`900,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`300, 3`* | `type = Changestate` | Redirects player to **State 0** |
| **`[Statedef 900`** | **parry** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,0` |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 5` |
| └── *`1055, Assert`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`1055, Assert`* | `type = hitoverride` | Executes `hitoverride` routine. |
| └── *`900,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`300, 3`* | `type = Changestate` | Redirects player to **State 0** |
| **`[Statedef 901`** | **Custom Move/State** | — |
| └── *`900,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`900,`* | `type = playerpush` | Executes `playerpush` routine. |
| └── *`203, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `900,2` |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `902,0+random%2` |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 5` |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `102, 0` |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 3`* | `type = statetypeset` | Executes `statetypeset` routine. |
| **`[Statedef 902`** | **Custom Move/State** | — |
| └── *`900,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`203, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, Damage Scaling`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `900,2` |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `902,2` |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 5` |
| └── *`200, 2`* | `type = posset` | Executes `posset` routine. |
| └── *`200, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 3`* | `type = statetypeset` | Executes `statetypeset` routine. |
| **`[Statedef 905`** | **Custom Move/State** | — |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 0` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `400, 5` |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `901, 0+random%2` |
| └── *`1055, Assert`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`1055, Assert`* | `type = hitoverride` | Executes `hitoverride` routine. |
| └── *`900,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`300, 3`* | `type = Changestate` | Redirects player to **State 0** |
| **`[Statedef 906`** | **Custom Move/State** | — |
| └── *`900,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`900,`* | `type = playerpush` | Executes `playerpush` routine. |
| └── *`203, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `900,2` |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `902,0+random%2` |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 5` |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `102, 0` |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 3`* | `type = statetypeset` | Executes `statetypeset` routine. |
| **`[Statedef 907`** | **Custom Move/State** | — |
| └── *`900,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`203, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, Damage Scaling`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `900,2` |
| └── *`200, 3`* | `type = playsnd` | Plays sound asset: `902,2` |
| └── *`200, 2`* | `type = PlaySnd` | Plays sound asset: `0, 5` |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`200, 2`* | `type = posset` | Executes `posset` routine. |
| └── *`200, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`200, 3`* | `type = statetypeset` | Executes `statetypeset` routine. |
| **`[Statedef 910`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`800, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`1300, 1`* | `type = width` | Executes `width` routine. |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,1` |
| └── *`903,`* | `type = Pause` | Executes `Pause` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 911`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 912`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`800, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`1300, 1`* | `type = width` | Executes `width` routine. |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,1` |
| └── *`903,`* | `type = Pause` | Executes `Pause` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 913`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 920`** | **Custom Move/State** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,0` |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 5` |
| └── *`1055, Assert`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`1055, Assert`* | `type = hitoverride` | Executes `hitoverride` routine. |
| └── *`900,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`920,`* | `type = veladd` | Executes `veladd` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S40,0` |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 925`** | **Custom Move/State** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,0` |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 5` |
| └── *`1055, Assert`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`1055, Assert`* | `type = hitoverride` | Executes `hitoverride` routine. |
| └── *`900,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`920,`* | `type = veladd` | Executes `veladd` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S40,0` |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 926`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`800, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`1300, 1`* | `type = width` | Executes `width` routine. |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`0, VelAdd`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,1` |
| └── *`903,`* | `type = Pause` | Executes `Pause` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 927`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,G`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 930`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`800, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`1300, 1`* | `type = width` | Executes `width` routine. |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`0, VelAdd`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S0,4` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,2` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,1` |
| └── *`903,`* | `type = Pause` | Executes `Pause` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 931`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,G`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 932`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`100, 1`* | `type = playsnd` | Plays sound asset: `0,2` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `902, 0+random%2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,G`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 6` |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`202, 1`* | `type = HitDef` | Hit/Miss/Dodge type (Def: Hit) |
| └── *`903,`* | `type = Pause` | Executes `Pause` routine. |
| └── *`200, Damage Scaling`* | `type = varset` | Executes `varset` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 933`** | **Custom Move/State** | — |
| └── *`800, 2`* | `type = turn` | Executes `turn` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 1` |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `900, 2` |
| └── *`903,G`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`903,G`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`903,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`200, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 951`** | **Reflector Effect** | — |
| └── *`1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`1`* | `type = angledraw` | Executes `angledraw` routine. |
| └── *`1`* | `type = trans` | Executes `trans` routine. |
| └── *`1`* | `type = trans` | Executes `trans` routine. |
| └── *`1`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 952`** | **Reflector Effect** | — |
| └── *`1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`1`* | `type = angledraw` | Executes `angledraw` routine. |
| └── *`1`* | `type = trans` | Executes `trans` routine. |
| └── *`1`* | `type = trans` | Executes `trans` routine. |
| └── *`1`* | `type = destroyself` | Executes `destroyself` routine. |

***
[<-Back to Wiki Home](Home)
