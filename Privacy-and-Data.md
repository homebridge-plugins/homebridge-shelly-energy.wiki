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

- `state.json`: appliances, recent history and settings. Changes you make are saved within 30 seconds. Readings, power steps and runs are saved every 5 minutes, and when Homebridge stops.
- `state-history.json`: older days, written only when they change.
- Each file is written in full and forced to disk before it replaces the old one. A copy from up to a day earlier is kept (`.prev`). If a file is ever damaged, it is set aside (`.bad`) and the earlier copy is loaded instead.
- `recordings/`: recordings made with **Settings → Data → Record readings** (the newest 5 are kept). A downloaded recording is anonymised: devices are numbered, with only the kind of appliance each one powers, and no names, device ids, addresses, rooms or plugin version. The copy kept on the Homebridge computer is unchanged.
- `backups/`: backups made with **Settings → Data → Download a backup** (the newest 10 are kept). They are listed under **Settings → Data → Backups**, each with an **Import** button. In the Homebridge UI the browser may not download the file itself; on the [[Web Page]] it does.
- `matter-controller/`: this plugin's Matter controller, with its keys for your Matter devices.
- `control.json` and `control.sock`: the link between the plugin and its settings page. It is a local socket file, not a network port.

Saved data, backups, recordings and the Matter controller's folder can be read only by the user Homebridge runs as. Backups never include the web page's PIN or sign-ins.

### Device passwords

Shellys with a device password can't be read: the plugin doesn't store device passwords.
