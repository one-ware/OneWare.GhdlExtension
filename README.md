# OneWare.GhdlExtension


![image](https://github.com/ProtopSolutions/OneWare.GhdlExtension/assets/25281882/b81602ef-9c8c-4136-9c82-81838c48abbc)

[GHDL](https://github.com/ghdl/ghdl) Integration for OneWare Studio.

[![Test](https://github.com/one-ware/OneWare.GhdlExtension/actions/workflows/test.yml/badge.svg)](https://github.com/one-ware/OneWare.GhdlExtension/actions/workflows/test.yml)
[![Build](https://github.com/one-ware/OneWare.GhdlExtension/actions/workflows/publish.yml/badge.svg)](https://github.com/one-ware/OneWare.GhdlExtension/actions/workflows/publish.yml)

## Development

Needs the .NET SDK 11. The OneWare version is pinned in `global.json`.

```sh
dotnet build
dotnet run --project src/OneWare.GhdlExtension   # starts OneWare Studio with the extension
```

To build against a local [OneWare](https://github.com/one-ware/OneWare) checkout, copy `OneWare.local.props.example` to
`OneWare.local.props`. See the
[plugin developer guide](https://github.com/one-ware/OneWare/blob/main/docs/PluginDevelopment.md) for more.
