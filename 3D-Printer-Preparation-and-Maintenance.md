## Simple 3D Printer Preparation and Maintenance
These tasks should be done every time before printing. It requires <5 minutes and is worth the effort, to ensure a good printing result.

### 1. Ensure that the Heatbed Sheet plate sits properly on the printing table. It must be even and align with the marks on the printer.
	
> **Why?** 
> The Heatbed Sheet is kept in place by magnets. Dust and other particles can accumulate between Heatbed and Heatbed Sheet, causing a wavy/uneven surface, which prohibits proper printing.

> **How to fix?**
> Remove the carrier plate at the front edge, by placing both thumbs on the white marks and lifting the corners of the heatbed sheet with the remaining fingers. You can then pull it up. Clean the rubber-coated table with a soft paper towel or a brush.
	

### 2. Ensure that the Heatbed Sheet is clean and free of dust and fat. 
	
> **Why?**
> The first layer of the extruded polymer can only stick properly to the heatbed sheet when its surface is free of dust and fat. Residues from previous prints can cause clogging of the extruder nozzle or failures during printing.
	
> **How to fix?** 
> Rub the carrier properly with a paper towel, soaked with Isopropyl-Alcohol or Rød Sprit.	
	
>**Attention!**
>Isopropyl-Alcohol and Rød Sprit are flammable, irritating and toxic. They can cause nausea when inhaled, as well as other nasty issues. Wear protective gloves or at least skin protection cream, as well as safety glasses. 
>**DO NOT EVER** pour out Isopropyl-Alcohol or Rød Sprit over the 3D printer. Hot parts can cause an ignition, resulting in a fire, destruction of the printer, and serious injuries.
	
Known Issues: Rubbing the carrier with isopropyl alcohol did not remove all stains
		
>**Why?** 
>The carrier should be cleaned with Aceton / Ethyl-Acetate approximately ever three months. This procedure removes all remaining fat and polymer residues.

>**Attention!**
>Please do not overdo Aceton wipes, because the surface of the carrier gets worn and can become brittle.

### 3. Check that the filament sits properly in place

>**Why?** 
>The filament is the "ink" that the 3D printer uses to create shapes. It has to be molten for printing and must sit tightly in the printer head.

### 4. Let the 3D printer preheat

>**Why?** 
> To start printing, the extruder and the Heatbed must have a specific temperature. When the 3D printer warms up in advance, all the parts can reach the target operating temperature, and your print will have better quality.

>**How?**
>Turn the 3D Printer on and press the menu button. Select Preheat -> k. Wait until the printer has reached target temperatures.

### 5. Clean Nozzle
>**Why?**
>During warmup of the extuder, some Filament is pushed out. It can stick to the nozzle and cause clogging.

>**How?**
>Grab a piece of cardboard or wood and 

### 6. Calibrate Z-Axis

>**Why?**
>The first extruded Polymer Layer is the base of your print and should have the correct thickness. To achieve this, the Nozzle of the Printer head has to be at the right altitude over the carrier plate.

>**How?**
>Press the Menu Button of the Printer, scroll to calibration, press again and select z-Axis calibration. The Printer will move to 9 positions and recalibrate his z-Axis coordinates.


# Updating the Printer Firmware

1. Download the latest Firmware from [Prusa Website](https://www.prusa3d.com/drivers/) and extract the archive to a destination of your choice.
2. Connect Prusa Printer to a computer using a USB type B cable (printers connection is on the top of the black control box, you can find cables in the drawer that says "prusa reservedeler"
3. Open the the "Device Manager" (Windows) and identify to which COM-Port the printer is connected to
4. Start Prusa Slice Software and Click on Configuration -> Flash Firmware
5. Select the Firmware image (.hex) you have just downloaded and the right COM port
6. Click "Flash!" and wait until flashing is done.