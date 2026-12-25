# Operator manual: NetBox DCIM Exporter

## Purpose

The page holds a list of devices and cables. It writes them as two CSV files for NetBox bulk import. The page does not talk to NetBox.

![The NetBox export page with its sample rows](../📸Shots/netbox-page.png)

Figure 1. The page with its labelled sample and the two CSV texts.

## Before you start

- You need a web browser and a server that serves the Softapps folder.
- You need NetBox to import the files. The import is a step that you do in NetBox.

## Start the page

1. Open the tile **NetBox DCIM Synch & Exporter** in APK.audio.
2. Or open `index.html` from a web server.
3. Replace the sample rows with your rows.

## Make the lists

1. Press **➕ Device** to add a device.
2. Press **➕ Cable** to add a cable.
3. Press **⚡ Discovered** to see the devices on the bus.
4. Press **Add device** to copy one device into the list.
5. Check the CSV text on the right.

## Export

1. Press **Export Devices CSV**.
2. Press **Export Cables CSV**.
3. In NetBox, import the devices first.
4. Import the cables second.

WARNING: The CSV fills empty cells with default values. Read every row before you import it.

The defaults are `Audio DSP`, `Processor`, `Main Studio`, `RACK-01`, position 1, `Active`, `interface`, `connected` and `cat6a`.

## Open and save

1. Press **📂 Open** to load a `netbox_export` `.json` file or its `.ifc` twin.
2. Press **💾 Save & Return** to send the block to the CAD. Without a CAD, the page saves the `.json` file and its `.ifc` twin.

## Troubleshooting

| Problem | Cause | Action |
|---|---|---|
| The tables do not show. | A shared stylesheet hides the containers that have the class `apk-table-host`. | Use the text output, or open the data in the CAD. |
| A card says the file is not a NetBox export. | The file has no `devices` or `cables` list. | Open a file that this page saved. |
| The download does not start. | The CSV has only the header line. | Add a row first. |
| The Discovered list is empty. | No bus, or the filter is too narrow. | Check `config/discovered.json`. |

## Limits

- The page does not send data to NetBox through its API.
- The page does not check that NetBox accepts your names.
- The tile description mentions a REST sync. The code has no REST call.
