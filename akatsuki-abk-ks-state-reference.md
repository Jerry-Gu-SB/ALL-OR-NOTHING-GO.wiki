# AKATSUKI-ABK-KS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `AKATSUKI-ABK-KS.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 3000`** | **ԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgO`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, Ĺ`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, wӵ߹`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3001** |
| **`[Statedef 3001`** | **ԷRӲֱ** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3002** |
| **`[Statedef 3002`** | **ԷRӲֱK** | — |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3003`** | **ԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2,ҥå`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3004`** | **wӵ߹** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 3010`** | **߹ԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgO`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, Ĺ`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, wӵ߹`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3011** |
| **`[Statedef 3011`** | **߹ԷRӲֱ** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, ChangeState`* | `type = ChangeState` | Redirects player to **State 3012** |
| **`[Statedef 3012`** | **߹ԷRӲֱK** | — |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, Pos0`* | `type = PosSet` | Executes `PosSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3013`** | **߹ԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3014`** | **wӵ߹** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 11** |
| **`[Statedef 3020`** | **йԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgO`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `20, 0` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3000, 0` |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, Explod`* | `type = Explod` | Executes `Explod` routine. |
| └── *`3000, Ĺ`* | `type = ReversalDef` | Executes `ReversalDef` routine. |
| └── *`3000, wӵ߹`* | `type = HitOverRide` | Executes `HitOverRide` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3021`** | **йԷRӲֱ** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3022`** | **йԷRӲֱK** | — |
| └── *`3000, ԕrgp`* | `type = VarAdd` | Executes `VarAdd` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3023`** | **йԷR** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, cancelON`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Voice`* | `type = PlaySnd` | Plays sound asset: `3003, 0` |
| └── *`3023, ٶȱ(Vel X)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3023, ٶȱ(Vel Y)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, HitDef`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`3003, Combovar`* | `type = Varset` | Executes `Varset` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |
| **`[Statedef 3024`** | **wӵ߹** | — |
| └── *`-2, cancelOFF`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`46000, ԷRʥ󥹱ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`1ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԳɹƩ`2ʾ`* | `type = Explod` | Executes `Explod` routine. |
| └── *`46000, ԷRHelper`* | `type = Helper` | Executes `Helper` routine. |
| └── *`-2, Snd`* | `type = PlaySnd` | Plays sound asset: `3, 3` |
| └── *`-2, Pause`* | `type = Pause` | Executes `Pause` routine. |
| └── *`3023, ٶȱ(Vel X)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3023, ٶȱ(Vel Y)`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`-2, Vel0`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`-2, grv`* | `type = veladd` | Executes `veladd` routine. |
| └── *`3003, ԥꥻå`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, BA()`* | `type = VarSet` | Executes `VarSet` routine. |
| └── *`3003, Ʃ``* | `type = ChangeState` | Redirects player to **State var(1)** |
| └── *`-2, CtrlSet`* | `type = CtrlSet` | Executes `CtrlSet` routine. |
| └── *`-2, EndState`* | `type = ChangeState` | Redirects player to **State 52** |

***
[<-Back to Wiki Home](Home)
