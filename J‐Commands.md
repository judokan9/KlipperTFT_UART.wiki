The protocol between the display and the Python program is partly controlled by commands, which I call `J-Commands`. These cause events on the display or are needed to confirm states. Here is a list of commands I was able to find:

| Code  | Description                                                      |
|-------|--------------------------------------------------------------------|
| J00   | Set mode to "SD Card inserted"                                     |
| J01   | Set mode to "SD Card Removed"                                      |
| J02   | Set mode to "No SD Card" + Pop-UP when in Filebrowser              |
| J03   | Set mode to "USB Online"                                           |
| J04   | Set mode to "Printing from SD Card"                                |
| J05   | Set mode to "Pause"                                                |
| J06   | Set mode to "Nozzle Heating"                                       |
| J07   | Set mode to "Nozzle Heating Done"                                  |
| J08   | Set mode to "Nozzle Bed heating"                                   |
| J09   | Set mode to "Nozzle Bed heating Done"                              |
| J10   | Set mode to "T0 Senser abnormal" + Pop-Up "T0 Senser abnormal"     |
| J11   | Kill ACK ??                                                        |
| J12   | Set mode to "Ready"                                                |
| J13   | Set mode to "Low E0 Temperature"                                   |
| J14   | Blocking Pop-Up "Print done popup + time taken" + Set mode to "Printing Done" |
| J15   | Temporary Pop-Up "Lack of filament or filament monitor abnormal"   |
| J16   | Set mode to "Stop"                                                 |
| J17   | Mainboard reset ??                                                 |
| J18   | User Confirmations for SD-Card actions ?                           |
| J19   | ??                                                                 |
| J20   | File loaded successful ACK                                         |
| J21   | File loaded unsuccessful ACK                                       |
| J23   | Blocking Pop-Up "Lack of filament or filament monitor abnormal" + Set mode to "Lack of Filament" |
| J24-32| ??                                                                 |
| J33   | Build Version?                                                     |