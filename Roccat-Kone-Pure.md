# Roccat Kone Pure

## Introduction
This document describes the protocol for communicating with Roccat Kone Pure. The data was collected for Roccat Kone Pure Optical Black Edition (https://en.roccat.org/Support/Product/Kone-Pure-Optical-Black-White-Edition) and other Roccat Kone Pure mice may have different protocols.

Data was collected using the driver version 1.07 and the firmware version 1.0

## Protocol

### Profile

|Byte|Description|Allowed Values|
|---|---|---|
|1||0x05|
|2||0x03|
|3|Profile index, 0 based.|0x00 - 0x04|

### Settings

|Byte|Description|Allowed Values|
|---|---|---|
|1||0x06|
|2||0x1f|
|3|Profile index, 0 based|0x00 - 0x04|
|4|(Maybe allows to set separately the sensitivity in X and Y axes?||
|5|Mouse sensitivity, in Roccat software shown as values from -5 to 5.|0x01 - 0x0b|
|6|(Roccat software passes the same value as in the 5th byte. I suspect that those bytes are the sensitivity for X and Y axis, but Roccat software does not allow per-axis configuration.)||
|7|A profile allows to configure up to 5 different DPIs that later can be switched by a button. This byte defines which DPIs are active. This is a bitfield, so e.g. 0x1f (11111b) means that all five DPIs are active and 0x05 (00101b) means that DPIs 1 and 3 are active.|At least one DPI must be active (0x01, 0x10 and so on), up to five DPS (0x1f)|
|8|DPI #1 for the Y axis. This value must be multiplied by 50 to get real DPI.|2 (100 DPI) - 100 (5000 DPI)|
|9|DPI #2 for the Y axis||
|10|DPI #3 for the Y axis||
|11|DPI #4 for the Y axis||
|12|DPI #5 for the Y axis||
|13|???||
|14|DPI #1 for the X axis||
|15|DPI #2 for the X axis||
|16|DPI #3 for the X axis||
|17|DPI #4 for the X axis||
|18|DPI #5 for the X axis||
|19|A bitfield that controls if angle snapping and sensor alignment are enabled. (Which bit is which?)|0x00 - 0x03|
|20|Polling rate.|0x00 (125 HZ), 0x01 (250 HZ), 0x02 (500 Hz), 0x03 (1000 Hz)|
|21|???||
|22|Defines if one of predefined colours are used or is it a custom color.|0x00 - predefined colour, 0x01 - custom colour|
|23|???||
|24|Defines LED effect.|0x00 - off, 0x01 - solid, 0x02 breathing|
|25|???||
|26|For predefined colours defines which colour is used.|0x00 - 0x0f for predefined colours, 0xff for custom colour|
|27|Red value for a colour. Note that the value is passed for predefined colours as well.|0 - 255|
|28|Red value for a colour. Note that the value is passed for predefined colours as well.|0 - 255|
|29|Red value for a colour. Note that the value is passed for predefined colours as well.|0 - 255|
|30|Angle snapping.|0x01 (1) - 0x06 (6)|
|31|Sensor alignment.| 0x00 (-30) - 0x3c (30)|

### Buttons Mapping
|Byte|Description|Allowed Values|
|---|---|---|
|1||0x07|
|2||0x3b|
|3|???||
|4-57|3 bytes per each button (9 physical buttons, 2 modes), describes what action is mapped to the button. The first byte is an action identifier, the second and the third bytes contain action parameters, if the action needs them.||
|58|(CRC?)||
|59|???||

Buttons order:
- left,
- right,
- middle,
- side further,
- side nearer,
- scroll up,
- scroll down,
- DPI up,
- DPI down,
- left (second mode),
- right (second mode),
- middle (second mode),
- side further (second mode),
- side nearer (second mode),
- scroll up (second mode),Value
- scroll down (second mode),
- DPI up (second mode),
- DPI down (second mode).

Button actions:

|Identifier|Parameter 1|Parameter 2|Action|
|---|---|---|---|
|0x01|||Primary mouse button (usually the left mouse button)|
|0x02|||Secondary mouse button (usually the right mouse button|
|0x03|||Tertiary mouse button (usually the middle mouse button|
|0x04|||Double click|
|0x05|Modifiers bitmask:<br>- bit 0 - no modifiers, can't be combined with other modifiers,<br>- bit 1 - Shift,<br>- bit 2 - Control,<br>- bit 3 - Alt,<br>- bit 4 - Windows||Key shortcut with optional modifiers|
|0x06|||Disabled, i.e. the button will not generate any event/action|
|0x07|||Browser history forward|
|0x08|||Browser history backward|
|0x09|||Tilt left (what does it mean?)|
|0x0a|||Tilt right (what does it mean?|
|0x0d|||Scroll up|
|0x0e|||Scroll down|
|0x0f|||Quicklaunch, i.e. run a application. Information what application should be run is not stored on the device, i.e. is handled by the vendor software|
|0x10|||Profile cycle, i.e. cycle through defined profiles|
|0x11|||Next profile, i.e. switch to the next profile - from 1 to 2, from 3 to 4. Does not cycle from the last to the first.|
|0x12|||Previous profile, i.e. switch to the previous profile - from 2 to 1, from 4 to 3. Does not cycle from the first to the last.|
|0x14|||DPI cycle, i.e. cycle through DPIs defined for the current profile|
|0x15|||Next DPI, i.e. switch to the next DPI. Does not cycle from that last to the first.|
|0x16|||Previous DPI, i.e. switch to the previous DPI. Does not cycle from the first to the last.|
|0x17|||???|
|0x18|||???|
|0x19|||???|
|0x1a|||Windows key|
|0x1b|||Open driver (what does it mean?)|
|0x21|||Previous track in configured music player