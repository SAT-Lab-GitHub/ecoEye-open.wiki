# Power
Check the proper insertion and removal of the batteries. When batteries are inserted, check that the board turns on when pressing the switch (the LED lights up) and off. If the camera does not turn on, swap, hold or fix different parts of the circuit to determine the location of the broken power circuit.

An LED reference guide can be found in the repository root. It explains the meaning of the firmware-coded LED signals emitted by the openMV H7+ board.

# Water
Check that the camera case withstands water immersion. There are two options to waterproof the lens mount:
1. Screw a lens with teflon tape wrapped (in the screwing direction) around its thread. Necessitates changing the tape at every installation and a good balance between a tight and loose fit.
2. Use the locking ring provided with the lens to squeeze 11 mm inner diameter (13 mm outer diameter) rubber silicone rings into the gap between the lens and the insert thread

Close the camera case with the M3 captive screws. Put the case into a sink filled with water for 10 seconds. If no bubble appears during that time, the box can be considered sufficiently waterproof for hard rain. Alternatively, you may want to test spraying water on it (from different angles if your camera will be deployed in variable orientations) if less challenging conditions will be met during field operation. You may have to test different silicone rubber gasket firmness grades depending on your source.

# Mounting threads
Use a tripod to test all 6 ¼-20 UNC threaded inserts: screw the tripod until fully inserted, pull, twist, and turn clockwise with the force the cases need to withstand.

# Image
Switch to live view (MODE = 0) to take pictures at 1 second exposure duration and no gain with the cover on the lens cap to check whether any light leaks into the camera. Repeat while activating the built-in infrared LEDs to check for internal leaks. The resulting picture should be dark if no leakage occurs. Pictures can be saved from the OpenMV IDE with a right-click on the preview pane.