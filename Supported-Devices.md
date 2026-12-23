## Supported Devices

All Shellys are read over Wi-Fi, on your home network, with Shelly's own firmware or the open [HomeKit firmware](https://github.com/mongoose-os-apps/shelly-homekit).

### The whole-house meter

One meter measures the power of the whole house. Any of these works:

- Shelly EM Gen3 and Gen4, and EM Mini Gen4
- Shelly Pro EM
- Shelly Pro 3EM and 3EM-63 Gen3 (all three phases are added up)
- Shelly EM and 3EM (Gen1)

On the settings page you can pick which clamp to read, or add all clamps up. If your 3EM reports each clamp separately, choose **All clamps added together** under **Settings → Whole-house meter**.

### Devices it can read for exact figures

Any Shelly that measures its own power can be tracked as an appliance. After you add a device, press **Track** next to it under **Appliances → Found, not set up yet**.

- plugs and relays that measure: 1PM, 2PM, Pro 1PM / 2PM / 4PM, Power Strip
- PM Mini meters
- dimmers and LED controllers that measure
- shutter controllers
- the clamps of a second EM, or a spare clamp on the main one (add its address as a device)
- Gen1: 1PM, 2.5, Plug S, Dimmer

A Shelly that only switches (a Shelly 1, say) can be tracked too. The plugin learns its watts from the whole-house meter each time it switches.

Matter plugs and hubs are read too. See [[Matter Devices]].

### Not supported

- Shellys with a device password (authentication) turned on. The plugin doesn't store device passwords.
- Shelly Wave (Z-Wave), and Gen4 devices in Zigbee-only mode: they can't be reached over Wi-Fi.
- Shellys on a separate network that Homebridge can't reach.

### Finding your Shellys

On the settings page, **Appliances → + Add a device → Find Shellys on this network** asks every address on the Homebridge computer's home network (about 10 seconds). On a very large network it only asks the 254 addresses nearest to Homebridge. It only runs when you press it. It lists each Shelly with what it measures, ready to add. Where a Shelly's `.local` name works, that is what gets saved, so it keeps working when your router gives it a new address.
