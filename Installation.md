⚠️ The plugin needs Matter turned on for the bridge it runs on (Homebridge `v2.4` or above). Turn it on for the main bridge in Settings, or give the plugin a child bridge with Matter on (Plugins → ⋮ → Child Bridge Config), then restart.

## 1. Install

### Homebridge UI

Simply go to the 'Plugins' page, search `Shelly Energy` and install the `@homebridge-plugins/homebridge-shelly-energy` plugin.

### Manually

This will only work if you are using a platform which installs plugins globally.

```bash
sudo npm i -g @homebridge-plugins/homebridge-shelly-energy
```

## 2. Configure

If you use the Homebridge UI then the plugin's settings page will appear after installing it. No account or credentials are needed.

1. On a new install, press **Set up the plugin** on the settings page, then restart Homebridge.
2. Turn on Matter for the plugin's bridge, then restart again.
3. Set everything up on the settings page: the Shelly meter's address, your Shellys and Matter devices, and your electricity plan.

See the [[Configuration]] page for JSON configuration templates and other optional settings if editing the configuration manually.

## 3. Restart

And voila, an **Other appliances** outlet *should* appear in the Home app straight away, and each appliance's outlet as you name it.


## Moving from homebridge-shelly-home-energy-monitoring

This plugin is the same plugin as `homebridge-shelly-home-energy-monitoring`, now looked after by the homebridge-plugins team.

- Your settings and everything the plugin has learned carry over: it uses the same platform name (`ShellyHomeEnergy`) and the same data folder (`home-energy` in the Homebridge storage folder).
- Your Matter devices stay joined: the plugin's Matter controller is in the same folder.
- To switch:
  1. Uninstall `homebridge-shelly-home-energy-monitoring`. If the Homebridge UI offers to remove its settings too, say no.
  2. Install `@homebridge-plugins/homebridge-shelly-energy`.
  3. Restart Homebridge.
- The outlets and tiles in Apple Home belong to a new plugin now, so Homebridge publishes them again. You may need to put them back in their rooms and automations.
