⚠️ It is recommended (and easier) to use the Homebridge UI plugin settings screen to configure the plugin. The settings screen is generated from the same source as this page, and always reflects the full, current set of options.

This page is for reference and for users who edit their configuration JSON manually.

## Required Settings

Add the following to your configuration file inside the `platforms` array.

```json
{
   "name": "Shelly Home Energy",
   "platform": "ShellyHomeEnergy"
}
```

- ⚠️ The `"platform": "ShellyHomeEnergy"` line **must not** be changed
- No credentials are needed. Everything else (the Shelly meter, your Shellys and Matter devices, the electricity plan, Apple Home tiles and the web page) is set up on the plugin's own settings page in the Homebridge UI, not in `config.json`. The few settings below are the only ones kept in `config.json`.

## Optional Settings

| Setting | Type | Default | Explanation |
| --- | :---: | :---: | --- |
| `host` | `string` | - | Shelly EM address (first start only; change it on the settings page) |
| `channel` | `string` | `auto` | auto (the first clamp, or all three phases of a 3EM), sum (all clamps added up), or one clamp such as em1:1 or emeter:1. |
| `webPort` | `number` | `8591` | The port of the plugin's own web page, for your home network only. It opens once a PIN is set on the settings page. 0 turns the web page off. |
| `matterLogLevel` | `string` | `warn` | Matter log detail |
