# SPECIALS — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Specials.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 1000`** | **236A - Crescent Edge - Start** | — |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 1001** |
| └── *`209, Just Frame Release`* | `type = ChangeState` | Redirects player to **State 1003** |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 1002** |
| **`[Statedef 1001`** | **236A - Normal** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1002`** | **236A - Charged** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1003`** | **236A - Perfect** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, Wallbounce Type Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1010`** | **236B - Crescent Edge - Start** | — |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`610, 2`* | `type = varset` | Executes `varset` routine. |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 1011** |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 1013** |
| └── *`0, ChangeState`* | `type = ChangeState` | Redirects player to **State 1012** |
| **`[Statedef 1011`** | **236B - Feint** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`0, Vel`* | `type = velset` | Executes `velset` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1012`** | **236B - Charged (Unblockable)** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1013`** | **236B - Perfect** | — |
| └── *`240, 1`* | `type = PlaySnd` | Plays sound asset: `0, 1` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`Pal, 1`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, Wallbounce Type Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1020`** | **236C Crescent Edge** | — |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`1120, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`1,`* | `type = explod` | Executes `explod` routine. |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`-2, Wallbounce Type Set`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`1000, 7`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1100`** | **22A Blood Cleaver** | — |
| └── *`1100, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1100, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1110`** | **22B Blood Cleaver** | — |
| └── *`1,`* | `type = nothitby` | Executes `nothitby` routine. |
| └── *`1110, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1110, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1110, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| **`[Statedef 1120`** | **22C Blood Cleaver** | — |
| └── *`1,`* | `type = nothitby` | Executes `nothitby` routine. |
| └── *`1200, 6`* | `type = explod` | Executes `explod` routine. |
| └── *`1300, Blink`* | `type = PalFX` | Executes `PalFX` routine. |
| └── *`1, 3`* | `type = playsnd` | Plays sound asset: `3000, 0` |
| └── *`1120, 1`* | `type = PlaySnd` | Plays sound asset: `0, 2` |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1110, 5`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`0, JORMUNGANDR DEFAULT HITDEF`* | `type = HitDef` | Executes `HitDef` routine. |
| └── *`1120, 5`* | `type = ChangeState` | Redirects player to **State 0** |

***
[<-Back to Wiki Home](Home)
