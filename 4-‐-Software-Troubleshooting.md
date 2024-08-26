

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