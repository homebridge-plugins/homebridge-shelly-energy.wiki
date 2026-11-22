## Privacy and Data

### Nothing leaves your home network

- No accounts, no cloud services, no analytics.
- The plugin only talks to the Shelly and Matter devices you add, at home-network addresses. Any other address is refused.
- **Find Shellys** only asks addresses on the Homebridge computer's own home network, and only when you press it.

### Read-only

- It never switches a Shelly or Matter device.
- Apple Home tiles only show: tapping one changes nothing.

### Where things are kept

Everything is in the `home-energy` folder in the Homebridge storage folder (for example `/var/lib/homebridge/home-energy`):

- `state.json`: appliances, history and settings. Changes you make are saved within 30 seconds. Readings, power steps and runs are saved every 5 minutes, and when Homebridge stops.
- `backups/`: backups made with **Settings → Data → Download a backup** (the newest 10 are kept). They are listed under **Import from backup**. In the Homebridge UI the browser may not download the file itself; on the [[Web Page]] it does.
- `matter-controller/`: this plugin's Matter controller, with its keys for your Matter devices.
- `control.json` and `control.sock`: the link between the plugin and its settings page. It is a local socket file, not a network port.

Saved data, backups and the Matter controller's folder can be read only by the user Homebridge runs as. Backups never include the web page's PIN or sign-ins.

### Device passwords

Shellys with a device password can't be read: the plugin doesn't store device passwords.
