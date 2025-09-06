Internal notes describing observations of AdamNet timings with other peripherals. 

## Digital Data Packs

Multiple units: These use unit 8, but have two logical units. How? You can specify the second device by specifying device 0x18 instead of device 0x08, but how does the tape controller know this is the case, given that the tape controller does not have access to the Master 6801's DCB?

## Write Timings:

* Time between D8 and 98: 164 microseconds
* Time between 98 and 68: 124 microseconds
