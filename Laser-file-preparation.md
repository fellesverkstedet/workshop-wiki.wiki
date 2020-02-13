The laser at Fellesverkstedet has a cutting area of 640 mm by 460 mm so make sure you stay within those boundaries with your material & drawing. Preferably also leave some space between the edges of your material and your drawing. This way you have a bit of slack with positioning your drawing and material. 2 mm is usually safe.

## Types of cutting
There are 2 ways to use the laser: 1 is to have the laser follow our vector lines and thus cutting into or though the material. The other is to have the laser engrave the drawing.
By engraving, the laser will rapidly move from left to right while going down line by line, similar to how a normal ink printer works.

[![This video shows both processes: First the laser engraves the image (video is sped up) and then it cuts through the material using a vector curve]
<iframe width="560" height="315" src="https://www.youtube.com/embed/aPML_O3L6s4?controls=0&amp;start=18" frameborder="0" allow="accelerometer; autoplay; encrypted-media; gyroscope; picture-in-picture" allowfullscreen></iframe>

Engraving obviously takes way more time than cutting so this is something to be considered when preparing you design.

## Filetypes & software
The laser cutter is setup as a printer in the computer, which means we can prepare our files in either Illustrator or Rhino and then "print" the geometry to the laser-cutter. However, it is also possible to prepare your file in other software and then import them into Illustrator as long as they are either vector file or jpeg (in case you'd like to engrave).

## File preparation

### Cutting
For parts that you would like to cut out, you will need a vector drawing. There are ways to automatically convert bitmap images into vector files but it will greatly depend on the contrast of the image and might require some manual tweaking of the settings: Search on Google for "Trace image" + the name of the software you work with (Illustrator or inkscape for example) 

Give parts to be cut a red color and make sure the RGB value is set correctly to Red = 255, Green = 0, Blue = 0. Also make sure the stroke width is set to 0.01 (pt or mm).
![](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/Laser/Screenshot%202019-09-09%2015.14.05.png)

### Engraving
Engraving can be done with both a vector file or a bitmap. For vector files you will need to make an infill which is black and the RGB Value is set to Red = 0, Green = 0, Blue = 0.
![](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/Laser/Screenshot%202019-09-09%2015.14.35.jpg)

---

**Up until this step is all the preparation you can do before actually operating the laser cutter. Now you're good to go and ready to send your design to the lasercutter, which we will explain below.**

---

## "Printing" your design
### From Illustrator:
Make sure the dimensions of your file are 640 x 460 mm. (If you're at Fellesverkstedet you can also just make a new file and copy paste your drawing into that new file).

After preparing your file and making sure you have the correct RGB values and stroke thickness (not for engraving) you are ready to send your job to the laser cutter. If it's the first time you are cutting this material or this thickness it's always a good idea to first make a testcut using a small square.


To send the file to the laser you go to File -> Print (or Ctrl+P) and the print menu will pop up. In this menu click Setup -> Preferences -> Pen. Here you will be able to change the power and speed of Red and Black according to the material and thickness you want to cut. (For suggestions on which settings to use check this page: [Laser settings (wiki page)](https://github.com/fellesverkstedet/felles-wiki/wiki/Laser-settings)


This page is still under construction... :(