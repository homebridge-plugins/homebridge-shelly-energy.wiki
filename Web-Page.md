## Web Page

The plugin's settings page can also be opened in any browser on your home network, at `http://<your Homebridge computer>:8591/`. This is handy on a phone, or for someone in the house without Homebridge admin access.

### Turning it on

- It is off until you set a PIN. Set it on the plugin's settings page in the Homebridge UI, under **Settings → Web page**. The port only opens once a PIN is set.
- The PIN needs 6 to 32 characters, and easy ones (like `123456`) are refused.
- Each browser asks for the PIN once, and stays signed in for 30 days.
- Tick **View only** to let the page show everything but change nothing. Handy for phones and the rest of the family.
- **Settings → Web page** is also where you switch the page off, change the PIN, or sign every browser out.
- To use another port, set `webPort` in the plugin's config. `0` turns the web page off completely.

### What it can and can't do

- It shows the same page as the Homebridge UI, and can change the same appliance and energy settings (unless it is set to **View only**).
- It can never change its own PIN or web settings, or edit `config.json`.

### How it is protected

- It answers only devices with a home-network address, and only when opened by the Homebridge computer's home-network address or `.local` name.
- It only accepts requests from its own page, so another website you visit can't use it.
- Five wrong PINs make that device wait 10 minutes. Thirty wrong PINs within 10 minutes, from any devices, pause signing in for everyone for 10 minutes.
- The PIN is stored only as a scrypt hash.

⚠️ It is plain HTTP, so use it only on a network you trust. "Home network only" can't be fully guaranteed: behind Docker's port publishing, or a router that forwards the port, visitors from outside can look local. The PIN is what really protects it, so pick a good one, and never forward this port on your router.
