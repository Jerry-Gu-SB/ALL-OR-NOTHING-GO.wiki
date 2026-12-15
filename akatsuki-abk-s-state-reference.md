# AKATSUKI-ABK-S — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `AKATSUKI-ABK-S.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 1000`** | **6Y** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `225, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1010`** | **6Z** | — |
| └── *`1010, Combovar`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`1010, Combovar`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`1010, Combovar`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`1010, Combovar2`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1010, Combovar3`* | `type = VarRandom` | Executes `VarRandom` routine. |
| └── *`1010, Combovar4`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1010, Combovar5`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 4` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `225, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1020`** | **J2Z** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1020, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1021** |
| **`[Statedef 1021`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`-2, RemoveExplod`* | `type = RemoveExplod` | Executes `RemoveExplod` routine. |
| └── *`-2, EnvShake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 5` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1100`** | **236X** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1105, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1110`** | **236Y** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1105, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1120`** | **236C** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1105, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1140`** | **J236X** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1105, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1141** |
| **`[Statedef 1141`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1150`** | **J236Y** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1115, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1151** |
| **`[Statedef 1151`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1160`** | **J236Z** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1100, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`1125, Helper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1161** |
| **`[Statedef 1161`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1200`** | **214X** | — |
| └── *`1300, Combovar`* | `type = null` | Executes `null` routine. |
| └── *`1300, Combovar2`* | `type = null` | Executes `null` routine. |
| └── *`1300, Combovar3`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1300, Combovar4`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1300, Combovar5`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1201** |
| **`[Statedef 1201`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`1301, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1301, Combovar2`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1210`** | **214Y** | — |
| └── *`1310, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1310, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1211** |
| **`[Statedef 1211`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1220`** | **214Z** | — |
| └── *`1300, Combovar5`* | `type = Varset` | Executes `Varset` routine. |
| └── *`1320, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 1` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1221** |
| **`[Statedef 1221`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EnvShake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 5` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1240`** | **J214X** | — |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1241** |
| **`[Statedef 1241`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1250`** | **J214Y** | — |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1251** |
| **`[Statedef 1251`** | **Custom Move/State** | — |
| └── *`1310, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1260`** | **J214Z** | — |
| └── *`1360, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1200, 1` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1261** |
| **`[Statedef 1261`** | **Custom Move/State** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EnvShake`* | `type = EnvShake` | Executes `EnvShake` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 5` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1300`** | **22X** | — |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1300, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1301** |
| **`[Statedef 1301`** | **Custom Move/State** | — |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1310`** | **22Y** | — |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1300, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1311** |
| **`[Statedef 1311`** | **Custom Move/State** | — |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1320`** | **22Z** | — |
| └── *`-2, Width`* | `type = Width` | Executes `Width` routine. |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`-2, StatetypeSet`* | `type = StatetypeSet` | Executes `StatetypeSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `1300, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = VelAdd` | Executes `VelAdd` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, CH`* | `type = TargetState` | Executes `TargetState` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 1321** |
| **`[Statedef 1321`** | **Custom Move/State** | — |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, PosY0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `10, 0` |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |

***
[<-Back to Wiki Home](Home)
