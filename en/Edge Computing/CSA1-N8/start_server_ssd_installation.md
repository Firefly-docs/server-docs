# SSD Installation

<Callout type="warn" title="Important Notice">
The SSD for the CSA1-N8 can only be installed on the daughter board. The disassembly and assembly process carries risks, and improper operation may damage the hardware. Please operate carefully.
</Callout>

<Callout type="warn" title="Safety Warning">
Before installing the SSD, completely disconnect the server from external power and wear an anti-static wrist strap to avoid electrostatic damage to the motherboard, daughter board, and SSD. During disassembly, do not directly touch circuit board solder joints, chip pins, or the SSD gold fingers.
</Callout>

## Removing the Chassis Cover [step]

1. Power off the server and disconnect external power, then wait until the device is fully powered down.
2. Use a Phillips screwdriver to remove the chassis cover screws.
3. Slide the cover backward and lift it off.
4. After opening the cover, the internal structure of the server is visible, as shown below.

![Long heatsink after opening the cover](../../../servers_img/CSA1-N8/ssd_installation/long_heatsink.png)

<Callout type="info" title="Heatsink Type">
The CSA1-N8 provides two cooling structures: independent heatsinks and a long heatsink. This document uses the long heatsink as an example. If independent heatsinks are used, the daughter board can be removed directly.
</Callout>

## Removing the Heatsink [step]

1. Use a screwdriver to remove the fixing screws of the long heatsink.
2. Lift the long heatsink vertically to avoid scratching the boards below.
3. After removing the heatsink, the compute daughter board below is visible.

## Removing the Daughter Board [step]

1. Use a screwdriver to remove the fixing screws of the daughter board.
2. Remove the daughter board and place it on an anti-static mat or in an anti-static bag.
3. The M.2 SSD slot is located below the daughter board, as shown in the red box below.

![SSD slot below the daughter board](../../../servers_img/CSA1-N8/ssd_installation/ssd_slot_location.png)

## Installing the SSD [step]

1. Confirm that the SSD is an M.2 2230 NVMe drive.
2. Align the SSD gold fingers with the slot notch and insert the SSD at an angle of about 30° until it is fully seated.
3. Press down the tail of the SSD so that the screw hole aligns with the standoff, then secure it with a screw.

<Callout type="info" title="Installation Orientation">
The notch direction of the SSD gold fingers must match the slot notch. Do not force the SSD in the reverse direction, as this may damage the slot or the SSD.
</Callout>

## Reassembling the Server [step]

1. Reinstall the daughter board and tighten the fixing screws.
2. Reinstall the heatsink and tighten the fixing screws. Do not press the long heatsink too tightly, otherwise the daughter board may be damaged.
3. Reinstall the chassis cover and tighten the fixing screws.
4. Connect external power and verify that the system recognizes the SSD after power-on.