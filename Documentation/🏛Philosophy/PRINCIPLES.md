# Principles: DATATYPE.NetBox

| Principle | Kept by | Where it breaks |
|---|---|---|
| **The page writes files; it does not call NetBox.** | `js/netboxApp.js:57` | the tile description says REST API (`display.json:7`) |
| **Never key on an IP address.** | `js/netboxHost.js:40` | rows typed by hand carry no identity |
| **Quote every cell.** | `js/netbox.js:6` | none |
| **Refuse a wrong block, and name the missing field.** | `js/netboxApp.js:80` | none |
| **Do not invent a value.** | Not kept by the CSV export: empty cells get defaults (`js/netbox.js:16`). | a known gap |
| **Save the twin with the JSON, or neither.** | `js/netboxApp.js:122` | a CAD save sends only the block |
| **No device lists in the source.** | `config/discovered.json:3` | the sample rows in `js/netboxHost.js:11` are labelled as a sample |
