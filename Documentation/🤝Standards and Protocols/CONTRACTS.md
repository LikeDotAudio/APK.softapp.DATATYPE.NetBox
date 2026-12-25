# Contracts: DATATYPE.NetBox

Paths are relative to this repository.

## Export block, `netbox_export`

| Field | Content | Kept by |
|---|---|---|
| `devices[]` | `name`, `deviceType`, `role`, `site`, `rack`, `position`, `status`, `serial`, `deviceId` | `js/netboxHost.js:5` |
| `cables[]` | `fromDevice`, `fromPort`, `toDevice`, `toPort`, `label`, optional `fromType`, `toType`, `status`, `cableType` | `js/netbox.js:25` |

A loaded block without a `devices` or `cables` array loads that list empty and shows problem `bad_input` (`js/netboxApp.js:80`). An opened file without either array is refused (`js/netboxApp.js:136`).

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

The page declares its name, inputs, outputs, controls and problem codes (`js/netboxApp.js:55`). The problem codes are `bad_input`, `bad_json`, `file_unreadable`, `config_invalid`, `save_failed` and `sdk_missing` (`js/netboxApp.js:76`), from the shared catalogue `contracts/problems/problems.json`.

| Name | Value |
|---|---|
| Editor | `NetBox DCIM Exporter` (`js/netboxHost.js:7`) |
| Block type | `netbox_export` (`js/netboxHost.js:8`) |

## Host, files and defaults

| Item | Contract | Kept by |
|---|---|---|
| `request` answer | `{block, meta: {filename: "netbox_export", title: "NetBox export (<n> devices)"}}` | `js/netboxHost.js:68` |
| Start document | a sample of 2 devices and 2 cables until a block or a file replaces it | `js/netboxHost.js:11` |
| Discovered row | identity `mac`, else `serial`, else `agent`, stored as `deviceId`; the same identity updates its row | `js/netboxHost.js:40` |
| CSV defaults | device: `Audio DSP`, `Processor`, `Main Studio`, `RACK-01`, position `1`, `Active`; cable: type `interface` on both sides, status `connected`, type `cat6a` | `js/netbox.js:10` |
| Empty CSV | a header with no row is not downloaded (`bad_input`) | `js/netboxApp.js:101` |
| Standalone save | `APKSoftapp.saveModel` writes `netbox_export.json` and `.ifc`, both or neither | `js/netboxApp.js:122` |
| Open | `netbox_export` `.json` or `.ifc` through `APKSoftapp.openModel` | `js/netboxApp.js:136` |

## IFC mapping

| Item | Contract | Kept by |
|---|---|---|
| Header | time stamp fixed at `1970-01-01T00:00:00`; units mm, kg, W, Hz; GlobalIds from `ifcGuid` roles, never an IP | `js/netIfc.js:29`, `:116` |
| Device | occurrence class from the role or device type word (`kindOf`), else `USERDEFINED` with the word | `js/netIfc.js:103` |
| Rack | `IfcElementAssembly`, `ObjectType` `EquipmentRack`, aggregates its devices | `js/netboxIfc.js:35` |
| Property sets | `APK_NetworkDevice` {DeviceType, Role, Status, DeviceId}, `APK_RackPosition` {Rack, StartUnit}, `APK_Identity` {IdentityKey, MacAddress}, `APK_NetworkPort` {TerminationType}, `APK_Terminal` {FansOutOf}, `APK_Connection` {ConnectionId, CableStatus, Medium, Domain}, `Pset_ManufacturerOccurrence.SerialNumber`, `Pset_CableSegmentTypeCableSegment.Standard` | `js/netboxIfc.js:35` |
| Cable | `IfcCableSegment` with ports `A` (SINK) and `B` (SOURCE) and two `IfcRelConnectsPorts` | `js/netboxIfc.js:35` |
| Read back | a file with no `APK_NetworkDevice` and no `IfcCableSegment` throws `TypeError` `no DCIM export in this IFC: ...` | `js/netboxIfc.js:147` |
| Spine exports | `IFC_SCHEMA`, `schemaOf`, `systemTypeOf`, `connectorWords`, `kindOf`, `ifcModel`, `occurrenceGuid`, `readIfc`, `ifcGuid` | `js/netIfc.js:28` |

## Build and test

| Item | Contract | Kept by |
|---|---|---|
| `node scripts/vendor-ifc.mjs [--check]` | writes `vendor/apk-contracts/apk-ifc.js` from `contracts/src/ifc`; `--check` exits 1 when stale; without the monorepo it keeps the committed bundle | `scripts/vendor-ifc.mjs:37` |
| `npm test` | `node --test tests/*.test.mjs` | `package.json:7` |
| `IFC_OUT=<dir>` | the IFC test also writes its file there | `tests/netboxIfc.test.mjs:13` |

## Audit coverage

Audit of 2026-12-24. Read: `index.html` (the body), `js/netboxApp.js`, `js/netboxHost.js`, `js/netbox.js`, `js/netboxIfc.js`, `js/netIfc.js`, `config/discovered.json`, `display.json`, `package.json`, `scripts/vendor-ifc.mjs`, `tests/netbox.test.mjs`, `tests/netboxIfc.test.mjs`, `tests/host.test.mjs`.

Not read line by line: the styles in the head of `index.html`, `tests/discovered.test.mjs` (first 60 lines only), `tests/host-world.cjs` (byte-identical to the PDFSchematic copy, which was read), `README.md`. Not read: `vendor/` (shared code).
