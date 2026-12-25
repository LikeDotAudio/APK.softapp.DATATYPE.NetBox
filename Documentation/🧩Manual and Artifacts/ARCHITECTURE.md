# Architecture: DATATYPE.NetBox

A static page with no build step. `index.html` loads `js/netboxApp.js`.

| Part | File | Role |
|---|---|---|
| page wiring | `js/netboxApp.js` | tables, buttons, `describe()`, download, save and open |
| CSV | `js/netbox.js` | the two CSV writers |
| CAD block | `js/netboxHost.js` | sample, block in and out, discovered device |
| IFC twin | `js/netboxIfc.js`, `js/netIfc.js` | devices and cables as IFC4X3_ADD2 |
| filter | `config/discovered.json` | which bus things the panel lists |
| shared | `vendor/` | softapp client, table, contracts |

## Data flow

```text
CAD block / .json / .ifc ─┐
⚡ Discovered (bus) ───────┼─▶ state {devices, cables} ─▶ CSV text ─▶ download
typed rows ───────────────┘                          └▶ CAD, or .json + .ifc
```

The sync to a live NetBox server runs outside this repository.
