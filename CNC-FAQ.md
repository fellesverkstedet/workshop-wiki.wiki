Commonly asked questions about the CNC-milling machines:

### Before file preparation
[What size and thickness can you mill at Fellesverkstedet?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#what-size-and-thickness-can-you-mill-at-fellesverkstedet)   
[Which materials can you cut with the CNC?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#which-materials-can-you-cut-with-the-cnc)   
[How much does it cost?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#how-much-does-it-cost)   
[How precise can the machine cut?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#how-precise-can-the-machine-cut)   
[When can I use the machine?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#when-can-i-use-the-machine)   
[How should I prepare my files?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#how-should-i-prepare-my-files)   
[Can we pay Fellesverkstedet to do the milling?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#im-not-interested-in-i-dont-have-the-time-for-milling-the-files-myself-can-we-pay-you-to-do-this)   
[Can we pay Fellesverkstedet to make the drawings for cnc-machining?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#im-not-interested-in-i-dont-have-the-time-for-making-the-drawings-myself-can-we-pay-you-to-do-this)   

### During/After milling   
[The machine is cutting too deep/not deep enough](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-machine-is-cutting-too-deepnot-deep-enough)   
[The machine is cutting in the wrong position or tries to move in a wrong direction off of the machine](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-machine-is-cutting-in-the-wrong-position-or-tries-to-move-in-a-wrong-direction-off-of-the-machine)   
[The machine only cuts in 1 direction](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-machine-only-cuts-in-1-direction)   
[The milling bit broke, how come?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-milling-bit-broke-how-come)   
[My parts don't fit together the way they were supposed to?](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#my-parts-dont-fit-together-the-way-they-were-supposed-to)   
[The milled sides of my parts look bad](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-milled-sides-of-my-parts-look-bad)   
[I get an error when trying to run a file](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#i-get-an-error-when-trying-to-run-a-file)   
[The machine is moving very slowly in corners and circles or has weird acceleration and stopping speeds](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-FAQ#the-machine-is-moving-very-slowly-in-corners-and-circles-or-has-weird-acceleration-and-stopping-speeds)   


# Before file preparation
### What size and thickness can you mill at Fellesverkstedet?

The machine has a bed size of **2440 mm x 1220 mm**. The max depth for milling is **60 mm**, but if you have a project with this thickness, make sure to check with us since how well this works largely depends on your material and project.

### Which materials can you cut with the CNC?

Materials the cnc-machine at Fellesverkstedet most commonly cut are **wood** (mdf/hdf, plywood, solid wood, ...), **plastics** (acrylic, POM, Corian, ...), **foam** (isopor, PUR, expanded pvc, ...) and **soft metals** (aluminium, brass, copper, ...). However, there are also ways to cut soft steel, carbon, or use a drag-knife to cut fabrics or paper, though these might require more experimentation.

### Can Fellesverkstedet order materials?
**Sure**, get in touch with us! We have a lot of suppliers, through whom we can source almost anything. Give us a notice and your materials will be waiting for you when you arrive! We also have a wide selection of leftovers that are available to use, and of course, if you want to bring your own materials, that's fine as well! Do note that we add a small compensation per sheet you've brought yourself.

### How much does it cost?

How much the final price will be largely depends on your project and there's no way we can give a price in advance. However, at Fellesverkstedet **you only pay the price the machine is actually milling**. We don't ask you to pay for the one-to-one guidance you get, which makes it very accessible to get started with the machine. For the latest prices check out our website at [https://www.fellesverkstedet.no/pricing](https://www.fellesverkstedet.no/pricing). 
Do note that depending on your project you might need to buy **milling bits**. We have some free bits in stock that have been donated by previous users, but it's not certain we have the perfect tool (or still with a sharp blade) in stock. Prices of milling bits vary according to size, type and amount of cutting blades.

### How precise can the machine cut?

The machine has a precision of **0.05 mm, BUT** there are all kinds of factors that can influence that precision: The milling bit you are using, the material you're cutting and the way you fixed it to the machine, the way you set up your tool-paths, and the speed & direction of cutting.

### When can I use the machine?

**Get in touch** with us and then we can book you in for a pre-production meeting where we go over the details of your project and find a time in the calendar that works with the size of your project. Make sure you have your drawings ready as much as possible before coming. [https://www.fellesverkstedet.no/contact](https://www.fellesverkstedet.no/contact)

### How should I prepare my files?

For 2D cutting, preferably as a **.dxf** (or Rhino-file), for 3D as a **.stl** (or Rhino-file, depending on the geometry). More information can be found on this page: [CNC file preparation (wiki page)](https://github.com/fellesverkstedet/felles-wiki/wiki/CNC-file-preparation-(CAD))

### I'm not interested in/ I don't have the time for milling the files myself. Can we pay you to do this?

**We don't produce for you**, however we can direct you to the right people that can do the work for you.

### I'm not interested in/ I don't have the time for making the drawings myself. Can we pay you to do this?

**We don't prepare drawings for you**, however we can direct you to the right people that can do the drawing for you.

# During/After milling
### The machine is cutting too deep/not deep enough
- Make sure you tightened the milling bit
- Check your settings (cutting depth and thickness of material in Vcarve)
- Check the thickness of your material
- Check if the material is bend or not screwed down properly in the affected areas.

### The machine is cutting in the wrong position or tries to move in a wrong direction off of the machine
- Make sure that your drawing is positioned correct according to the origin point (in vcarve this mistake often happens when opening a dxf instead of importing the dxf after creating a new file with the correct job setup)
- It is possible that the machine got moved when it got turned off or the ramping settings and the coordinates got messed up during a crash with the machine or the software. In that case you can try to zero the machine only in the X and Y axis by pressing "C3" in the shopbot software before starting the job.

### The machine only cuts in 1 direction
- Check and make sure the back of the dust extraction is not hitting part of the material that's sticking out

### The milling bit broke, how come?
- Check if any pieces came loose and accidentally bumped into the milling bit
- Check the settings (pass depth, cutting depth, speeds & feeds) and adjust accordingly
- Check if the milling bit was sticking out too much (for some materials this can cause vibrations breaking the bit)
- Check if you perhaps accidentally milled a screw

### My parts don't fit together the way they were supposed to?
- Check if your drawings are correct
- Check the settings you used for calculating the tool-paths (check the diameter of the bit and, in case you used tolerance, make sure the tolerance and the milling direction you used is correct)
- Check if the milling bit you put in the machine corresponds to the diameter you used for creating the tool-paths.
- Check if the pieces accidentally moved during milling

### The milled sides of my parts look bad
- Check if the direction of cutting is correct (conventional for wood, climb for metal & plastics)
- Check the feeds & speeds-settings you used for calculating the tool-paths
- Check if the milling bit is not sticking out unnecessarily long, causing more deflection
- Consider using a new and sharp milling bit

### I get an error when trying to move/start the machine
- Check if the door and window to the shopbot room are closed.
- Check if the emergency stop is in its release position
- Check if you pressed the "reset" button when starting the machine
- Check if the machine is positioned outside of its cutting limits. (= too far to the left, right, front, back or up)  If so, turn off the machine by opening the door and move the spindle back into the cutting area manually.

### I get an error when trying to run a file
- Check if there are any weird symbols ( , & ! ? ) in your file name and remove them

### The machine is moving very slowly in corners and circles or has weird acceleration and stopping speeds
- This might mean the ramping values got messed up, often caused by a crash with the machine or crash in the shopbot software. This can be fixed by going in the Shopbot software to Utilities<Reset Default Settings. The software will ask 2 times whether you want to do this. Confirm 2 times and then select the file according to the machine you are trying to fix (left or right). Warning: This will mess up the coordinates of the machine so you might want to zero in X and Y direction (by going to Cuts<Home X and Y axes using proximity switches (or shortcut C3)) before using the machine.