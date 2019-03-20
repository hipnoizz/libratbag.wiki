# Roccat Kone Pure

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
|4-57|3 bytes per each button (9 buttons total, 2 modes), describes what action is mapped to the button. The first byte is an action identifier, the second and the third bytes contain action parameters, if the action needs them.||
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
- scroll up (second mode),
- scroll down (second mode),
- DPI up (second mode),
- DPI down (second mode).