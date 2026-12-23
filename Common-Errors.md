## Common Errors

### No Shelly EM address yet

The plugin doesn't know where your whole-house meter is. Open the plugin's settings page and enter the meter's address under **Settings**: its IP address (for example `192.168.1.50`) or its `.local` name.

### The Shelly EM address in config.json isn't on your home network

The plugin only talks to home-network addresses: private IP addresses (like `192.168.x.x` or `10.x.x.x`) and local names (like `shellyem-abc123.local`). An address with a leading zero (like `192.168.010.5`) is refused too, because it would really point somewhere else. Enter the meter's address on the settings page.

### Reading whole-house power failed: can't reach the Shelly EM

The plugin could not reach the meter. It keeps trying every few seconds (every 10 seconds after a while), and logs this at most every 5 minutes.

- Check the meter is on, and still has the same address. A fixed address (a DHCP reservation on your router) stops this happening. Or use its `.local` name.
- To check Homebridge can reach it, run this on the Homebridge computer (with your meter's address). It should print some JSON:

```bash
curl http://192.168.1.50/rpc/Shelly.GetStatus
```

For a Gen1 EM or 3EM, use `http://192.168.1.50/status` instead.

### The Shelly has a password set

Shellys with device authentication turned on can't be read. Turn it off in the Shelly app (device settings → authentication), or use a meter without one.

### Matter is off for this plugin's bridge

The outlets need Matter. Turn on Matter for the bridge this plugin runs on: the main bridge (Homebridge UI → Settings), or the plugin's own child bridge (Plugins → ⋮ → Child Bridge Config). Then restart. This needs Homebridge `v2.4` or above.

### Running tiles and "Cheap Power Now" need HomeKit (HAP) turned on

These tiles are HomeKit tiles. Turn on HomeKit as well as Matter for the plugin's bridge, and restart.

### This plugin's child bridge has the same bridge ID / Matter port as another

Two bridges can't share a bridge ID (username) or a Matter port. Homebridge turns one of them off. Change one of them in the bridge settings (or in JSON Config), and restart.

### The web page couldn't start: port 8591 is in use

Something else on the Homebridge computer uses that port. Set another `webPort` in the plugin's config, or turn the web page off on the settings page. See [[Web Page]].

### Web page: 5 wrong PINs from …

Someone typed a wrong PIN five times. That device has to wait 10 minutes. If it wasn't you, consider a new PIN.

### Web page: 30 wrong PINs in 10 minutes from this network; signing in is paused for everyone

Many wrong PINs came in, from one or more devices. Signing in to the web page is paused for 10 minutes. Browsers already signed in keep working. If this keeps happening, set a new, longer PIN, and check nothing on your network is guessing.

### Pairing a Matter device failed

- **Couldn't find the device on the network**: get a new code from the Home app (codes last 15 minutes) and check the device is online. Thread devices also need your HomePod or Apple TV, with the Homebridge computer on the same network.
- **The device refused the code**: turn on pairing mode again in the Home app, and use the new code.

See [[Matter Devices]].

### Matter devices could not be read: matter.js is not installed

The plugin's Matter controller needs matter.js, which npm installs with the plugin. Reinstall the plugin with internet access.

### Could not read the saved data … Starting fresh

`state.json` couldn't be read (for example after a power cut while saving). There was no earlier copy to use either, so the plugin starts fresh. The old file is kept as `state.json.bad`. To bring your data back, open **Settings → Data → Backups** and press **Import** next to a backup. See [[Privacy and Data]].
