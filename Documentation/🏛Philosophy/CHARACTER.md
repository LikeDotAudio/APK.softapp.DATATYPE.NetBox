# Character: DATATYPE.NetBox

The page is modest about its reach. Its own `describe()` says: "It does not talk to NetBox itself." (`js/netboxApp.js:57`)

## Identity is never an address
"Identity is the MAC, else serial, else agent — never the IP." (`js/netboxHost.js:37`) Addresses change. A row keyed on an address would merge two boxes.

## No device list in the source
The filter file says: "Tunables only: source holds no device list." (`config/discovered.json:2`)

## One twin, shared by copy
The IFC spine is the same bytes in four pages. A change is a change in all four.

## Where the voice and the label part ways
The tile text promises a REST synchronization. The code writes files. The page itself tells the truth in its `?` panel.
