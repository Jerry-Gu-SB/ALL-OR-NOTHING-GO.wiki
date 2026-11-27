# SPECIALS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Specials.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef -4`** | **Custom Move/State** | — |
| └── *`-4, 22L Stack Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-4, 22L Stack Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`-4, Red Tint`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`-4, 22L Stack Set`* | `type = MapSet` | 0 = cannot armor, 1 = yes can. |
| └── *`-4, 22M Stack Set`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1000`** | **236A: Maximum missle** | — |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`621, 1`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`1200, sound`* | `type = playsnd` | Plays sound asset: `1200, ifelse(Random < 500, 0, 2)` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5,19` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`621, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`210, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 4`* | `type = ChangeState` | Redirects player to **State 1201** |
| **`[Statedef 1001`** | **Lariat Fall** | — |
| └── *`1001, Position`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1010`** | **236M: Heavy Maximum Missle** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S4000,10` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5,19` |
| └── *`1200, sound`* | `type = playsnd` | Plays sound asset: `1200, 1` |
| └── *`3001, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`220, Position`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`620, 2`* | `type = width` | Executes `width` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1200, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1200, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`1200, Vel`* | `type = velmul` | Executes `velmul` routine. |
| └── *`1200, Vel`* | `type = velAdd` | Executes `velAdd` routine. |
| └── *`1200, STANDARD`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, M STACK`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`901,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1200, 2`* | `type = ChangeState` | Redirects player to **State 1011** |
| └── *`1010, Anim`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`1010, ChangeState`* | `type = ChangeState` | Redirects player to **State 1001** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1011`** | **Lariat Drag** | — |
| └── *`1000, 0`* | `type = TargetFacing` | Executes `TargetFacing` routine. |
| └── *`1100, Effect`* | `type = PlaySnd` | Plays sound asset: `s40,0` |
| └── *`901, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`901,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3100, VelAdd`* | `type = veladd` | Executes `veladd` routine. |
| └── *`1510,1`* | `type = ChangeState` | Redirects player to **State 1012** |
| **`[Statedef 1012`** | **Lariat Hit** | — |
| └── *`220, Position`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1012, width`* | `type = width` | Executes `width` routine. |
| └── *`1012, width`* | `type = width` | Executes `width` routine. |
| └── *`1012, width`* | `type = width` | Executes `width` routine. |
| └── *`903, EnvShake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1200, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1205, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`1000, M Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| **`[Statedef 1019`** | **236C: EX Maximun missle (reuse from original code)** | — |
| └── *`1019, CtrlSet Cancelling`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, Trigger EX Cut-In Effect`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1300, 1`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S4000,10` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5,19` |
| └── *`1200, sound`* | `type = playsnd` | Plays sound asset: `1200, 1` |
| └── *`3001, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`220, Position`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`620, 2`* | `type = width` | Executes `width` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1200, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`1200, Vel`* | `type = velmul` | Executes `velmul` routine. |
| └── *`1200, Vel`* | `type = velAdd` | Executes `velAdd` routine. |
| └── *`1200, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`901,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1200, 2`* | `type = ChangeState` | Redirects player to **State 1020** |
| └── *`1010, Anim`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`1010, ChangeState`* | `type = ChangeState` | Redirects player to **State 1001** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, M Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1020`** | **Lariat Drag EX** | — |
| └── *`1000, 0`* | `type = TargetFacing` | Executes `TargetFacing` routine. |
| └── *`1100, Effect`* | `type = PlaySnd` | Plays sound asset: `s40,0` |
| └── *`901, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`901,1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1100, Velocity`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3100, VelAdd`* | `type = veladd` | Executes `veladd` routine. |
| └── *`1510,1`* | `type = ChangeState` | Redirects player to **State 1012** |
| **`[Statedef 1201`** | **land** | — |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1207`** | **p2grabbed, dashing** | — |
| └── *`1201, screenbound`* | `type = screenbound` | Executes `screenbound` routine. |
| └── *`806, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`1510,1`* | `type = changeanim2` | Executes `changeanim2` routine. |
| **`[Statedef 1210`** | **236A: Maximum Missile (22B stacks)** | — |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, M Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`621, 1`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`1200, sound`* | `type = playsnd` | Plays sound asset: `1200, ifelse(Random < 500, 0, 2)` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `5,19` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`621, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`210, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1200, 4`* | `type = ChangeState` | Redirects player to **State 1201** |
| **`[Statedef 1211`** | **236A > 6A Big Drop!** | — |
| └── *`621, 1`* | `type = statetypeset` | Executes `statetypeset` routine. |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`210, 1`* | `type = veladd` | Executes `veladd` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 1212** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, M Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| **`[Statedef 1212`** | **land** | — |
| └── *`810`* | `type = PlaySnd` | Plays sound asset: `40, 0` |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1213`** | **236A 6B Afterburner** | — |
| └── *`200, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,3` |
| └── *`210, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `210,0` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`610, Camera Shake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1300`** | **j.214A Crash Landing** | — |
| └── *`0, Pick Random`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`0`* | `type = PlaySnd` | Plays sound asset: `1300,var(0)` |
| └── *`620, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`620, 2`* | `type = veladd` | Executes `veladd` routine. |
| └── *`220, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`620, 2`* | `type = width` | Executes `width` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 1304** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1301`** | **j.214A Crash Landing HIT** | — |
| └── *`1301, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1301, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1301, SprPriority`* | `type = SprPriority` | Executes `SprPriority` routine. |
| └── *`1301, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1301, Voiceline`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1601, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1601, Throwing Toss Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`1301, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Bind 7`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1301, Hurt`* | `type = TargetLifeAdd` | Executes `TargetLifeAdd` routine. |
| └── *`1301, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`1301, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1302`** | **j. 214A P2 Getting Thrown** | — |
| └── *`1302, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1303`** | **j.214A P2 Recovery** | — |
| └── *`1303, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1303, 2`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`1303, 3`* | `type = SelfState` | HITFALL_AIRRECOVER |
| └── *`1303, 4`* | `type = SelfState` | Hit ground |
| **`[Statedef 1304`** | **j.214A Landing** | — |
| └── *`611, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`620, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `1,6` |
| └── *`611, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, 1`* | `type = posset` | Executes `posset` routine. |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1200, 4`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 1310`** | **j.214B Crash Landing** | — |
| └── *`0, Pick Random`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`0`* | `type = PlaySnd` | Plays sound asset: `1300,var(0)` |
| └── *`620, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`620, 2`* | `type = veladd` | Executes `veladd` routine. |
| └── *`220, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`620, 2`* | `type = width` | Executes `width` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1310,  Position`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 1314** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1311, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1311, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1311, SprPriority`* | `type = SprPriority` | Executes `SprPriority` routine. |
| └── *`1311, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1311, Voiceline`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1311, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1601, Throwing Toss Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`1311, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1311, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1311, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1311, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1311, Hurt`* | `type = TargetLifeAdd` | Executes `TargetLifeAdd` routine. |
| └── *`1311, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`1311, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1312`** | **j.214B P2 Getting Thrown** | — |
| └── *`1312, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1313`** | **j.214B P2 Recovery** | — |
| └── *`1313, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1313, 2`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`1313, 4`* | `type = SelfState` | Hit ground |
| **`[Statedef 1314`** | **j.214B  Landing** | — |
| └── *`611, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`611, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, 1`* | `type = posset` | Executes `posset` routine. |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`611,2`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1320`** | **j.214C Crash Landing** | — |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, Trigger EX Cut-In Effect`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1300, 1`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`0, Pick Random`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`0`* | `type = PlaySnd` | Plays sound asset: `1300,var(0)` |
| └── *`620, 2`* | `type = velset` | Executes `velset` routine. |
| └── *`620, 2`* | `type = veladd` | Executes `veladd` routine. |
| └── *`220, Stop`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`620, 2`* | `type = width` | Executes `width` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`610, ChangeState`* | `type = ChangeState` | Redirects player to **State 1324** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1321`** | **j.214C Crash Landing HIT** | — |
| └── *`1301, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1301, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1301, SprPriority`* | `type = SprPriority` | Executes `SprPriority` routine. |
| └── *`1301, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1301, Voiceline`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1601, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1601, Throwing Toss Sound`* | `type = PlaySnd` | Plays sound asset: `1, 11` |
| └── *`1601, Throwing Toss Sound`* | `type = PlaySnd` | Plays sound asset: `1, 11` |
| └── *`1601, Throwing Toss Sound`* | `type = PlaySnd` | Plays sound asset: `1, 11` |
| └── *`1321, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1321, Hurt`* | `type = TargetLifeAdd` | Executes `TargetLifeAdd` routine. |
| └── *`1321, Combo Counter`* | `type = HitAdd` | Executes `HitAdd` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF, STANDARD`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF, M STACK`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1321, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`1000, M Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1321, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1322`** | **j.214C P2 Getting Thrown** | — |
| └── *`1322, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1323`** | **j.214C P2 Recovery** | — |
| └── *`1323, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1303, 4`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 1324`** | **j.214C Landing** | — |
| └── *`611, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`611, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, 1`* | `type = posset` | Executes `posset` routine. |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1324, 4`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 1600`** | **214A: Hug of Destruction Attempt Light** | — |
| └── *`1600, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1600, HOD Heavy`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1,`* | `type = velset` | Executes `velset` routine. |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,0` |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `1600,4` |
| └── *`1600, 2`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1601`** | **Hug of Destruction Hit Light** | — |
| └── *`1601, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1601, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1601, Sound`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1601, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`1601, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 7`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 8`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Hurt`* | `type = TargetLifeAdd` | Executes `TargetLifeAdd` routine. |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1601, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`1601, Throw`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`1601, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1602`** | **HOD Light Getting Grabbed** | — |
| └── *`1602, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1603`** | **HOD Light Grab Aftermath** | — |
| └── *`1603, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1603, 2`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`1603, 4`* | `type = SelfState` | Hit ground |
| **`[Statedef 1610`** | **214B: HOD Heavy Attempt** | — |
| └── *`1600, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1610, HOD Heavy`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1,`* | `type = velset` | Executes `velset` routine. |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,0` |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `1600,4` |
| └── *`1610, 2`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1611`** | **Hug of Destruction Hit Heavy** | — |
| └── *`1611, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1611, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1611, Sound`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1611, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`1601, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 7`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 8`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`630, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1611, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`1611, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1612`** | **HOD Heavy Getting Grabbed** | — |
| └── *`1612, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1613`** | **HOD Heavy Grab Aftermath** | — |
| └── *`1613, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1613, 2`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`1623, Hit wall`* | `type = ChangeState` | Redirects player to **State 1127** |
| └── *`1613, 4`* | `type = SelfState` | Hit ground |
| **`[Statedef 1620`** | **214C Hug of Destruction Attempt EX** | — |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, Trigger EX Cut-In Effect`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1300, 1`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`1600, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1610, HOD Heavy`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1120, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`1120, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`3000, 1`* | `type = PlaySnd` | Plays sound asset: `S0, 5` |
| └── *`1,`* | `type = velset` | Executes `velset` routine. |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,0` |
| └── *`52, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `1600,4` |
| └── *`1620, 2`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`1000, L Stack Decrement`* | `type = MapAdd` | Executes `MapAdd` routine. |
| └── *`1000, HitOverride`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`1000, Armor Off`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, Reset NiaCannotLStackArmor`* | `type = MapSet` | Executes `MapSet` routine. |
| **`[Statedef 1621`** | **Hug of Destruction Hit EX** | — |
| └── *`1621, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`1621, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`1621, Sound`* | `type = PlaySnd` | Plays sound asset: `1600, Random % 4` |
| └── *`1621, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 6` |
| └── *`1601, Bind 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 2`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 3`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 4`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 5`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1601, Bind 6`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1621, Bind 7`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`1621, Bind 8`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`630, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`0`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`1621, Grab Sound`* | `type = PlaySnd` | Plays sound asset: `1, 4` |
| └── *`1621, State End`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1622`** | **Getting Grabbed EX** | — |
| └── *`1622, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| **`[Statedef 1623`** | **Grab Aftermath EX** | — |
| └── *`1623, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1623, No Screenscroll`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`1623, Hit wall`* | `type = ChangeState` | Redirects player to **State 1132** (*untechable wall bounce*) |
| └── *`1623, 4`* | `type = SelfState` | Hit ground |
| **`[Statedef 2000`** | **22A Nia Maximum A** | — |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2000,0` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2001, Random % 3` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1000, LifeAdd`* | `type = LifeAdd` | Executes `LifeAdd` routine. |
| └── *`2000, 22L Stack Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2001`** | **22B Nia Maximum B** | — |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2000,0` |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2001, Random % 3` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1000, LifeAdd`* | `type = LifeAdd` | Executes `LifeAdd` routine. |
| └── *`2000, 22M Stack Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 2002`** | **22C Nia Maximum C (EX version)** | — |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, Trigger EX Cut-In Effect`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1300, 1`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2000,0` |
| └── *`50, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `2001,3` |
| └── *`1000, LifeAdd`* | `type = LifeAdd` | Executes `LifeAdd` routine. |
| └── *`1200, 2`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`200, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 6000`** | **EX Move Cut-In Helper [Statedef 6000]** | — |
| └── *`6000, EX Freeze Frame`* | `type = SuperPause` | Executes `SuperPause` routine. |
| └── *`6000, UNIB Zoom In`* | `type = Zoom` | Executes `Zoom` routine. |
| └── *`6000, EX Cut-In Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6000, EX Cut-In Background Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6000, Destroy Self`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| └── *`-4, Red afterimage`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`-2, Debug Info`* | `type = DisplayToClipboard` | Executes `DisplayToClipboard` routine. |

***
[<-Back to Wiki Home](Home)
