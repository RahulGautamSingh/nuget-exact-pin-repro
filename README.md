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

## Run it (no GitHub token needed — local platform, dry run)

`--platform=local` runs extract + lookup against the current directory and prints
what it *would* do, without creating branches or PRs.

### Option 1 — released Renovate (proves the merged fix is live)

```bash
cd nuget-exact-pin-repro
LOG_LEVEL=info npx --yes renovate \
  --platform=local \
  --dry-run=lookup
```

### Option 2 — from your source checkout (to test a specific commit/branch)

```bash
cd ~/rahtes/nuget-exact-pin-repro
LOG_LEVEL=info node ~/rahtes/renovate/lib/renovate.ts \
  --platform=local \
  --dry-run=lookup
```

## What to look for

In the log, each dependency reports an `updates` array. Verified output from a
`--platform=local --dry-run=lookup` run against this repo:

```
"depName": "Newtonsoft.Json", "currentValue": "[13.0.1]", updates: [ "newValue": "[13.0.4]" ]
"depName": "Serilog",         "currentValue": "4.0.1",     updates: [ "newValue": "4.3.1"    ]
"depName": "Polly",           "currentValue": "[8.4.0,)",  updates: [ "newValue": "[8.7.0,)" ]
```

The non-empty `updates` for `[13.0.1]` is the answer: **yes, an exact `[x]` pin is
updated by default.** If you instead want `[x]` left untouched, that is opt-out via
a packageRule (see below) — it is not the default.

> Note: when run under Node < 24 the process prints an "Unsupported node
> environment" error and exits non-zero *after* the lookup — the extraction and
> lookup data above are still complete and valid. Run under Node 24 for a clean exit.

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
