# A0
**Get the current hot end temperature**  
Description: Retrieves the current temperature of the hot end.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A0.svg|alt=A0 Sequence]]

# A1
**Get the target hot end temperature**  
Description: Retrieves the target temperature set for the hot end.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A1.svg|alt=A1 Sequence]]

# A2
**Get the current heat bed temperature**  
Description: Retrieves the current temperature of the heat bed.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A2.svg|alt=A2 Sequence]]

# A3
**Get the target heat bed temperature**  
Description: Retrieves the target temperature set for the heat bed.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A3.svg|alt=A3 Sequence]]

# A4
**Get the part cooling fan speed**  
Description: Retrieves the current speed setting of the part cooling fan.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A4.svg|alt=A4 Sequence]]

# A5
**Get the current position**  
Description: Retrieves the current position of the printer head.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A5.svg|alt=A5 Sequence]]

# A6
**Get the print progress**  
Description: Retrieves the progress of the current print job.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A6.svg|alt=A6 Sequence]]

# A7
**Get the printing time**  
Description: Retrieves the total printing time elapsed.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A7.svg|alt=A7 Sequence]]

# A8
**Get the list of G-code files**  
Description: Retrieves a paginated list of available G-code files.  
Parameters: S<page_number>  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A8.svg|alt=A8 Sequence]]

# A9
**Pause the current print**  
Description: Pauses the current print job.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A9.svg|alt=A9 Sequence]]

# A10
**Resume the paused print**  
Description: Resumes the print job that was paused.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A10.svg|alt=A10 Sequence]]

# A11
**Stop the current print**  
Description: Stops the current print job.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A11.svg|alt=A11 Sequence]]

# A12
**Kill the current print**  
Description: Immediately stops and kills the current print job.  
Parameters: None

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A12.svg|alt=A12 Sequence]]

# A13
**Select a file for printing**  
Description: Selects a G-code file for printing.  
Parameters: alt_name (e.g., `<0-f.idx>`)

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A13.svg|alt=A13 Sequence]]

# A14
**Start printing the selected file**  
Description: Starts printing the previously selected G-code file.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A14.svg|alt=A14 Sequence]]

# A15
**Resume printing from power outage**  
Description: Resumes printing from the last known state after a power outage.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A15.svg|alt=A15 Sequence]]

# A16
**Set the target hot end temperature**  
Description: Sets the target temperature for the hot end.  
Parameters: S<temp>

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A16.svg|alt=A16 Sequence]]

# A17
**Set the target heat bed temperature**  
Description: Sets the target temperature for the heat bed.  
Parameters: S<temp>

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A17.svg|alt=A17 Sequence]]

# A18
**Set the part cooling fan speed**  
Description: Sets the speed for the part cooling fan.  
Parameters: S<speed>

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A18.svg|alt=A18 Sequence]]

# A19
**Stop the stepper motors**  
Description: Stops all the stepper motors.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A19.svg|alt=A19 Sequence]]

# A20
**Get or set the printing speed**  
Description: Retrieves or sets the printing speed.  
Parameters: S<speed> (optional for setting speed)

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A20.svg|alt=A20 Sequence]]

# A21
**Home all axes**  
Description: Homes all axes or a specific axis.  
Parameters: C (Home all) or X (Home X) or Y (Home Y) or Z (Home Z)

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A21.svg|alt=A21 Sequence]]

# A22
**Move a specific axis**  
Description: Moves a specified axis by a certain distance at a certain speed.  
Parameters: X<distance>F<speed> or Y<distance>F<speed> or Z<distance>F<speed>

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A22.svg|alt=A22 Sequence]]

# A23
**Preheat for PLA**  
Description: Preheats the printer for PLA material.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A23.svg|alt=A23 Sequence]]

# A24
**Preheat for ABS**  
Description: Preheats the printer for ABS material.  
Parameters: None

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A24.svg|alt=A24 Sequence]]

# A25
**Cool down the printer**  
Description: Initiates the cooldown process for the printer.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A25.svg|alt=A25 Sequence]]

# A26
**Refresh the list of G-code files**  
Description: Refreshes the list of available G-code files.  
Parameters: None  

[[https://github.com/judokan9/KlipperTFT_UART/blob/main/sequence_diagrams/A26.svg|alt=A26 Sequence]]