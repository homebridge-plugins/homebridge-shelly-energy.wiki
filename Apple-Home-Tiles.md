## Apple Home Tiles

### Matter outlets

- Each appliance shows as a **Matter outlet** with its live watts and its energy. There is also an **Other appliances** outlet for what the appliances don't explain, so the outlets add up to the whole house.
- The outlet is on while the appliance runs. You can make it stay on (for a fridge), or stay on through short gaps. An outlet set this way shows its average watts over the last day, not its live watts.
- You can turn any outlet off in its Edit panel.
- Tapping the outlet in the Home app doesn't switch anything: it springs back.
- Live watts on the tiles need iOS / tvOS `27` or above.
- If the Home app shows an outlet wrongly, use **Refresh in Apple Home** on that appliance (or on **Everything else**, the Other appliances outlet, in Your appliances). The outlet is published again as a new one, so put it back in its room afterwards.
- An appliance added from a device the plugin reads (a Shelly plug or a Matter plug) starts without an outlet of its own, as the device is often in Apple Home already. Turn one on in its Edit panel.

### HomeKit running tiles (optional)

In an appliance's Edit panel you can add a HomeKit tile that shows when it is running: a faucet (with the time left), switch, outlet, light, fan, air purifier, humidifier, dehumidifier, heater, air conditioner, occupancy, contact or motion sensor. You can add up to 10 copies, so one can sit in each room.

- These tiles only show. Tapping one changes nothing.
- Humidifier, heater and air conditioner tiles must show a humidity or temperature. The plugin uses a sensor it reads (a Matter hub's, say), or otherwise 50% / 20°C.
- Alarm-type tiles (smoke, leak, security), locks and garage doors are left out on purpose: Apple Home treats them as critical.

### Cheap Power Now (optional)

With a time-of-use plan, a **Cheap Power Now** occupancy sensor is on during your cheapest hours, for automations.

### Running long and Over Budget (optional)

- **Running long**: turn on **Alert** in an appliance's Edit panel. A tile comes on when it runs for more than twice its usual time (and at least 30 minutes over). The log says so for every appliance.
- **Over Budget**: under **Settings → Electricity plan**, add your prices and a budget, and tick **Over Budget**. The tile is on while this bill is heading over its budget.

### What the bridge needs

- **Matter** on for the bridge this plugin runs on (the main bridge, or its own child bridge), for the outlets.
- **HomeKit** on as well, for the running tiles and Cheap Power Now.

### Tiles that are no longer needed

When you forget an appliance, or turn a tile off, its tile leaves Apple Home. Any tile or outlet the plugin no longer knows about (for example after its data was lost) is removed when Homebridge starts.
