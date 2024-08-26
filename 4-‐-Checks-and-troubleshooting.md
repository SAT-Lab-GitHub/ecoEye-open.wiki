# Hardware tests
## Power
Check the proper insertion and removal of the batteries. When batteries are inserted, check that the board turns on when pressing the switch (the LED lights up) and off. If the camera does not turn on, swap, hold or fix different parts of the circuit to determine the location of the broken power circuit.
An LED reference guide can be found in the repository root. It explains the meaning of the firmware-coded LED signals emitted by the openMV H7+ board.

## Water
Check that the camera case withstands water immersion. There are two options to waterproof the lens mount:
1. Screw a lens with teflon tape wrapped (in the screwing direction) around its thread. Necessitates changing the tape at evvery installation and a good balance between a tight and loose fit.
2. Use the locking ring provided with the lens to squeeze 11 mm inner diameter (13 mm outer diameter) rubber silicone rings into the gap between the lens and the insert thread

Close the camera case with the M3 screws. Put the case into a sink filled with water for 10 seconds. If no bubble appears during that time, the box can be considered sufficiently waterproof for hard rain. Alternatively, you may want to test spraying water on it (from different angles if your camera will be deployed in variable orientations) if less challenging conditions will be met during field operation. You may have to test different silicone rubber gasket firmness grades.

## Mounting threads
Use a tripod to test all 6 ¼-20 UNC threaded inserts: screw the tripod until fully inserted, pull, twist, and turn clockwise with the force the cases need to withstand.

## Image
Switch to live view (MODE = 0) to take pictures at 1 second exposure duration and no gain with the cover on the lens cap to check whether any light leaks into the camera. Repeat while activating the built-in infrared LEDs to check for internal leaks. The resulting picture should be dark if no leakage occurs. Pictures can be saved from the OpenMV IDE with a right-click on the preview pane.

# Software troubleshooting

## Automated fail-safes
Most bugs are caused by wrong user settings, and several automated checks will inform the users with messages in the openMV IDE about the most common failure causes:
* The script is stopped if windowing height or width are larger than corresponding picture dimensions.
* The user is warned when the current set time is outside the operation time (in which case the camera will go to sleep).
* If the battery voltage test results in a value below the user-set threshold, a "Battery low - Sleeping" entry will be added to the status.csv log file
* When no valid MobileNet model can be found under the user-supplied path, the camera will exit with a "Failed to load "trained.tflite" or "labels.txt", make sure to add these files on the SD card" error.
* Users are warned against using automatic exposure control with frame differencing: "ATTENTION: using automatic exposure with frame differencing can result in spurious triggers!"
* Users are warned and prevented from using ROI classification and object detection at the same time: "Object detection skipped, as it is not compatible with using ROIs!"
* The LED_module_cooldown setting should be used to avoid overheating the add-on LED module, which is more powerful and generates more heat during operation.

## Other bugs

However, some other bugs may puzzle the user. Some examples:
* Time was set with leading zeroes (e.g. "05" instead of "5"). Leading zeroes will create a string value although only numerical values are accepted
Please [contact us](mailto:kevin.darras@inrae.fr) to resolve the bugs you encounter.

## Notes on deferred image analysis
This functionality defers image analysis under a certain scale that would slow down operation. However, it has not been extensively tested to be working yet and was not used in the corresponding publication.