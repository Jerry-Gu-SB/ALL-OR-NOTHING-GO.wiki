# BULLET_S — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Bullet_S.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 1000`** | **Wadcutter Engage** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1010** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1010`** | **Wadcutter Engage (Execute)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1000, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 4` |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| **`[Statedef 1020`** | **1000 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 1100`** | **Flint Shooter** | — |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1100, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1110** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1120** |
| **`[Statedef 1101`** | **1100 Projectile Effect** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelSet, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 7` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Projectile, 1`* | `type = Projectile` | Executes `Projectile` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1102** |
| **`[Statedef 1102`** | **1100 Projectile Effect** | — |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 1110`** | **Flint Shooter (End)** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 3` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1120`** | **Flint Shooter (Charge End)** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `304, 3` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1121`** | **1120 Projectile Effect** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 4` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Projectile, 1`* | `type = Projectile` | Executes `Projectile` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 1200`** | **Cutting Shear** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1200, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1205** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1205`** | **Cutting Shear (Catch)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1210`** | **Cutting Shear (Execute)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = null` | VelAdd |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1220** |
| **`[Statedef 1220`** | **Cutting Shear (Land)** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1230`** | **1205 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 1250`** | **Explode Engage** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 6` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1260** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1260`** | **Explode Engage (Execute)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1260, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `302, 20` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, ifelse(helper(9999),var(28) = 2, 6, 5)` |
| └── *`PlayS, 1`* | `type = null` | PlaySnd |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1265** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1265`** | **Explode Engage Additional** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1270`** | **1250 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 1300`** | **Miquelet Capture** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1300, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 4` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1305** |
| **`[Statedef 1305`** | **Miquelet Capture (End)** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1310`** | **Miquelet Capture (Catch)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1320** |
| **`[Statedef 1320`** | **Miquelet Capture (Land)** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1330`** | **1305 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 1350`** | **Piercing Engage** | — |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1350, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1351`** | **1350 Projectile** | — |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, ifelse(helper(9999),var(28) = 2, 5, 4)` |
| └── *`Projectile, 1`* | `type = Projectile` | Executes `Projectile` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 1400`** | **Snap Hands Fist** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `800, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1410** |
| **`[Statedef 1410`** | **Snap Hands Fist (Land)** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1420`** | **Snap Hands Fist (Air)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `800, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1425** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 1425`** | **Snap Hands Fist (Catch)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 1430`** | **Snap Hands Fist (Catch)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 1440`** | **1430 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 1450`** | **Flechette Engage (Catch)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `800, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 51** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 1460`** | **Flechette Engage (Execute)** | — |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1470** |
| **`[Statedef 1470`** | **Flechette Engage (Execute Land)** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1450, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `302, 20` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, ifelse(helper(9999),var(28) = 2, 6, 5)` |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1480`** | **1460 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | value = 0 |
| **`[Statedef 1500`** | **After Burner** | — |
| └── *`HitOverR, 1`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `1500, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Executes `ChangeState` routine. |
| **`[Statedef 1505`** | **1500 Guard Point** | — |
| └── *`HitOverR, 1`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1506** |
| **`[Statedef 1506`** | **1500 Guard Point Resume** | — |
| └── *`HitOverR, 1`* | `type = HitOverride` | Executes `HitOverride` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 1510** |
| **`[Statedef 1510`** | **After Burner (End)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 8` |
| └── *`AfterI, 1`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 6430`** | **1000 (Level 1)/1265 Hit Wallbounce Shake (Hit Back)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5420, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6431** |
| **`[Statedef 6431`** | **1000 (Level 1)/1265 Hit Wallbounce Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6417** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6432`** | **1000 (Level 2) Hit Wallstick Shake (Hit Back)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5420, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6433** |
| **`[Statedef 6433`** | **1000 (Level 2) Hit Wallstick Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6434** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6434`** | **1000 (Level 2) Wallstick Bind** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6435** |
| **`[Statedef 6435`** | **1000 (Level 2) Wallstick Fall** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6440`** | **1200 Hit Stagger (Shake)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6441** |
| **`[Statedef 6441`** | **1200 Hit Stagger (Slide)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6442`** | **1210/1470 (Level 1)/3000 (1st, 2nd)/3030 (1st) Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6443** |
| **`[Statedef 6443`** | **1210/1470 (Level 1)/3000 (1st, 2nd)/3030 (1st) Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6445`** | **1260 Groundbound Hit Shake** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6446** |
| **`[Statedef 6446`** | **1260 Hit Bounce (Hit ground)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6447** |
| **`[Statedef 6447`** | **1260 Hit Bounce (Bounce into air)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6448** |
| **`[Statedef 6448`** | **1260 Lie Down (Face Down)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6450`** | **1310 Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6451** |
| **`[Statedef 6451`** | **1310 Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6455`** | **1350 Hit Wallbounce Shake (Hit Back)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6456** |
| **`[Statedef 6456`** | **1350 Hit Wallbounce Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6457** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6457`** | **1350 Wallbounce Bind** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6458** |
| **`[Statedef 6458`** | **1350 Wallbounce Fall** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6460`** | **1400/1420 Hit Shake** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6461** |
| **`[Statedef 6461`** | **1400/1420 Hit Fall** | — |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6465`** | **1430 Hit Wallstick Shake** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6466** |
| **`[Statedef 6466`** | **1430 Hit Wallstick Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6417** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6470`** | **1470 Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6471** |
| **`[Statedef 6471`** | **1470 Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 7500`** | **Lock-On Helper** | — |
| └── *`BindToR`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`AngleS, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |

***
[<-Back to Wiki Home](Home)
