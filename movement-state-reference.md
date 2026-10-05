# MOVEMENT — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Movement.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef 101`** | **StepDash** | — |
| └── *`0, Mapadd`* | `type = MapSet` | Executes `MapSet` routine. |
| └── *`0, VelSet`* | `type = VelSet` | Executes `VelSet` routine. |
| └── *`0, VelSet`* | `type = VelMul` | Executes `VelMul` routine. |
| └── *`0, AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`101, PlaySnd`* | `type = PlaySnd` | Plays sound asset: `0,1` |
| └── *`0, Play Voice 0`* | `type = PlaySnd` | Plays sound asset: `100,0` |
| └── *`0, Play Voice 1`* | `type = PlaySnd` | Plays sound asset: `100,1` |
| └── *`0, Play Voice 2`* | `type = PlaySnd` | Plays sound asset: `100,2` |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`6061, Effect`* | `type = Explod` | Executes `Explod` routine. |
| └── *`106, ChangeState`* | `type = ChangeState` | Redirects player to **State 10** |
| └── *`106, ChangeState`* | `type = ChangeState` | Redirects player to **State 0** |

***
[<-Back to Wiki Home](Home)
