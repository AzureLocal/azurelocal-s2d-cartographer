# Export-S2DHealthConfig

Writes the active health-check configuration (weights, thresholds and check definitions) to a JSON file so you can inspect and edit it, then load it with [Import-S2DHealthConfig](Import-S2DHealthConfig.md).

## Syntax

```powershell
Export-S2DHealthConfig [[-OutputPath] <string>]
```

## Parameters

| Parameter | Type | Default | Description |
|---|---|---|---|
| `-OutputPath` | `string` | `health-checks.json` in the current directory | Where to write the JSON |

## Behavior

- With no override active, the shipped `config/health-checks.json` is copied (the file keeps its canonical key order).
- With an override active (from `Import-S2DHealthConfig`), the active override is serialized instead.
- Throws if the module is not loaded or the shipped file is missing (incomplete install).
- Needs no cluster connection.

## Output

`System.IO.FileInfo` of the written file.

## Examples

```powershell
Export-S2DHealthConfig -OutputPath C:\Temp\my-health-checks.json
Export-S2DHealthConfig | Select-Object -ExpandProperty FullName
```

See [Customizing thresholds and weights](../collectors/health-checks.md#customizing-thresholds-and-weights).
