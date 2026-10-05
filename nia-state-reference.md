# NIA — Character State Reference

> [!NOTE]
> This reference page is auto-generated directly from `Nia.cns`. Do not edit manually.

| State Number | Name / Input | Additional Notes |
| :--- | :--- | :--- |
| **`[Statedef -2`** | **Custom Move/State** | — |
| **`[Statedef 170`** | **Custom Move/State** | — |
| └── *`170, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| **`[Statedef 180`** | **Win state decider** | — |
| └── *`180, ChangeState`* | `type = ChangeState` | Redirects player to **State 181** |
| **`[Statedef 181`** | **Custom Move/State** | — |
| └── *`181, 1`* | `type = playsnd` | Plays sound asset: `180, ifelse(Random < 500, 0, 1)` |
| └── *`181, AssertSpecial`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| **`[Statedef 190`** | **==================================================** | — |
| └── *`190, NotHitBy`* | `type = NotHitBy` | Executes `NotHitBy` routine. |
| └── *`191, 1`* | `type = ChangeAnim` | Executes `ChangeAnim` routine. |
| └── *`191, Say 1st if P1`* | `type = varset` | Executes `varset` routine. |
| └── *`191, Say 1st if P1 release`* | `type = varset` | Executes `varset` routine. |
| └── *`191, 2`* | `type = AssertSpecial` | Executes `AssertSpecial` routine. |
| └── *`191, 3`* | `type = ChangeState` | Redirects player to **State 0** |
| └── *`190, Voice`* | `type = PlaySnd` | Plays sound asset: `190,0` |
| **`[Statedef 195`** | **Taunt** | — |
| └── *`181, 1`* | `type = playsnd` | Plays sound asset: `180, 0` |
| └── *`195, 2`* | `type = ChangeState` | Redirects player to **State 0** |

***
[<-Back to Wiki Home](Home)
