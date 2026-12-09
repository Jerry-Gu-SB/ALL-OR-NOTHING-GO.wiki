# ADLER_COMMON — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Adler_common.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 0`** | **Stand** | — |
| └── *`810,`* | `type = Turn` | Executes `Turn` routine. |
| └── *`0, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, 3`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, 4`* | `type = ChangeState` | Redirects player to **State 5050** |
| **`[Statedef 10`** | **Stand to Crouch** | — |
| └── *`10, 1`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`10, 3`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 11`** | **Crouching** | — |
| └── *`11, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 12`** | **Crouch to Stand** | — |
| └── *`12, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 20`** | **Walk** | — |
| └── *`20, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`20, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 40`** | **Jump Start** | — |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 75** |
| └── *`40, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 45`** | **AirJump Start** | — |
| └── *`0, Helper`* | `type = Helper` | p2,front,back,left,right |
| └── *`1`* | `type = varset` | Executes `varset` routine. |
| └── *`1`* | `type = varadd` | Executes `varadd` routine. |
| └── *`45, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`45, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`45, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 3`* | `type = varset` | Executes `varset` routine. |
| └── *`45, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 5`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, 6`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`45, 7`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 50`** | **Jump Up** | — |
| └── *`50, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`50, 1`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`50, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `50, 0` |
| └── *`50, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, 3`* | `type = null` | ChangeAnim |
| **`[Statedef 51`** | **Jump Down (empty state for compatibility)** | — |
| └── *`51, 1`* | `type = ctrlset` | Executes `ctrlset` routine. |
| └── *`51`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 52`** | **Jump Land** | — |
| └── *`0, Explod`* | `type = removeExplod` | Executes `removeExplod` routine. |
| └── *`0, Explod`* | `type = removeExplod` | Executes `removeExplod` routine. |
| └── *`0, Explod`* | `type = removeExplod` | Executes `removeExplod` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 58** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 57** |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 53`** | **Fast Fall** | — |
| └── *`53, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`53, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`53, 1`* | `type = Veladd` | Executes `Veladd` routine. |
| **`[Statedef 57`** | **5BBB Land** | — |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 3050** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 3000** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1000** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1001** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1002** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1200** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1205** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1210** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1100** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1101** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 1102** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 3900** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 900** |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 58`** | **Long Land** | — |
| └── *`52, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 75`** | **Super Jump Start** | — |
| └── *`40, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`1, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 76** |
| **`[Statedef 76`** | **Super Jump** | — |
| └── *`50, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`230, 1`* | `type = PlaySnd` | Plays sound asset: `50, 1` |
| └── *`50, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`110`* | `type = explod` | Executes `explod` routine. |
| └── *`50, 3`* | `type = null` | ChangeAnim |
| **`[Statedef 100`** | **Run forward** | — |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 101** |
| └── *`160,`* | `type = PlaySnd` | Plays sound asset: `100, 1` |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 101** |
| **`[Statedef 101`** | **Run Stop** | — |
| └── *`100, 1`* | `type = playsnd` | Plays sound asset: `101,0` |
| └── *`100, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 3`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`100, 2`* | `type = ctrlset` | Executes `ctrlset` routine. |
| └── *`100, 4`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 102`** | **Airdash** | — |
| └── *`1, 3`* | `type = ctrlset` | Executes `ctrlset` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `102, 0` |
| └── *`1, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`110`* | `type = explod` | Executes `explod` routine. |
| └── *`102, 3`* | `type = varset` | Executes `varset` routine. |
| └── *`102, 3`* | `type = velset` | Executes `velset` routine. |
| └── *`102, 3`* | `type = null` | velset |
| └── *`102, 3`* | `type = veladd` | Executes `veladd` routine. |
| └── *`102, 0`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`102, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 103`** | **Airdash** | — |
| └── *`1, 3`* | `type = ctrlset` | Executes `ctrlset` routine. |
| └── *`1, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`110`* | `type = explod` | Executes `explod` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `102, 0` |
| └── *`103, 3`* | `type = varset` | Executes `varset` routine. |
| └── *`103, 3`* | `type = velset` | Executes `velset` routine. |
| └── *`103, 3`* | `type = null` | velset |
| └── *`103, 3`* | `type = veladd` | Executes `veladd` routine. |
| └── *`103, 0`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`103, 3`* | `type = ChangeState` | Redirects player to **State 51** |
| **`[Statedef 105`** | **Hop backwards** | — |
| └── *`105, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`160,`* | `type = PlaySnd` | Plays sound asset: `160, 0` |
| └── *`3001,`* | `type = afterimage` | Executes `afterimage` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`215, Effect`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`105, 2`* | `type = nothitby` | Executes `nothitby` routine. |
| └── *`105, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 106`** | **Hop backwards (land)** | — |
| └── *`106, 1`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`106, 2`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`106, 3`* | `type = MakeDust` | Executes `MakeDust` routine. |
| └── *`106, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 120`** | **GUARD (start)** | — |
| └── *`120, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`120, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 5`* | `type = ChangeState` | Redirects player to **State 130 + (statetype = C) + (statetype = A)*2** |
| └── *`120, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 130`** | **Stand guard (guarding)** | — |
| └── *`130, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`130, Hi to Lo`* | `type = ChangeState` | Redirects player to **State 131** |
| └── *`130, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 131`** | **Crouch guard (guarding)** | — |
| └── *`131, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`131, Lo to Hi`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`131, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 132`** | **Air guard (guarding)** | — |
| └── *`132, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`132, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`132, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`132, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`132, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`132, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`132, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| └── *`132, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 140`** | **Guard (end)** | — |
| └── *`140, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`140, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Lo to Hi`* | `type = StateTypeSet` | value = (statetype = C)*11 + (statetype = A)*51 |
| **`[Statedef 150`** | **Stand guard hit (shaking)** | — |
| └── *`150, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`150, 2`* | `type = ChangeState` | Redirects player to **State 151 + 2*(command = "holddown")** |
| └── *`150, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`150, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`150, 3`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 151`** | **Stand guard hit (knocked back)** | — |
| └── *`151, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`151, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`151, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`151, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`151, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`151, 4`* | `type = ChangeState` | Redirects player to **State 130** |
| **`[Statedef 152`** | **Crouch guard hit (shaking)** | — |
| └── *`152, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`152, 3`* | `type = ChangeState` | Redirects player to **State 151 + 2*(command = "holddown")** |
| └── *`152, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`152, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`152, 4`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 153`** | **Crouch guard hit (knocked back)** | — |
| └── *`153, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`153, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`153, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`153, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, 4`* | `type = ChangeState` | Redirects player to **State 131** |
| **`[Statedef 153`** | **Crouch guard hit (knocked back)** | — |
| └── *`153, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`153, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`153, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`153, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, 4`* | `type = ChangeState` | Redirects player to **State 131** |
| **`[Statedef 154`** | **Air guard hit (shaking)** | — |
| └── *`154, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`154, 2`* | `type = ChangeState` | Redirects player to **State 155** (*AGUARDHIT2*) |
| └── *`154, 3`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 154`** | **Air guard hit (shaking)** | — |
| └── *`154, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`154, 2`* | `type = ChangeState` | Redirects player to **State 155** (*AGUARDHIT2*) |
| └── *`154, 3`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 155`** | **Air guard hit (knocked away)** | — |
| └── *`155, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`155, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`155, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`155, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`155, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`155, 6`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 155`** | **Air guard hit (knocked away)** | — |
| └── *`155, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`155, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`155, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`155, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`155, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`155, 6`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 170`** | **Lose (time over)** | — |
| └── *`170, 1`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 175`** | **Draw game (time over)** | — |
| └── *`175, 1`* | `type = ChangeState` | Redirects player to **State 170** |
| └── *`175, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`175, 3`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 190`** | **Pre-intro** | — |
| └── *`190, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`190, 2`* | `type = ChangeState` | Redirects player to **State 191** |
| └── *`190, 2`* | `type = ChangeState` | Redirects player to **State 192** |
| **`[Statedef 191`** | **Intro (override this state to give character an intro)** | — |
| └── *`191, 1`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3090`** | **-** | — |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`813,2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | S,A,C,L |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`814, ChangeState`* | `type = changestate` | Redirects player to **State 6050** |
| **`[Statedef 4090`** | **-** | — |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`813,2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | S,A,C,L |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`814, ChangeState`* | `type = changestate` | Redirects player to **State 6050** |
| **`[Statedef 4120`** | **-** | — |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`813,2`* | `type = Velset` | Executes `Velset` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | S,A,C,L |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`814, ChangeState`* | `type = changestate` | Redirects player to **State 6050** |
| **`[Statedef 4130`** | **-** | — |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`813,2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | S,A,C,L |
| └── *`0, StateTypeSet`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`814, ChangeState`* | `type = changestate` | Redirects player to **State 6050** |
| **`[Statedef 5000`** | **Stand get-hit (shaking)** | — |
| └── *`5000, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5000, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5000, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5000, FFB Light`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`5000, FFB Medium`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`5000, FFB Hard`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5000+random%3, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5000+random%3, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5000+random%3, 0` |
| └── *`5000, 6`* | `type = ChangeState` | Redirects player to **State 5001** (*Stand get-hit (knocked back)*) |
| └── *`5000, 7`* | `type = ChangeState` | Redirects player to **State 5030** |
| **`[Statedef 5001`** | **Stand get-hit (knocked back)** | — |
| └── *`5001, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5001, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5001, 3`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5001, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5001, 5`* | `type = DefenceMulSet` | Executes `DefenceMulSet` routine. |
| └── *`5001, 6`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5010`** | **Crouch get-hit (shaking)** | — |
| └── *`5010, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5010, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5010, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5010, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5010, 5`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5010, 6`* | `type = ChangeState` | Redirects player to **State 5011** (*Crouch get-hit (knocked back)*) |
| └── *`5010, 7`* | `type = ChangeState` | Redirects player to **State 5030** |
| └── *`5010, FFB Light`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`5010, FFB Medium`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5000, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5001, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5002, 0` |
| └── *`5010, FFB Hard`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 5011`** | **Crouch get-hit (knocked back)** | — |
| └── *`5011, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5011, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5011, 3`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5011, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5011, 5`* | `type = DefenceMulSet` | Executes `DefenceMulSet` routine. |
| └── *`5011, 6`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 5020`** | **Air get-hit (shaking)** | — |
| └── *`5020, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 3`* | `type = ChangeAnim` | 5051 - 4 + type |
| └── *`5020, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5020, 5`* | `type = ChangeState` | Redirects player to **State 5030** |
| └── *`5020, FFB Light`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5000, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5001, 0` |
| └── *`1, 0`* | `type = playsnd` | Plays sound asset: `5002, 0` |
| └── *`5020, FFB Medium`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`5020, FFB Hard`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 5030`** | **Air get-hit (knocked away)** | — |
| └── *`5030, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5030, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5030, 3`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5030, 3`* | `type = ChangeState` | Redirects player to **State 5040** (*HITA_RECOV*) |
| └── *`5030, 4`* | `type = ChangeState` | Redirects player to **State 5050** (*HITA_FALL*) |
| └── *`5030, 6`* | `type = ChangeState` | Redirects player to **State 5035** (*Air get-hit (transition)*) |
| **`[Statedef 5035`** | **Air get-hit (transition)** | — |
| └── *`5035, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5035, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5035, 3`* | `type = ChangeState` | Redirects player to **State 5040** (*HITA_RECOV*) |
| └── *`5035, 4`* | `type = ChangeState` | Redirects player to **State 5050** (*HITA_FALL*) |
| **`[Statedef 5040`** | **Air get-hit (recovering in air, not falling)** | — |
| └── *`5040, 1`* | `type = ChangeState` | Redirects player to **State 5050** |
| └── *`5040, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5040, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`5040, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`5040, 5`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5040, 6`* | `type = ChangeState` | Redirects player to **State 52** (*Jump land*) |
| **`[Statedef 5050`** | **Air get-hit (falling)** | — |
| └── *`5050, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5050, 3`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`5050, 5`* | `type = ChangeState` | Redirects player to **State 5210** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 6`* | `type = ChangeState` | Redirects player to **State 5100** (*HIT_BOUNCE*) |
| **`[Statedef 5070`** | **Tripped get-hit (shaking)** | — |
| └── *`5070, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5070, 2`* | `type = ChangeState` | Redirects player to **State 5071** |
| └── *`5070, 3`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 5071`** | **Tripped get-hit (knocked away)** | — |
| └── *`5071, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5071, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5071, 3`* | `type = ChangeState` | Redirects player to **State 5110** |
| **`[Statedef 5080`** | **Downed get-hit (shaking)** | — |
| └── *`5080, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5080, 2`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`5080, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5080, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5080, 4`* | `type = ChangeState` | Redirects player to **State 5081** (*Downed get-hit (knocked back)*) |
| └── *`5080, 5`* | `type = ChangeState` | Redirects player to **State 5030** (*Air get-hit (knocked away)*) |
| **`[Statedef 5081`** | **Downed get-hit (knocked back)** | — |
| └── *`5081, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5081, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5081, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5081, 4`* | `type = ChangeState` | Redirects player to **State 5110** (*Downed get-hit (lying down)*) |
| **`[Statedef 5100`** | **Downed get-hit (hit ground from fall)** | — |
| └── *`5100, 2004.04.14 behavior`* | `type = null` | VelSet |
| └── *`5100, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`5100, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5100, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 4`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5100, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5100, 6`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5100, 7`* | `type = ChangeState` | Redirects player to **State 5110** (*Downed get-hit (lying down)*) |
| └── *`5100, 8`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5100, 9`* | `type = HitFallDamage` | Executes `HitFallDamage` routine. |
| └── *`5100, 10`* | `type = PlaySnd` | Plays sound asset: `F7, (sysvar(1) > (20)) + (sysvar(1) > (56))` |
| └── *`5100, 11`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`5100, 12`* | `type = ChangeState` | Redirects player to **State 5101** (*Downed get-hit (bounce off ground)*) |
| └── *`5100, 13`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 5101`** | **Downed get-hit (bounce off ground)** | — |
| └── *`5101, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5101, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5101, 3`* | `type = HitFallVel` | Executes `HitFallVel` routine. |
| └── *`5101, 4`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5101, 5`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5101, 6`* | `type = ChangeState` | Redirects player to **State 5110** |
| **`[Statedef 5110`** | **Downed get-hit (lying down)** | — |
| └── *`5110, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`5110, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 4`* | `type = HitFallDamage` | Executes `HitFallDamage` routine. |
| └── *`5110, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5110, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5110, 6`* | `type = PlaySnd` | Plays sound asset: `F7, (sysvar(1) > (20)) + (sysvar(1) > (56))` |
| └── *`5110, 7`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5110, 8`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5110, 9`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 10`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5110, 11`* | `type = ChangeState` | Redirects player to **State 5150** |
| └── *`5110, 12`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5110, 13`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5110, 15`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| └── *`5110, 16`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 5120`** | **Downed get-hit (getting up)** | — |
| └── *`5120, 1a`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120, 1b`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5120,`* | `type = Turn` | Executes `Turn` routine. |
| └── *`5120, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5120, 3`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5120, 4`* | `type = HitFallSet` | Executes `HitFallSet` routine. |
| └── *`5120, 5`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5120, 6`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5120, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5150`** | **Downed get-hit (lying defeated)** | — |
| └── *`5150, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 5`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5150, 6`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5150, 7`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5150, 8`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 5200`** | **Air get-hit (fall recovery on ground; still falling)** | — |
| └── *`5200, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5200, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5200, 3`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 5201`** | **Air get-hit (fall recovery on ground)** | — |
| └── *`195, 1`* | `type = playsnd` | Plays sound asset: `5210,0+random%3` |
| └── *`195, 1`* | `type = playsnd` | Plays sound asset: `5200,0` |
| └── *`5201, 1`* | `type = Turn` | Executes `Turn` routine. |
| └── *`5201, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5201, 3`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5201, 4`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5201, 5`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`5201, 6`* | `type = Explod` | Executes `Explod` routine. |
| **`[Statedef 5210`** | **Air get-hit (fall recovery in air)** | — |
| └── *`195, 1`* | `type = playsnd` | Plays sound asset: `5200,0` |
| └── *`5210, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`5210, 1`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`5210, 2`* | `type = Turn` | Executes `Turn` routine. |
| └── *`5210, 2002.04.14 behavior 1`* | `type = null` | VelMul |
| └── *`5210, 2002.04.14 behavior 2`* | `type = null` | VelAdd |
| └── *`5210, 2002.04.14 behavior 3`* | `type = null` | VelMul |
| └── *`5210, 2002.04.14 behavior 4`* | `type = null` | VelAdd |
| └── *`5210, 2002.04.14 behavior 5`* | `type = null` | VelAdd |
| └── *`5210, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5210, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5210, 2`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5210, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5210, 3`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`5210, 4`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`5210, 5`* | `type = VelAdd` | Gravity |
| └── *`5210, 5`* | `type = ChangeState` | Redirects player to **State 52** (*Jump land*) |
| **`[Statedef 5500`** | **Continue screen animation** | — |
| └── *`5500, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 5875`** | **Stagger** | — |
| └── *`0, HitFallSet`* | `type = HitFallSet` | Executes `HitFallSet` routine. |
| └── *`0,`* | `type = Turn` | Executes `Turn` routine. |
| └── *`0, HitVelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, HitVelSet`* | `type = Velmul` | Executes `Velmul` routine. |
| └── *`0, HitVelSet`* | `type = posset` | Executes `posset` routine. |
| └── *`8999, Anim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`8999, Anim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`8999, Anim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`8999, State`* | `type = selfstate` | Executes `selfstate` routine. |
| **`[Statedef 5876`** | **Custom Move/State** | — |
| └── *`3000,`* | `type = screenbound` | Executes `screenbound` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`813,1`* | `type = Velset` | Executes `Velset` routine. |
| └── *`813,1`* | `type = Velset` | Executes `Velset` routine. |
| └── *`813,`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| **`[Statedef 5877`** | **Custom Move/State** | — |
| └── *`3000,`* | `type = screenbound` | Executes `screenbound` routine. |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`813,`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| **`[Statedef 5877`** | **Custom Move/State** | — |
| └── *`3000,`* | `type = screenbound` | Executes `screenbound` routine. |
| └── *`814, 4`* | `type = PlaySnd` | Plays sound asset: `F7, 0` |
| └── *`814,1`* | `type = Velset` | Executes `Velset` routine. |
| └── *`814,2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`814,`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| └── *`814, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`814, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`814, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`814, ChangeState`* | `type = selfstate` | Executes `selfstate` routine. |
| **`[Statedef 5900`** | **Initialize (at the start of the round)** | — |
| └── *`5900, 1`* | `type = VarRangeSet` | Executes `VarRangeSet` routine. |
| └── *`5900, 2`* | `type = VarRangeSet` | Executes `VarRangeSet` routine. |
| └── *`5900, 3`* | `type = Null` | Executes `Null` routine. |
| └── *`5900, 4`* | `type = ChangeState` | Redirects player to **State 190** |
| └── *`5900, 4`* | `type = ChangeState` | Redirects player to **State 190** |
| └── *`5900, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 5990`** | **Custom Move/State** | — |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, PalFXWiz`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`3000,`* | `type = screenbound` | Executes `screenbound` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, PosSet`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`0, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`813,`* | `type = PlayerPush` | Executes `PlayerPush` routine. |
| **`[Statedef 6050`** | **Air get-hit (falling)** | — |
| └── *`5050, 1`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`5110, 12`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5050, 2`* | `type = changeanim` | Executes `changeanim` routine. |
| └── *`5050, 3`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5050, 4`* | `type = ChangeState` | Redirects player to **State 5200** (*HITFALL_RECOVER*) |
| └── *`5050, 5`* | `type = ChangeState` | Redirects player to **State 5210** (*HITFALL_AIRRECOVER*) |
| └── *`5050, 6`* | `type = ChangeState` | Redirects player to **State 5100** (*HIT_BOUNCE*) |
| **`[Statedef 6070`** | **Tripped get-hit (shaking)** | — |
| └── *`5070, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5070, 2`* | `type = selfState` | Executes `selfState` routine. |
| └── *`5070, 3`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 6071`** | **Tripped get-hit (knocked away)** | — |
| └── *`5071, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5071, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`5071, 3`* | `type = ChangeState` | Redirects player to **State 5110** |
| **`[Statedef 6080`** | **Downed get-hit (shaking)** | — |
| └── *`5080, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5080, 2`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`5080, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5080, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5080, 4`* | `type = selfState` | Downed get-hit (knocked back) |
| └── *`5080, 5`* | `type = selfState` | Air get-hit (knocked away) |
| **`[Statedef 6081`** | **Downed get-hit (knocked back)** | — |
| └── *`5081, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`5081, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5081, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5081, 4`* | `type = selfState` | Downed get-hit (lying down) |
| **`[Statedef 6100`** | **Downed get-hit (hit ground from fall)** | — |
| └── *`5100, 2004.04.14 behavior`* | `type = null` | VelSet |
| └── *`5100, EnvShake`* | `type = FallEnvShake` | Executes `FallEnvShake` routine. |
| └── *`5100, Var`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`5100, 2`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 3`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`5100, 4`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`5100, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`5100, 6`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`5100, 7`* | `type = selfState` | Downed get-hit (lying down) |
| └── *`5100, 8`* | `type = Explod` | Executes `Explod` routine. |
| └── *`5100, 9`* | `type = HitFallDamage` | Executes `HitFallDamage` routine. |
| └── *`5100, 10`* | `type = PlaySnd` | Plays sound asset: `F7, (sysvar(1) > (20)) + (sysvar(1) > (56))` |
| └── *`5100, 11`* | `type = PosFreeze` | Executes `PosFreeze` routine. |
| └── *`5100, 12`* | `type = selfState` | Downed get-hit (bounce off ground) |
| └── *`5100, 13`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |

***
[<-Back to Wiki Home](Home)
