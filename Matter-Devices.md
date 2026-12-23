## Matter Devices

The plugin can read Matter plugs and hubs that are already in Apple Home, for exact figures: watts, on/off, and a hub's sensors.

### How it joins them

It joins each device as a **second controller** (Matter calls this multi-admin). The device stays in Apple Home and keeps working there.

1. In the Home app, open the device's settings and choose **Turn On Pairing Mode**. Copy the 11-digit code.
2. On the plugin's settings page, open **Appliances → + Add a device**. Under **Add a Matter device**, type a name, paste the code and press **Add**. Codes last 15 minutes.
3. The device then shows as connected, with its parts listed. Press **Track** next to it under **Found, not set up yet**.

Things to know:

- The plugin only reads. It never switches a Matter device.
- Thread devices need your HomePod or Apple TV (the Thread border router), with the Homebridge computer on the same network.
- Removing a device on the settings page takes the plugin's controller off it. If that fails, remove **Shelly Appliances** (the plugin's controller) under the device's Connected Services in the Home app.
- The plugin's Matter controller runs as its own process, and only once you have added a Matter device. Its keys for your devices are kept in `home-energy/matter-controller`, readable by the Homebridge user only.
- Joining a device sets its "regulatory" setting (country and indoor/outdoor) to a general value. This is part of every Matter join and doesn't change how the device works.
