# Case preparation

The case material must be entirely opaque to result in a proper "camera obscura". A flashlight can be used to shine light through it and check the transparency of the case walls. If the material is not opaque, it must be painted as follows:
- holes (for threaded inserts and wave guides) need to be plugged (with a screw or plasticine) so that no paint clogs them
- spray a black paint layer
- the outside of the case can be sprayed with a less dark color so it does not warm up too much in the sun (depending on your sampling location).

# Threaded inserts
Threaded inserts (especially the M2 threaded inserts) should be melt-inserted with [special tips](https://hackaday.com/2019/02/28/threading-3d-printed-parts-how-to-use-heat-set-inserts/) mounted on soldering irons until the inserts are flush with the plastic.
Tolerances of the threaded insert holes will depend on your 3D printer or printing company. The diameter of the CAD insert thread cups may need to be adapted so that the threaded inserts are firmly held in place and not coming out under stress (e.g., when attached to a tripod laterally), but not too tight so that they can be inserted well.

1. Insert all six ¼-20 UNC copper threads from outside:

![image](https://github.com/user-attachments/assets/9a55ad09-70f2-4d64-84f6-16d32f767676)

2. Insert two M3 threads from the back of the backside, all the way down so that the screw head will be recessed:

![image](https://github.com/user-attachments/assets/36fd875c-64b0-4d3d-b2cf-c95e4f76865d)

3. Insert the remaining two M3 threaded inserts from the front of the frontside, all the way down so that the screw head will be recessed:

![image](https://github.com/user-attachments/assets/5b34fbcf-5f7c-4962-a55e-37f48639e447)

4. Insert the two longer M2 threaded inserts into the main board holder in the frontside:

![image](https://github.com/user-attachments/assets/6f6710cd-2558-4128-bac4-47ebb0201884)

5. Insert the four smaller M2 threaded inserts into the switch holder in the backside:

![image](https://github.com/user-attachments/assets/aff4d4bf-3258-476e-9338-caf56361005c)

6. Insert the large M12 x 0.5 threaded insert into the lens hole:

![image](https://github.com/user-attachments/assets/ee0a4509-606e-4ca4-92c0-70e2f06efdb1)

# Window and LED light pipes
Glue the transparent acrylic window (see screenshot above) inside the case with transparent epoxy glue. The glue needs to be all around the border, inside the groove, to be waterproof. Do not put too much glue or paint on the inner window walls, otherwise the LED shield won't fit inside.

For the LED light pipes, first check that the 2 mm light pipes are not too long and do not prevent the openMV board IR LEDs to be fully inserted. The light pipe ends should fit tightly with the board's IR LEDs like this:

![image](https://github.com/user-attachments/assets/cb848171-f50d-4aec-a593-239170776793)

Then, put a little bit of epoxy glue around the inner end of the light pipes and insert them into the light pipe holes (see screenshot above).

**Note:** If you intend to use the onboard IR LEDs for illuminating objects close-up at night, the sensor board can be shielded with an aluminum foil as 
near-infrared will go through the PCB and the case material and paint and thus add a diffuse reddish color to your images which considerably diminishes the image quality. It is a delicate process as aluminum is conducive: it should not be in contact with the PCB to avoid short circuits. It is best to place it around the light pipe holder tube and caps.

# Closing mechanism
File the ends of the stainless steel shaft to remove sharp edges and push it through the front- and backside hinge.

Insert the rubber silicone gasket into the backside's groove to waterproof the box. Close the box with the M3 screws to check that it closes properly. The diameter of the gasket will depend on your material's firmness.

# Main and switch PCB
Unscrew the sensor board from the openMV H7+ board to unscrew and remove the lens mount (we do not need it). Place the sensor board back onto the main board and screw it into the case's inner frontside with two long, captive M2 screws. The partial thread allows the board to be flush and parallel to the case, which avoids light leakage and unsharp images due to a tilted optical axis. Check that the LED light pipe inner ends are in close contact with the board and that the sensor board is parallel to the case (see photograph above).

Place the rubber switch cover into the switch chamber and screw the switch board into its chamber with 4 short M2 screws (an elbow screwdriver can help). The switch board presses against the rubber switch cover to waterproof the box at this junction.

# USB connectors
Screw in the USB waterproof connector, connect it with the USB cable and then through it, to the main board. Note that the rubber ring must be inside the case.
Inner view:

![image](https://github.com/user-attachments/assets/e7d21ad6-f396-4bba-a3d4-9c5c310b0f89)

Outer view:

![image](https://github.com/user-attachments/assets/eb494589-1d99-40f5-9699-ecd01f6d4c2f)


# Battery compartment
The battery connectors must be soldered to the PH2.0 wires like this:

![image](https://github.com/user-attachments/assets/8dc4440a-fb49-4745-8de6-6673e802e33e)

Wires must be ~7 cm long. Remove 3-4 mm of the end of the wires' sheath, and insert them into the holes at the side of the connectors, from the back. The sheath of the wires must be close to the hole, so that the back of the connector will press against the sheath and not the wire strands. The wire strands that come out from the front of the connector must be soldered with a soldering iron and a bit of soldering tin.

Then, insert the battery connectors into the pockets at the top and bottom of the battery compartment. Example for upper connector:

![image](https://github.com/user-attachments/assets/4ab283a8-0b74-4b5a-8b3c-534c4d4f5627)

Cut ribbons of 26 cm length and insert them into the ribbon lugs (see photo above), tie the ends with knots so they don't slip out. These ribbons will help to remove the batteries by pulling them from below.