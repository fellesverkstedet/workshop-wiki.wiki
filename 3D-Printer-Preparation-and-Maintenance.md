# Simple 3D Printer Preparation and Maintenance
These tasks should be done every time before printing. It requires <5 minutes and is worth the effort, to ensure a good printing result.

### 1. Ensure that the Heatbed Sheet plate sits properly on the printing table. It must be even and align with the marks on the printer.
	
> **Why?** 
> The Heatbed Sheet is kept in place by magnets. Dust and other particles can accumulate between Heatbed and Heatbed Sheet, causing a wavy/uneven surface, which prohibits proper printing.

> **How to fix?**
> Remove the Heatbed Sheet, by placing both thumbs on the white marks and lifting the corners of the heatbed sheet with the remaining fingers. You can then pull it up and take it to the side of the printer. Clean the rubber-coated carrier plate with a soft paper towel or brush.
![RemoveHeatbedSheetStep1](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/3DPrinter/RemoveSheet1.jpg)![RemoveHeatbedSheetStep2](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/3DPrinter/Remove%20Sheet%202.jpg)

	

### 2. Ensure that the Heatbed Sheet is clean and free of dust and fat. 
	
> **Why?**
> The first layer of the extruded polymer can only stick properly to the heatbed sheet when its surface is free of dust and fat. Residues from previous prints can cause clogging of the extruder nozzle or failures during printing.
	
> **How to fix?** 
> Rub the carrier properly with a paper towel, soaked with "Blårens" (Isopropyl alcohol). You can find the latter in the drawer that says "Cleaners and Thinners".	
	
>**Attention!**
>Isopropyl-Alcohol and other solvents are flammable, irritating and toxic. They can cause nausea when inhaled, as well as other nasty issues. Wear protective gloves or at least skin protection cream, as well as safety glasses. 
>**DO NOT EVER** pour out Isopropyl-Alcohol or Rød Sprit over the 3D printer. Hot parts can cause an ignition, resulting in a fire, destruction of the printer, and serious injuries.

### 3. Check that the correct filament is loaded and sits properly in extruder

>**Why?** 
>The filament is the "ink" that the 3D printer uses to create shapes. It has to be molten for printing and must sit tightly between the pullies of the extruder.

### 4. Let the 3D printer preheat

>**Why?** 
> To start printing, the extruder and the Heatbed must have a specific, material dependent temperature. When the 3D printer warms up in advance, all the parts of the printer can reach the normal operating temperature, and your print will have better quality.

>**How?**
>Turn the 3D Printer on and press the menu button. Select Preheat and choose the material you have loaded (normally PLA). Wait until the printer has reached target temperatures.

### 5. Clean Nozzle
>**Why?**
>During warmup of the extuder, some Filament might be pushed out. It can stick to the nozzle, damage your print and in worst case cause clogging of the nozzle.

>**How?**
>Grab a piece of cardboard or wood and remove any polymer sticking to the printer nozzle and extruder head
![Close View Nozzle](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/3DPrinter/CleanNozzle.jpg)

# Updating the Printer Firmware

1. Download the latest Firmware for **Prusa i3 MK3** from [Prusa Website](https://www.prusa3d.com/drivers/) and extract the archive to a destination of your choice.
2. Connect Prusa Printer to a computer using a USB type B cable (printers connection is on the top of the black control box, you can find cables in the drawer that says "prusa reservedeler"
3. Turn on Prusa Printer using the switch on the right side of the device
4. Open the the "Device Manager" (Windows) and identify to which COM-Port the printer is connected to
5. Start Prusa Slice Software and Click on Configuration -> Flash Firmware
6. Select the Firmware image (.hex) you have just downloaded and the right COM port
7. Click "Flash!" and wait until flashing is done.

# Advanced Maintenance


### First-Layer Calibration

>**Why?**
>The first extruded Polymer Layer is the base of your print and must stick properly to the heat bed. To achieve this, the Nozzle of the Printer head has to be at the right altitude over the carrier plate.

>**How?**
>Press the Menu Button of the Printer, scroll to calibration, press again and select first layer calibration. The Printer will move to 9 positions and recalibrate his z-Axis coordinates. It will then begin to print and offer the option to live adjust the z-axis. You should adjust the value, until the printed lines fulfills the [requirements documented by prusa](https://help.prusa3d.com/article/ZhBlGFD9Ah-live-adjust-z).

### Intensive Cleaning of heatbed sheet
	
>**Why?** 
>Rubbing the heatbed sheet with isopropyl alcohol might not have removed all stains. The heatbed sheed should be cleaned with Aceton approximately every three months. This procedure will remove remaining fat and polymer residues

> **How?** 
> Take out the heatbed sheet from the printer and wipe it with a paper towel, soaked with Acetone. You can find the latter in the drawer that says "Cleaners and Thinners".	

>**Caution**
>Please do not overdo Aceton wipes, because the surface of the heatbed sheet gets worn and can become brittle.

>**Attention!**
>Aceton is highly flammable, irritating and toxic. It can cause nausea when inhaled, as well as other nasty issues. Wear protective gloves or at least skin protection cream, as well as safety glasses. 
>**DO NOT EVER** pour Aceton over the 3D printer. Hot parts can potentially cause an ignition, resulting in a fire, destruction of the printer, and serious injuries.

	
