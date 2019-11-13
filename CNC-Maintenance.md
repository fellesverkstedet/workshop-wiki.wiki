This page explains how to go over the different steps for maintaining and using the Shopbot at Fellesverkstedet for keeping the machine in good condition and getting the best milling results. Some of these steps need to be taken care of more often than others.

# Planing sacrificial layer (flattening the bed)
Since we made an auto-homing plate there's a few steps to go over and make sure that we define the distance correctly between the zeroing plate and the top of the sacrificial layer. On our current setup (November 2019) the following steps will guide you through the planing process:

- First step is to **check if there's enough clearance** to take away 1 mm on the top, and still have enough distance between the top of the Zeroing plate and the top of the sacrificial layer, after it's milled. To do this, go to: This PC < OS(C:) < SbParts < XYandZero_Zzero_below_material.sbp
Open this file and check the value of parameter "&Zplatecorrection". (Check [this image](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/Planing%20height%20check.jpg) for reference.)

If this value is **smaller than -1.7**, you're safe to take off 1 mm. (Remember: after taking off 1 mm you will need to change this value to -0.7, and since we usually mill down to -0.5 mm in the sacrifial layer, you'll have 0.2 clearance for the sake of being safe)
If this value is **bigger than -1.7**, you'll need to unscrew the zero plate on the side and move it downwards. Explanations for this has not been written yet, but it's important to do this, otherwise users might end up unwillingly milling into the aluminium zero plate.
- Put the dovetail **milling bit into the spindle** (Or if this bit is not available, take a different big bit but make sure you generate a new planing toolpath that matches the specifications of the bit you chose and that it cuts down 1 mm deep)
- Make sure the **window and door is closed**, and you pressed the reset button to turn on the machine.
- **Run the planing file**, which will first automatically calibrate the X, Y and Z axis. You can find this in: Dropbox < Fellesverkstedet < Maintenance < Surfacing sacrificial layer < Surfacing - 19mm dovetail bit - 1mm deep - autohome.sbp
- When Shopbot asks if your material thickness is 0.001 mm, **press ok and start the job**.
- The machine will plane the sacrificial layer 1 mm deep in 2 steps: first 0.8 mm deep and then 0.2 mm extra to compensate for thermal expansion happening during the first layer.
- **IMPORTANT: After the machine is done planing** you go back to the file XYandZero_Zzero_below_material.sbp in the folder: This PC < OS(C:) < SbParts and **add 1 to the value inside "&Zplatecorrection"**. So -1.7 would become -0.7, -3 would become -2, etc... Now save the file with the updated parameter.
- Congratulations, you're done. Now get back to milling!

# Smear grease on the gears of the Shopbot
Take the multi-purpose lithium grease and a small scrap piece to spread it on the axes. Scoop tiny bits of grease and apply it to the axis, about 5 cm apart. Make sure to also move the bridge so you apply the grease to all parts of the axes.
These instructions still need to be written down.

# Squaring the machine before running higher precision jobs
These instructions still need to be written down.
