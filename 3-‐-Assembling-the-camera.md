# Threaded inserts
Threaded inserts (especially the M2 threaded inserts) should be inserted with [special tips](https://hackaday.com/2019/02/28/threading-3d-printed-parts-how-to-use-heat-set-inserts/) mounted on soldering irons so that the inserts are flush with the plastic.
Tolerances of the threaded insert holes will depend on your 3D printer or printing company. The diameter of the CAD insert thread cups may need to be adapted so that the threaded inserts are firmly held in place and not coming out under stress (e.g., when attached to a tripod laterally), but not too tight so that they can be inserted well.

1. Insert all six ¼-20 UNC copper threads from outside:

![image](https://github.com/user-attachments/assets/95b1a263-ff53-4a1d-9a65-b25fead618ea)

2. Insert two M3 threads from the back of the backside, all the way down so that the screw head will be recessed:

![image](https://github.com/user-attachments/assets/ade6f041-162d-465b-b80e-b5c03d70d831)

3. Insert the remaining two M3 threaded inserts from the front of the frontside, all the way down so that the screw head will be recessed:

![image](https://github.com/user-attachments/assets/23796d29-89af-4279-9cb6-ba040e79f786)

4. Insert the M2 threaded inserts, the two large ones are for the board holder in the front side:

![image](https://github.com/user-attachments/assets/f885afcb-8d84-4950-aa2e-d69f93cb0c0c)

5. Insert the four smaller M2 threaded inserts for the switch module in the backside:

![image](https://github.com/user-attachments/assets/14ede0c5-b783-4cc0-9976-29b493422521)

6. Insert the large M12 x 0.5 threaded insert into the lens hole:

![image](https://github.com/user-attachments/assets/e47979d6-99e0-48fe-b3c2-6d31a4359d10)

# Window and wave guides
Glue the transparent acrylic window (see screenshot above) inside the case with transparent epoxy glue. The glue needs to be all around the border, inside the groove, to be waterproof. Do not put too much glue or paint on the inner window walls, otherwise the LED shield won't fit inside.

For the wave guides, first check that the 2 mm wave guides are not too long and do not prevent the openMV board IR LEDs to be fully inserted. The wave guide caps should fit tightly with the board's IR LEDs like this:
![image](https://github.com/user-attachments/assets/cb848171-f50d-4aec-a593-239170776793)

Then, put a little bit of epoxy glue around the inner end of the wave guides and insert them into the wave guide holes:

![image](https://github.com/user-attachments/assets/477d4673-b2b5-4d6d-aeba-4741994a831a)

# Closing mechanism
File the ends of the stainless steel rod to remove sharp edges and push it through the front- and backside hinge.

Glue the rubber silicone gasket into the backside's groove to waterproof the box. Close the box with the M3 screws to check that the box closes properly.

# Main and switch PCB
Unscrew the sensor board from the openMV H7+ board to unscrew and remove the lens mount (we do not need it). Place the sensor board back onto the main board and screw it into the inner frontside with two long M2 screws. Check that the LED wave guide tube caps are in close contact with the board and that the sensor board is parallel to the case:

Place the rubber boot into the switch chamber. Unfortunately, the seller could not provide us with a thick enough rubber boot, so we need to apply silicone glue after inserting the blue rubber boots:

Try to put the silicone glue around the border of the button chamber, not inside the rubber boot (on the picture above I did a bad job).
After the glue dried, screw the switch board into its chamber with 4 short M2 screws:

The switch board presses against the rubber boot to waterproof the box at this junction.

USB connectors
Screw in the USB waterproof connector, connect it with the USB cable and then through it, to the main board. Note that the rubber ring must be inside the case.
Inner view:

Outer view:

Connect the USB cable with the board.
Battery compartment
The battery connectors must be soldered to the PH2.0 wires like this:

Unfortunately, the company that fabricated the switch (see photo below) did not orient the connectors as desired, so we need to switch the orientation of the female PH2.0 connector (above) by swapping the wires.
The wires must be ~7 cm long (I cannot confirm the exact length because we do not have the switches yet). Remove 3-4 mm of the end of the wires' sheath, and insert them into the holes at the side of the connectors, from the back. The sheath of the wires must be close to the hole, so that the back of the connector will press gainst the sheath and not the wire strands (see example below: red wire). The wire strands that come out from the front of the connector must be soldered with a soldering iron and a bit of soldering tin.

Then, insert the battery connectors into the pockets at the top and bottom of the battery compartment:

Note: disregard the wires in the picture above!
The switches that we will obtain from the PCBway company are like this:

Unfortunately, the company did not orient the connectors as desired, so we need to switch the orientation of the female PH2.0 connector by swapping the wires. After this, connect the switch with the PH2.0 connectors so that red goes on red, black on black, and insert the
Cut ribbons of 26 cm length and insert them into the ribbon lugs (see photo above), tie the ends with knots.