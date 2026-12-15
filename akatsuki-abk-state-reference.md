# AKATSUKI-ABK — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `AKATSUKI-ABK.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 0`** | **EׂĂ̓̊_B{IɓI炱̃Xe[gɖ߂Ă܂B** | — |
| └── *`0, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`0, ʒu`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`0, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 5050** (*ĂȂꍇXe[g5050*) |
| └── *`0, wp[`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| **`[Statedef 19`** | **OiE** | — |
| └── *`19, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`19, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`19, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`19, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`19,`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`19, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 20`** | **Custom Move/State** | — |
| └── *`20, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`20, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`20, 0`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`20, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`20,`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`20, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 39`** | **AI Jump Start** | — |
| └── *`39, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`39, 2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`39, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`20, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`39, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`39, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`39, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 40`** | **Jump Start** | — |
| └── *`40, 1`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 2`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`40, 0`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`20, 4`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`40, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`40, 6`* | `type = ChangeState` | Redirects player to **State 50** |
| **`[Statedef 45`** | **E{Iɒnł̃WvƂقړłB** | — |
| └── *`-2, AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`45, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`45,`* | `type = PlaySnd` | Plays sound asset: `3, 4` |
| └── *`45, ϐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, ϐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, ϐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`45, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`45, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| **`[Statedef 50`** | **EWvJnIƓɂ̃Xe[gɔт܂B** | — |
| └── *`-2, AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`50, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`50, time`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`50,`* | `type = PlaySnd` | Plays sound asset: `10, 1` |
| **`[Statedef 52`** | **n** | — |
| └── *`52,`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`52, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`52, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`52, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`52, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`52, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`52, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`52, ʒu`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`52, ϐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, ϐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`52, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 99`** | **tgXebv** | — |
| └── *`99, ύX`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`99, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`99, d`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, Sound`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`100, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`99, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 101** |
| **`[Statedef 100`** | **Custom Move/State** | — |
| └── *`100, AI`* | `type = Changestate` | Redirects player to **State 0** |
| └── *`100, ύX`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`100, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`100, d`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, Sound`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`100, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`100, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 101** |
| **`[Statedef 101`** | **tgXebvn** | — |
| └── *`101, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`101, ʒu`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`101, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 105`** | **obNXebv** | — |
| └── *`105`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`105, ړx`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`105, ~`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`-2, Sound`* | `type = PlaySnd` | Plays sound asset: `3, 4` |
| └── *`100, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, ɖ߂`* | `type = Changestate` | Redirects player to **State 0** |
| **`[Statedef 120`** | **GUARD (start)** | — |
| └── *`120, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`120, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`120, 5`* | `type = ChangeState` | Redirects player to **State 130 + (statetype = C) + (statetype = A)*2** |
| └── *`120, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 130`** | **STAND GUARD (guarding)** | — |
| └── *`130, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`130, Hi to Lo`* | `type = ChangeState` | Executes `ChangeState` routine. |
| └── *`130, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 131`** | **CROUCH GUARD (guarding)** | — |
| └── *`131, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`131, Lo to Hi`* | `type = ChangeState` | Executes `ChangeState` routine. |
| └── *`131, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 132`** | **AIR GUARD (guarding)** | — |
| └── *`132, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`132, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`132, 3`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`132, 4`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`132, 5`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 131** |
| └── *`132, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| └── *`132, Stop Guarding`* | `type = ChangeState` | Redirects player to **State 140** |
| **`[Statedef 140`** | **GUARD (end)** | — |
| └── *`140, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`140, 2`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 3`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, 4`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`140, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| **`[Statedef 150`** | **K[hiqbgdj** | — |
| └── *`-2,AK[h␳`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`150, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`150, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 151 + 2*ifelse((var(59) <= 0),(command = "holddown"),0)** |
| └── *`150, ԕύX`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`150, ԕύX`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`150, Rg[̐U`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 151`** | **SGUARDHIT2 (knocked back)** | — |
| └── *`151, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`151, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`151, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`151, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`151, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`151, 4`* | `type = ChangeState` | Redirects player to **State 130** |
| **`[Statedef 152`** | **Ⴊ݃K[hiqbgdj** | — |
| └── *`-2,AK[h␳`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`152, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`152, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 151 + 2*ifelse((var(59) <= 0),(command = "holddown"),1)** |
| └── *`152, ԕύX`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`152, ԕύX`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`152, Rg[̐U`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 153`** | **CGUARDHIT2 (knocked back)** | — |
| └── *`153, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`153, 2`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`153, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`153, Hi to Lo`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, Lo to Hi`* | `type = StateTypeSet` | Executes `StateTypeSet` routine. |
| └── *`153, 4`* | `type = ChangeState` | Redirects player to **State 131** |
| **`[Statedef 154`** | **󒆃K[hiqbgdj** | — |
| └── *`-2,AK[h␳`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`154, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`154, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 155** (*AGUARDHIT2*) |
| └── *`154, Rg[̐U`* | `type = ForceFeedback` | Executes `ForceFeedback` routine. |
| **`[Statedef 155`** | **AGUARDHIT2 (knocked away)** | — |
| └── *`helpersucks`* | `type = destroyself` | Executes `destroyself` routine. |
| └── *`155, 1`* | `type = HitVelSet` | Executes `HitVelSet` routine. |
| └── *`155, 2`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`155, 3`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`155, 4`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`155, 5`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`155, 6`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 130** |
| └── *`155, 6`* | `type = ChangeState` | Redirects player to **State 131** |
| └── *`155, 7`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 170`** | **^CI[o[ij** | — |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `5000, 0` |
| **`[Statedef 180`** | **|[Yicommon1.cnsɂ͖ǁARXe[gj** | — |
| └── *`180, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 181** |
| └── *`180, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 182** |
| **`[Statedef 181`** | **EhD** | — |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, VarAdd`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`181,AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| **`[Statedef 182`** | **|[Y1** | — |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `182, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `182, 1` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`182,AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| **`[Statedef 190`** | **Cg** | — |
| └── *`190`* | `type = ChangeState` | Redirects player to **State 191** |
| **`[Statedef 191`** | **Cg** | — |
| └── *`191, AjύX`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`191,`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`-2, VarRandom`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `190, Var(0)` |
| └── *`191, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 195`** | **1** | — |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`195, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 4000`** | **g** | — |
| └── *`4000, |WVC`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`4000,`* | `type = PlaySnd` | Plays sound asset: `3, 4` |
| └── *`4000, F`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`4000, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 4001** |
| **`[Statedef 4001`** | **Custom Move/State** | — |
| └── *`4001,-2`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`4001, |WVC`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`4001, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 4100`** | **h** | — |
| └── *`4100, |WVC`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`4100, Xe[gύX`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 4101`** | **󒆖h** | — |
| └── *`4101, x`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`4101, d`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`4101, n`* | `type = ChangeState` | Redirects player to **State 4100** |
| **`[Statedef 6000`** | **CH** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, AngleAdd`* | `type = AngleAdd` | Executes `AngleAdd` routine. |
| └── *`-2, AngleDraw`* | `type = AngleDraw` | Executes `AngleDraw` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State ifelse(Alive = 1,6001,5100)** |
| **`[Statedef 6001`** | **_E** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, Velmul`* | `type = Velmul` | Executes `Velmul` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6010`** | **葤_bV** | — |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6011** |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6011`** | **ˁˁˁˁˁˁˁˁˁˁ˕ǒt** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`-2, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6012** |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| **`[Statedef 6012`** | **ˁˁˁˁˁˁˁˁˁˁ˃_Eڍs** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6013** |
| **`[Statedef 6013`** | **ˁˁˁˁˁˁˁˁˁˁ˃_Eڍs2** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6015`** | **ˁˁˁˁˁˁˁˁˁˁ˕ǒt̋炢** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, ScreenBound`* | `type = ScreenBound` | Executes `ScreenBound` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6011** |
| **`[Statedef 6020`** | **oEh** | — |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State ifelse(Alive = 1,6021,5100)** |
| **`[Statedef 6021`** | **_E(oEh)** | — |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, Velset`* | `type = Velset` | Executes `Velset` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State ifelse(Alive = 1,6022,5100)** |
| **`[Statedef 6022`** | **_E** | — |
| └── *`-2, ChangeAnim2`* | `type = ChangeAnim2` | Executes `ChangeAnim2` routine. |
| └── *`-2, Velmul`* | `type = Velmul` | Executes `Velmul` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6030`** | **JE^[C[** | — |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6031** |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 6031`** | **Custom Move/State** | — |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Turn`* | `type = Turn` | Executes `Turn` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 6032** |
| **`[Statedef 6032`** | **˕Ԃ** | — |
| └── *`-2, ChangeAnim`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`-2, Velset`* | `type = Velset` | Executes `Velset` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, SelfState`* | `type = SelfState` | Executes `SelfState` routine. |
| **`[Statedef 10000`** | **AINpwp[** | — |
| └── *`10000,ԈႢŖ{̂痧ֈڍs`* | `type = selfstate` | Executes `selfstate` routine. |
| └── *`10000,vC[`* | `type = varset` | Executes `varset` routine. |
| └── *`10000,`* | `type = DestroySelf` | Executes `DestroySelf` routine. |
| └── *`10000,vC[`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`10000,׸ON`* | `type = varset` | Executes `varset` routine. |
| **`[Statedef 50000`** | **Custom Move/State** | — |
| └── *`10000,ԈႢŖ{̂痧ֈڍs`* | `type = selfstate` | Executes `selfstate` routine. |
| └── *`30000, Hidden Level`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`30000`* | `type = assertspecial` | Executes `assertspecial` routine. |
| └── *`30000`* | `type = Nothitby` | Executes `Nothitby` routine. |
| └── *`30000`* | `type = posset` | Executes `posset` routine. |
| └── *`30000`* | `type = turn` | Executes `turn` routine. |
| └── *`-3, guardvar1`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar2`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar3`* | `type = varadd` | Executes `varadd` routine. |
| └── *`-3, guardvar3`* | `type = varadd` | Executes `varadd` routine. |
| └── *`-3, guardvar4`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`-3, guardvar5`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar6`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar7`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar8`* | `type = varset` | Executes `varset` routine. |
| └── *`-3, guardvar9`* | `type = varadd` | Executes `varadd` routine. |
| └── *`-3, guardvar10`* | `type = varadd` | Executes `varadd` routine. |
| └── *`-3, guardvar11`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = helper` | Executes `helper` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| **`[Statedef 50010`** | **Custom Move/State** | — |
| └── *`30000`* | `type = varset` | Executes `varset` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = varadd` | Executes `varadd` routine. |
| └── *`30000`* | `type = parentvarset` | Executes `parentvarset` routine. |
| └── *`30000`* | `type = destroyself` | Executes `destroyself` routine. |

***
[<-Back to Wiki Home](Home)
