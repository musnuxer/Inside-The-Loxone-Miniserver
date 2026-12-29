# Presence Sensor Tree (0x801A)

| Type    | Index   | Name        | Dir | Description |
| ------  | ------- | ----------- | --- | ----------- |
| Digital | 0x00    | Presence    | S←E | Bit 0:Motion active, Bit 1:Presence active |
| Analog  | 0x00    | VolumeMin   | S←E | Lowest volume level while last periode |
| Analog  | 0x01    | VolumeMax   | S←E | Highest volume level during last periode |
| Analog  | 0x02    | Brightness  | S←E | Brightness [Lx], sent every n seconds (scaling 5) |

Configuration Version 3:

| Offset   | Value | Description |
| -------- | ----- | ----------- |
|   8…9    |     1 | Volume threshold for presence |
|   10…11  |     1 | Volume threshold for noise alarm |
|   12…13  |     1 | Overrun time presence [s] |
|   14…15  |     1 | Volume transmission cycle [s] |
|   16     |     1 | Controls volume event transmission Bit0:VolumeMin, Bit1:VolumeMax, Bit2:unknown |
|   20     |     1 | Bit0:Motion, Bit1:Presence, Bit2:VolumeAlarm (I guess this is switching on/off the sensors events?) |
|   24     |     1 | Sensitivity 0:Max, 1:High, 2:Medium, 3:Low |
|   26…27  |     1 | Overrun time motion [s] |
|   28…29  |     1 | Brightness transmission cycle [s] |
|   30(…31)|     1 | Brightness change delta [%] (might be byte 30 only) |
|   52     |     1 | unknown, but have seen different values... |
