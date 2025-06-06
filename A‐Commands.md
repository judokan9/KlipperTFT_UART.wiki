| Command | Description                                     | Parameters                                                   |
|---------|-------------------------------------------------|--------------------------------------------------------------|
| A0      | Get the current hot end temperature             | None                                                         |
| A1      | Get the target hot end temperature              | None                                                         |
| A2      | Get the current heat bed temperature            | None                                                         |
| A3      | Get the target heat bed temperature             | None                                                         |
| A4      | Get the part cooling fan speed                  | None                                                         |
| A5      | Get the current position                        | None                                                         |
| A6      | Get the print progress                          | None                                                         |
| A7      | Get the printing time                           | None                                                         |
| A8      | Get the list of G-code files                    | S<page_number>                                               |
| A9      | Pause the current print                         | None                                                         |
| A10     | Resume the paused print                         | None                                                         |
| A11     | Stop the current print                          | None                                                         |
| A12     | Kill the current print                          | None                                                         |
| A13     | Select a file for printing                      | alt_name (e.g., `<0-f.idx>`)                                  |
| A14     | Start printing the selected file                | None                                                         |
| A15     | Resume printing from power outage               | None                                                         |
| A16     | Set the target hot end temperature              | S<temp>                                                      |
| A17     | Set the target heat bed temperature             | S<temp>                                                      |
| A18     | Set the part cooling fan speed                  | S<speed>                                                     |
| A19     | Stop the stepper motors                         | None                                                         |
| A20     | Get or set the printing speed                   | S<speed> (optional for setting speed)                        |
| A21     | Home all axes                                   | C (Home all) or X (Home X) or Y (Home Y) or Z (Home Z)       |
| A22     | Move a specific axis                            | X<distance>F<speed> or Y<distance>F<speed> or Z<distance>F<speed> |
| A23     | Preheat for PLA                                 | None                                                         |
| A24     | Preheat for ABS                                 | None                                                         |
| A25     | Cool down the printer                           | None                                                         |
| A26     | Refresh the list of G-code files                | None                                                         |
| A33     | Get Build Version                               | None                                                         |