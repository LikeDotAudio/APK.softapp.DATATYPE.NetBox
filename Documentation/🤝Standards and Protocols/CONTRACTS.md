# Contracts: DATATYPE.NetBox

Paths are relative to this repository.

## Export block, `netbox_export`

| Field | Content | Kept by |
|---|---|---|
| `devices[]` | `name`, `deviceType`, `role`, `site`, `rack`, `position`, `status`, `serial`, `deviceId` | `js/netboxHost.js:5` |
| `cables[]` | `fromDevice`, `fromPort`, `toDevice`, `toPort`, `label`, optional `fromType`, `toType`, `status`, `cableType` | `js/netbox.js:25` |

A block without `devices` and `cables` is rejected with a message (`js/netboxApp.js:80`).

## CSV files

| File | Header | Kept by |
|---|---|---|
| `netbox-devices-export.csv` | `name,device_type,device_role,site,rack,position,status,serial` | `js/netbox.js:10` |
| `netbox-cables-export.csv` | `side_a_device,side_a_type,side_a_name,side_b_device,side_b_type,side_b_name,status,type,label` | `js/netbox.js:25` |

Each cell is quoted and a quote is doubled (`js/netbox.js:6`).

## IFC twin

`netbox_export.ifc` is IFC4X3_ADD2 (`js/netIfc.js:28`). The mapping is in the module header (`js/netboxIfc.js:3`). Writer `js/netboxIfc.js:35`; reader `js/netboxIfc.js:147`. The spine `js/netIfc.js` is shared by copy with the Topology page and two editors.

## Bus and configuration

| Item | Contract | Kept by |
|---|---|---|
| `Device/<kind>/<id>` | read through the shared Discovered panel | `js/netboxApp.js:60` |
| `config/discovered.json` | `kinds[]`: words that filter the list; empty means everything | `config/discovered.json:3` |
| Device identity | MAC, else serial, else agent; never the IP | `js/netboxHost.js:37` |

## Host protocol

The CAD opens this page in a frame or a window. The page then talks to the CAD over `cad.like.audio/host@1` through the shared APKSoftapp client (`vendor/apk-softapp`). The CAD publishes that protocol. This repository does not restate it.

| Item | Value | Kept by |
|---|---|---|
| Editor name | see table below | `js/netboxHost.js:7` |
| Block type | see table below | `js/netboxHost.js:8` |
| Connection | `APKSoftapp.connectHost` | `js/netboxHost.js:59` |

## `describe()` (the `?` panel)

The page declares its inputs, outputs, controls and problem codes (`js/netboxApp.js:55`). The problem codes are (`js/netboxApp.js:76`). Each code comes from the shared catalogue `contracts/problems/problems.json`.


| Name | Value |
|---|---|
| Editor | `NetBox DCIM Exporter` |
| Block type | `netbox_export` |

## Tests

`npm test` runs `node --test` over `tests/` (`package.json:7`).
