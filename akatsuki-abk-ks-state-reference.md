# AKATSUKI-ABK-KS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `AKATSUKI-ABK-KS.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 3000`** | **Uh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, ŌU`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, ѓU`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3001** |
| **`[Statedef 3001`** | **Uhd** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3002** |
| **`[Statedef 3002`** | **UhdI** | — |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3003`** | **Uh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,qbg`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3004`** | **ѓU** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3010`** | **ݍUh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, ŌU`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, ѓU`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3011** |
| **`[Statedef 3011`** | **ݍUhd** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3012** |
| **`[Statedef 3012`** | **ݍUhdI** | — |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3013`** | **ݍUh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3014`** | **ѓU** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3020`** | **󒆍Uh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԐݒ`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, ŌU`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, ѓU`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3021`** | **󒆍Uhd** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3022`** | **󒆍UhdI** | — |
| └── *`3000, UԌ`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3023`** | **󒆍Uh** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`3023, xۑ(Vel X)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3023, xۑ(Vel Y)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3024`** | **ѓU** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, UhAiEX\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v1\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, Ue[v2\`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, UhHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3023, xۑ(Vel X)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3023, xۑ(Vel Y)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`3003, UZbg`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, AU()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Xe[gڍs`* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |

***
[<-Back to Wiki Home](Home)
