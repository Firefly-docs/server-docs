# SSD Installation

<Callout type="warn" title="Important Notice">
The M.2 2280 NVMe SSD for the CSB1-N10 can be installed on both the BMC and the daughter board; for CSB1-1684X models, installation is supported only on the BMC. The disassembly and assembly process carries risks, and improper operation may damage the hardware. Please operate carefully.
</Callout>

<Callout type="warn" title="Safety Warning">
Before installing the SSD, completely disconnect the server from external power and wear an anti-static wrist strap to avoid electrostatic damage to the motherboard, BMC, daughter board, and SSD. During disassembly, do not directly touch circuit board solder joints, chip pins, or the SSD gold fingers.
</Callout>

## Removing the Chassis Cover [step]

1. Power off the server and disconnect external power, then wait until the device is fully powered down.
2. Use a Phillips screwdriver to remove the chassis cover screws.
3. Slide the cover backward and lift it off.

## BMC-Side SSD Slot [step]

After opening the cover, the M.2 SSD slot on the BMC side is directly visible. There is no need to remove the BMC or the daughter board. The slot is shown in the red box below.

![SSD slot on the BMC side](../../../servers_img/CSB1-N10/ssd_installation/bmc_ssd_location.png)

## Daughter Board-Side SSD Slot [step]

The daughter boards of the B1 all use independent heatsinks. Remove the daughter board directly to access the M.2 SSD slot.

1. Use a screwdriver to remove the fixing screws of the daughter board.
2. Remove the daughter board and place it on an anti-static mat or in an anti-static bag.
3. After removing the daughter board, the M.2 SSD slot below the daughter board is visible. The slot is shown in the red box below.

![SSD slot on the daughter board side](../../../servers_img/CSB1-N10/ssd_installation/subboard_ssd_location.png)

## Installing the SSD [step]

1. Confirm that the SSD is an M.2 2280 NVMe drive.
2. Align the SSD gold fingers with the slot notch and insert the SSD at an angle of about 30° until it is fully seated.
3. Press down the tail of the SSD so that the screw hole aligns with the standoff, then secure it with a screw.

<Callout type="info" title="Installation Orientation">
The notch direction of the SSD gold fingers must match the slot notch. Do not force the SSD in the reverse direction, as this may damage the slot or the SSD.
</Callout>

## Reassembling the Server [step]

1. If the SSD is installed on the daughter board side, reinstall the daughter board and tighten the fixing screws.
2. Reinstall the chassis cover and tighten the fixing screws.
3. Connect external power and verify that the system recognizes the SSD after power-on.