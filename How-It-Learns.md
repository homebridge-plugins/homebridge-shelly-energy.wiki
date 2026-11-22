## How It Learns

### Appliances from the whole-house meter

- The plugin reads the meter every second.
- When the power jumps up or down and then stays there (for example +2,000 W for a kettle), that is a **power step**.
- Steps of about the same size that repeat are grouped. The settings page lists them under **Appliances**, often with a guess (a fridge, a kettle…).
- You name a group once. From then on, the same step is recognised as that appliance, and its runs and energy are counted per day and per hour.
- A second step inside a run (a dryer's heating element switching on) is learned as a **stage** of that appliance, not a new one.
- What the named appliances don't explain is counted as **Other**.

Some things to know:

- Steps smaller than the step size (40 W by default, set on the settings page) are ignored.
- If an appliance's switch-off is missed (for example when two things switch at the same moment), it is taken as stopped once it has run far longer than its usual runs: 3 times its longest recent run, and at least 6 hours. With fewer than 3 runs to go by, after 24 hours.

### Appliances measured by their own plug

An appliance on a Shelly plug or a Matter plug is measured exactly. The plugin also learns:

- how long it pauses inside a run, so a wash with a long soak isn't split in two;
- the level it rests at after a run, and any standby above 5 W;
- its **cycles**: runs that look alike become one cycle (Eco, Quick, Cotton…). You can name them in the appliance's Edit panel. While it runs, the plugin works out which cycle it is in and shows the time left.

A figure you type on the settings page always wins over a learned one. **Forget what was learned** goes back to the defaults.

### Devices that only switch

For an on/off device such as a Shelly 1 relay, the plugin compares the whole-house reading just before and just after each switch, and learns the watts. You can also type the watts yourself.

### Costs and tips

- Add your electricity plan (a flat rate or time-of-use periods, a daily charge, and tax) on the settings page. The plugin then shows the cost per day and per hour.
- **Ways to save** shows tips worked out from your own readings, each with its saving per week, month and year. For example: moving an appliance to cheaper hours, standby use, an always-on load that went up, or runs getting longer. There are no generic tips.
