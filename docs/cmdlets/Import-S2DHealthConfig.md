# Import-S2DHealthConfig

Validates and activates a health-check configuration file that overrides the default scoring for every later [Get-S2DHealthStatus](Get-S2DHealthStatus.md) call in the current PowerShell session.

## Syntax

```powershell
Import-S2DHealthConfig [-Path] <string> [-Validate]
Import-S2DHealthConfig -Default
```

## Parameters

| Parameter | Type | Description |
|---|---|---|
| `-Path` | `string` (mandatory in the Load set) | The `health-checks.json` file. A relative path resolves against the current directory |
| `-Validate` | `switch` | Schema-check the file and return a result without activating it |
| `-Default` | `switch` | Clear any active override and use the shipped defaults |

## Validation rules

The file must be valid JSON with top-level `version` and `checks`. Each check needs `id`, `weight` and `title` and at least one threshold; each threshold needs `status`, `label` and `points`. Any violation throws with the full list.

## Output

A `PSCustomObject`: `validated`, `activated` or `reset` plus `checkCount`, `version` and `path` where relevant.

## Notes

The override is in memory only. It does not modify the installed module and ends with the session. Needs no cluster connection.

## Examples

```powershell
Import-S2DHealthConfig -Path C:\Temp\my-health-checks.json -Validate
Import-S2DHealthConfig -Path C:\Temp\my-health-checks.json
Import-S2DHealthConfig -Default
```
