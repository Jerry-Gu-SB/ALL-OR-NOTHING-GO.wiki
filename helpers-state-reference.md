# HELPERS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Helpers.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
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
| **`[Statedef 1220`** | **Flak Tritt Swish** | — |
| └── *`1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`0, BindToRoot`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 3010`** | **Orb** | — |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`-2, Dampener`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Ultra Bust Active`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000, AfterImg`* | `type = AfterImage` | Executes `AfterImage` routine. |
| └── *`3007,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`0, DestroySelf`* | `type = Changestate` | Redirects player to **State 3020** |
| **`[Statedef 3020`** | **Orb - Fade** | — |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 3030`** | **Burn** | — |
| └── *`3052, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 3040`** | **Electric Shock** | — |
| └── *`3052, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 3080`** | **Timer** | — |
| └── *`0, BindToParent`* | `type = BindToParent` | Executes `BindToParent` routine. |
| └── *`0, BindToParent`* | `type = BindToParent` | Executes `BindToParent` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, DestroySelf`* | `type = Changestate` | Redirects player to **State 3085** |
| **`[Statedef 3085`** | **Timer** | — |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 3958`** | **Charged Aura** | — |
| └── *`0, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `S900,0` |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`BindToR, 1`* | `type = Bindtoroot` | Executes `Bindtoroot` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarS, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Destroy, 1`* | `type = Destroyself` | Executes `Destroyself` routine. |
| **`[Statedef 3959`** | **Aura** | — |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`BindToR, 1`* | `type = Bindtoroot` | Executes `Bindtoroot` routine. |
| └── *`Destroy, 1`* | `type = Destroyself` | Executes `Destroyself` routine. |
| └── *`ChangeA, 1`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarS, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Destroy, 1`* | `type = Destroyself` | Executes `Destroyself` routine. |
| **`[Statedef 6300`** | **Orb A** | — |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 6` |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1001,`* | `type = Hitoverride` | Executes `Hitoverride` routine. |
| └── *`1001,`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`-2, Dampener`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Ultra Bust Active`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`200, Damage Scaling`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 6301** |
| **`[Statedef 6301`** | **Orb** | — |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 6305`** | **Orb B** | — |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 6` |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1001,`* | `type = Hitoverride` | Executes `Hitoverride` routine. |
| └── *`1001,`* | `type = HitBy` | Executes `HitBy` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`-2, Dampener`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Ultra Bust Active`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`200, Damage Scaling`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 6306** |
| **`[Statedef 6306`** | **Orb** | — |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 6310`** | **Orb C** | — |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`1300, 1`* | `type = PlaySnd` | Plays sound asset: `400, 6` |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`1350, Hit`* | `type = hitdef` | Executes `hitdef` routine. |
| └── *`1350, End`* | `type = varset` | Executes `varset` routine. |
| └── *`300, Var`* | `type = varadd` | Executes `varadd` routine. |
| └── *`-2, Dampener`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Ultra Bust Active`* | `type = attackmulset` | Executes `attackmulset` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`200, Damage Scaling`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 6311** |
| **`[Statedef 6311`** | **Orb** | — |
| └── *`1`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`0, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`-2, Custom Fall State`* | `type = targetstate` | Executes `targetstate` routine. |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 7000`** | **Distortion Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| **`[Statedef 7005`** | **Astral Heat Background** | — |
| └── *`3000, 7`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`3000, 7`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1000`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1350, End`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`1350, End`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`1350, End`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 7777`** | **The Helper of Permission** | — |
| └── *`0,`* | `type = Assertspecial` | Executes `Assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`1350, End`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8400`** | **Exceed BG** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`3007,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`3020,`* | `type = changestate` | Redirects player to **State 8986** |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8485`** | **Exceed Effect** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`1,`* | `type = PlaySnd` | Plays sound asset: `3000, 4` |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8985`** | **Distortion BG** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`3007,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`Pal, 1`* | `type = Null` | Executes `Null` routine. |
| └── *`3020,`* | `type = changestate` | Redirects player to **State 8986** |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8986`** | **Distortion BG End** | — |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`AssertS, 1`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`BGPalF, 1`* | `type = BGPalFX` | Executes `BGPalFX` routine. |
| └── *`RemoveE, 1`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`DestroyS, 1`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8988`** | **Ultra FG** | — |
| └── *`0, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`7005,`* | `type = bgpalfx` | Executes `bgpalfx` routine. |
| └── *`7005,`* | `type = bgpalfx` | Executes `bgpalfx` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| └── *`3020,`* | `type = changestate` | Redirects player to **State 8989** |
| **`[Statedef 8989`** | **Ultra FG Fade** | — |
| └── *`7005,`* | `type = bgpalfx` | Executes `bgpalfx` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 8992`** | **Super Finish** | — |
| └── *`3020,`* | `type = pause` | Executes `pause` routine. |
| └── *`3020,`* | `type = playsnd` | Plays sound asset: `7005,0` |
| └── *`3020,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3020,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3020,`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3020,`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`3020,`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 9200`** | **Custom Move/State** | — |
| └── *`0, BindToRoot`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`0, 1`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 9878`** | **Negative Penalty Manager** | — |
| └── *`0,`* | `type = Assertspecial` | Executes `Assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Warning`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Warning`* | `type = Explod` | Executes `Explod` routine. |
| └── *`200, Powerup end`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`1350, Assert`* | `type = varset` | Executes `varset` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`1350, Assert`* | `type = varadd` | Executes `varadd` routine. |
| └── *`8000,`* | `type = playsnd` | Plays sound asset: `8005,1` |
| └── *`1350, End`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`1350, End`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`8000,`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`8000,`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`8000,`* | `type = playsnd` | Plays sound asset: `8005,4` |
| └── *`1350, End`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 9879`** | **Ultraburst Manager** | — |
| └── *`8000,`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`0,`* | `type = Assertspecial` | Executes `Assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`1300`* | `type = helper` | Executes `helper` routine. |
| └── *`-2`* | `type = assertSpecial` | Executes `assertSpecial` routine. |
| └── *`-2`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`3007,`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1350, End`* | `type = removeexplod` | Executes `removeexplod` routine. |
| └── *`8000,`* | `type = playsnd` | Plays sound asset: `8005,1` |
| └── *`1350, End`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`8000,`* | `type = playsnd` | Plays sound asset: `8005,4` |
| └── *`1350, End`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 9880`** | **Timer** | — |
| └── *`0, BindToParent`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`0, BindToParent`* | `type = BindToRoot` | Executes `BindToRoot` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2`* | `type = Explod` | Executes `Explod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, DestroySelf`* | `type = Changestate` | Redirects player to **State 9885** |
| **`[Statedef 9883`** | **Aura** | — |
| └── *`NotH, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`Assert, 1`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`0, Trans`* | `type = Trans` | Executes `Trans` routine. |
| └── *`BindToR, 1`* | `type = Bindtoroot` | Executes `Bindtoroot` routine. |
| └── *`Destroy, 1`* | `type = Destroyself` | Executes `Destroyself` routine. |
| └── *`ChangeA, 1`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`ChangeA, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Trans, 1`* | `type = Trans` | Executes `Trans` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarA, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`AngleD, 1`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`VarS, 1`* | `type = Varset` | Executes `Varset` routine. |
| └── *`VarS, 1`* | `type = Varadd` | Executes `Varadd` routine. |
| └── *`Destroy, 1`* | `type = Destroyself` | Executes `Destroyself` routine. |
| **`[Statedef 9884`** | **Not Over Yet Manager** | — |
| └── *`0,`* | `type = Assertspecial` | Executes `Assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 3` |
| └── *`1, 3`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`1, 3`* | `type = poweradd` | Executes `poweradd` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2`* | `type = Helper` | Executes `Helper` routine. |
| └── *`1350, End`* | `type = null` | destroyself |
| **`[Statedef 9885`** | **Timer** | — |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`0, DestroySelf`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 9999`** | **You Are Here** | — |
| └── *`0,`* | `type = Assertspecial` | Executes `Assertspecial` routine. |
| └── *`1350, Assert`* | `type = trans` | Executes `trans` routine. |
| └── *`1350, End`* | `type = destroyself` | Executes `destroyself` routine. |
| **`[Statedef 33333333`** | **Ink's Projectile Detection** | — |
| └── *`33333333, Clipboard`* | `type = DisplayToClipboard` | Executes `DisplayToClipboard` routine. |
| └── *`33333333, 0`* | `type = Null` | Executes `Null` routine. |
| └── *`33333333, 1`* | `type = varadd` | Executes `varadd` routine. |
| └── *`33333333, 2`* | `type = Null` | Executes `Null` routine. |
| └── *`33333333, BindToRoot`* | `type = BindToRoot` | Executes `BindToRoot` routine. |

***
[<-Back to Wiki Home](Home)
