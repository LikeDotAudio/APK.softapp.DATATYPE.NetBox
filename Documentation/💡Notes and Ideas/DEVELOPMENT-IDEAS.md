# Development ideas: DATATYPE.NetBox

Planned work lives in the APK.audio roadmap. These are directions that the code shows.

## Discovery fills the inventory
The Discovered panel turns a thing on the bus into a row by MAC or serial (`js/netboxHost.js:40`). The same function refreshes a row that it already made. So the inventory can follow the bus without duplicates.

## One data set, three forms
Rows become CSV, a CAD block and an IFC model. The IFC form keeps cables as segments between ports (`js/netboxIfc.js:20`). That is a richer record than the CSV. The page can read it back.

## Keep the sync outside
The page stays static and writes files. It holds no NetBox token and needs none.
