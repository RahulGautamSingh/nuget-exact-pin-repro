# NuGet `[1.0]` exact-pin reproduction (discussion #43762)

Question under test: **does Renovate open an update PR for an exact NuGet pin like `[13.0.1]` by default?**

`Repro.csproj` declares three forms:

| Ref | Declared | NuGet meaning | Result (verified) |
|-----|----------|---------------|-------------------|
| A | `Newtonsoft.Json` `[13.0.1]` | exact pin | **updated → `[13.0.4]`** |
| B | `Serilog` `4.0.1` | `>= 4.0.1` range | bumped → `4.3.1` (rangeStrategy=bump default) |
| C | `Polly` `[8.4.0,)` | min-only range | lower bound bumped → `[8.7.0,)` |

The exact pin `[13.0.1]` produces a non-empty `updates` array, so **yes — an
exact `[x]` pin is updated by default.**

## Opt out of updating exact pins (if desired)

```json
{
  "packageRules": [
    {
      "description": "Never update exact NuGet pins like [1.2.3]",
      "matchManagers": ["nuget"],
      "matchCurrentValue": "/^\\[[^,\\]]+\\]$/",
      "enabled": false
    }
  ]
}
```
