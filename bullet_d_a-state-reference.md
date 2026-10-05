# BULLET_D_A — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Bullet_D_A.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 3000`** | **Rage Aggressor** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3000, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3010** |
| **`[Statedef 3010`** | **Rage Aggressor (End)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 5` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3020** |
| **`[Statedef 3020`** | **Rage Aggressor (Land)** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3030** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3030`** | **Rage Aggressor (Execute)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3030, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3040** |
| **`[Statedef 3040`** | **Rage Aggressor (Execute Land)** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 1` |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3050** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3050`** | **Rage Aggressor (Finish)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3050, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 4` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 4` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3060** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3060`** | **Rage Aggressor (Overdrive)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3060, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3100`** | **Serpentine Assault** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `800, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 4` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3105`** | **Serpentine Assault (Lock)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`Width, 1`* | `type = Width` | Executes `Width` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`TargetS, 1`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 891** |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3110** |
| **`[Statedef 3106`** | **3105 Lock State** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| **`[Statedef 3110`** | **Serpentine Assault (Execute)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3100, var(1)+(10*(helper(9999),var(56)))` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3120** |
| **`[Statedef 3111`** | **3110 (1st) Hit Stagger (Shake)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3112** |
| **`[Statedef 3112`** | **3110 (1st) Hit Stagger (Slide)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3113`** | **3110 (2nd) Groundbound Shake** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3114** |
| **`[Statedef 3114`** | **3110 (2nd/3rd) Hit Bounce (Hit ground)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3115** |
| **`[Statedef 3115`** | **3110 (2nd/3rd) Groundbound Bounce Up/Fall** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3116`** | **3110 (3rd+) Groundbound Shake** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3114** |
| **`[Statedef 3120`** | **Serpentine Assault (Execute Land)** | — |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3130** |
| **`[Statedef 3121`** | **3120 Hit Wallbounce Shake (Hit Back)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3122** |
| **`[Statedef 3122`** | **3120 Hit Wallbounce Fall (Hit Back)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3123** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3123`** | **3120 Wallbounce Bind** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3124** |
| **`[Statedef 3124`** | **3120 Wallbounce Fall** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3130`** | **Serpentine Assault 2nd** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3140** |
| **`[Statedef 3131`** | **3130 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 3140`** | **Serpentine Assault 2nd (Execute)** | — |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3140, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 4` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3141`** | **3140 (1st/2nd) Hit Shake** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3142** |
| **`[Statedef 3142`** | **3140 (1st/2nd) Hit Fall** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3143** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3143`** | **3140 (1st/2nd) Wallbounce Bind** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3144** |
| **`[Statedef 3144`** | **3140 (1st/2nd) Wallbounce Fall** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3145`** | **3140 (3rd) Hit Wallbounce Shake (Hit Back)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3146** |
| **`[Statedef 3146`** | **3140 (3rd) Hit Wallbounce Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3147** |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3147`** | **3140 (3rd) Wallbounce Bind** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5421, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 11` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3148** |
| **`[Statedef 3148`** | **3140 (3rd) Wallbounce Fall** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3173** |
| **`[Statedef 3150`** | **Frangible Engage** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3160** |
| **`[Statedef 3151`** | **3150 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 3160`** | **Frangible Engage (Execute)** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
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
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3160, var(1)+(10*(helper(9999),var(56)))` |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3170** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3161`** | **3160 Hit Shake** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3162** |
| **`[Statedef 3162`** | **3160 Hit Fall** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3170`** | **Blackout** | — |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Helper, 1`* | `type = Helper` | Executes `Helper` routine. |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`StateTypeS, 1`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3170, (var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3170, 1+(var(1)*2)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | value = 1 |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3180** |
| **`[Statedef 3171`** | **3170 Hit Shake** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3172** |
| **`[Statedef 3172`** | **3170 Hit Fall** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3173** |
| **`[Statedef 3173`** | **3140 (3rd)/3170 Hit Bounce (Hit ground)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3174** |
| **`[Statedef 3174`** | **3140 (3rd)/3170 Hit Bounce (Bounce into air)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3175** |
| **`[Statedef 3175`** | **3140 (3rd)/3170 Lie Down (Face Down)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3180`** | **Blackout (Land)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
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
| **`[Statedef 3500`** | **Hard Kill Bringer** | — |
| └── *`PowerA, 1`* | `type = PowerAdd` | Executes `PowerAdd` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`AttackD, 1`* | `type = AttackDist` | Executes `AttackDist` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3500, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `305, 0` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `301, 3` |
| └── *`Pause, 1`* | `type = Pause` | Executes `Pause` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3510`** | **Hard Kill Bringer (Catch)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3520** |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3520`** | **Hard Kill Bringer (Execute)** | — |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | type = TargetBind |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PosA, 1`* | `type = PosAdd` | Executes `PosAdd` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3520, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 5` |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ModifyE,1`* | `type = ModifyExplod` | Executes `ModifyExplod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3530** |
| **`[Statedef 3530`** | **Hard Kill Bringer (Execute)** | — |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3540** |
| **`[Statedef 3540`** | **Hard Kill Bringer (Finish)** | — |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`TargetS, 1`* | `type = TargetState` | type = PosAdd |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `3540, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 2` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 9` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `310, 6` |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`TargetB, 1`* | `type = TargetBind` | Executes `TargetBind` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`HitD, 1`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3550** |
| **`[Statedef 3550`** | **Hard Kill Bringer (Idle)** | — |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3560`** | **3500 Hit Stagger (Shake)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5400, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3561** |
| **`[Statedef 3561`** | **3500 Hit Stagger (Slide)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3562`** | **3510 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`Turn, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 3563`** | **3520 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 3564`** | **3540 Thrown** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA2, 1`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| **`[Statedef 3565`** | **3540 Hit Shake (Hit Back)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3566** |
| **`[Statedef 3566`** | **3540 Hit Fall (Hit Back)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3567** |
| **`[Statedef 3567`** | **3540 Hit Bounce (Hit ground)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3568** |
| **`[Statedef 3568`** | **3540 Hit Bounce (Bounce into air)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3569** |
| **`[Statedef 3569`** | **3540 Lie Down (Face Down)** | — |
| └── *`NotHitB, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 3570`** | **3540 (Final) Hit Shake** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 3567** |
| **`[Statedef 6480`** | **3000 (3rd) Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6481** |
| **`[Statedef 6481`** | **3000 (3rd) Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6482`** | **3030 (2nd) Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6483** |
| **`[Statedef 6483`** | **3030 (2nd) Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6484** |
| **`[Statedef 6484`** | **3030 (2nd) Groundbounce Bind** | — |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`PosF, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5422, var(1)+(10*(helper(9999),var(56)))` |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6485** |
| **`[Statedef 6485`** | **3030 (2nd) Groundbound Bounce Up/Fall** | — |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6486** |
| **`[Statedef 6486`** | **3030 (2nd) Hit Bounce (Hit ground)** | — |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6487** |
| **`[Statedef 6487`** | **3030 (2nd) Hit Bounce (Bounce into air)** | — |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 5110** |
| **`[Statedef 6490`** | **3050 (1-7th) Hit Shake** | — |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6491** |
| **`[Statedef 6491`** | **3050 (1-7th) Hit Fall** | — |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6492`** | **3050 (8th) Hit Shake** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6493** |
| **`[Statedef 6493`** | **3050 (8th) Hit Fall** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PlayerP, 1`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`ScreenB, 1`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6427** |
| **`[Statedef 6494`** | **3060 Hit Shake (Hit Back)** | — |
| └── *`VarS, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`VarR, 1`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `5003, var(1)+(10*(helper(9999),var(56)))` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6495** |
| **`[Statedef 6495`** | **3060 Hit Fall (Hit Back)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeAnim, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6496** |
| **`[Statedef 6496`** | **3060 Hit Bounce (Hit ground)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`EnvS, 1`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`PlayS, 1`* | `type = PlaySnd` | Plays sound asset: `300, 10` |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6497** |
| **`[Statedef 6497`** | **3060 Hit Bounce (Bounce into air)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelA, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 6498** |
| **`[Statedef 6498`** | **3060 Lie Down (Face Down)** | — |
| └── *`VarA, 1`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`HitB, 1`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`PosS, 1`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`VelM, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`VelS, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`SelfS, 1`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 7600`** | **Distortion Effect (Start) Helper** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`Explod, 1`* | `type = Explod` | Executes `Explod` routine. |
| └── *`ChangeS, 1`* | `type = ChangeState` | Redirects player to **State 7601** |
| **`[Statedef 7601`** | **Distortion Effect (End) Helper** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |

***
[<-Back to Wiki Home](Home)
