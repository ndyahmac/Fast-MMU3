# Fast-MMU3
This is the start gcode for my fast mmu3 print profile, for the mk4s, but probably easily adaptable, it basically takes care of allowing the printer to run the mmu up to 225mm/s.

the basic changes are as follows:
-adds a routine during heating that makes the printer load and unload each filament at a slower pace. (gives the mmu have an easier time at speed)
-moves some of the routine around to make it work better.
-massively speeds up the mmu, going from 140mm/s to 225mm/s of load / unload feedrate when printing.

on single colour prints, this profile has no change other than unloading really quick at the end, but for multi colour or material prints, this profile pushes the mmu to change filaments quicker, spending less time swapping the filament.

in order to install this code, simple copy the code in "new start gcode.gcode" and past it into the start gcode box on a mk4s 0.4 profile, don't stitch it on, overwrite all of it. (gcode for the hf nozzle are labeled under the "new start gcode hf.gcode" file)
