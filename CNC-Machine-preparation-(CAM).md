Preparing files for CNC-milling has 2 steps: First you design your file in CAD-software and then you use CAM-software to generate the files that will run the machine (CAD stands for Computer Aided Design and CAM stands for Computer Aided Manufacturing). Below we'll talk about the CAM part of preparation. If you're looking for the CAD file preparation, have a look at [CNC file preparation](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-file-preparation-(CAD))

On this page we explain how to prepare your machining files for cutting by using the Shopbot at Fellesverkstedet. This involves either using V-Carve or Bark Beetle. How to prepare your machining files will greatly depend on your specific project but below are a few general steps to follow along for the different software and different type of cutting (2D vs 3D).



# V-Carve
At Fellesverkstedet we've mainly been using V-carve because it's easy to set up and get familiar with, which works well for most projects coming in. However the software also has a few limits depending on what you'd like to do (mostly with 3D-milling). If you'd like to **install V-carve** and prepare your files at home you can follow the steps written [on this link](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-file-preparation-(CAD)#vcarve)

## General overview

V-carve's interface and workflow is split up into different parts. The usual workflow goes something like this:
- Create new Vcarve file with correct job dimensions and thickness
- Import file to be cut (drawn in CAD [as written down here](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-file-preparation-(CAD)) )
- Adjust/edit/transform drawings
- Create toolpaths
- Save/Export toolpaths

The image below shows an overview of a prepared Vcarve file showcasing the different functionalities of the interface.

![https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/Vcarve%20divisions2.jpg](https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/Vcarve%20divisions2.jpg)
_Overview of different functions in Vcarve. Fun-fact: this image show the Vcarve setup for [HOK-Systems](https://github.com/fellesverkstedet/HOK-Systems)_

## 2D Step-by-step

<details>
<summary>Click to expand!</summary>

### - Open V-carve and create a new file
### - Job setup: Define size and thickness of material (**Measure thickness!**)
<img src="https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/JobSetup-02-01.jpg" width="450">

### - Import drawing: File < Import... < Import vectors...
<img src="https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/Import-02-02.jpg" width="450">

### - Make sure everything looks fine with correct dimensions
Things to check before creating toolpaths:
- Are the drawings in the **correct scale**?
- Are the drawings in the **correct position** according to the origin=
- **Check for open curves**. (Edit<Selection<Select all open vectors) Make sure everything that needs to be closed is joined together.
- Do you have a way to attach the material to the machine? **Hold down circles**?
- Do you have **Dogbones** (if necessary)?

### - Setup toolpaths
- Define **cutting depth**
- Choose **correct tools for correct material**
- **Correct side** to cut
- **Cutting direction**
- **Tolerance**?
- **Tabs**?

Things to check before saving toolpaths:
- Is material thickness set to correct dimension? (Measure thickness of actual material -> Read more on why this is so important [here](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-advanced-topics#material-thickness))
- Are the cutting depths correct?
- Did you set the correct tool for each toolpath? (Wrong diameter is a classic way to screw up your project)
- Did you consider the way your piece will be kept in place when it's being cut out (Tabs? Compression bit or Downcut bit to pack dust around? Screws? Wedges?)
- Did you name your toolpaths in a structured way? (So it's easier afterwards to remember in which order you need to run the toolpaths, which toolpath does what and when to change milling bit)

### - Save toolpaths
<img src="https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/SaveToolpath.jpg" width="450">

</details>

## 3D Step-by-step

### 1 Sided 3D milling

### 2-sided 3D milling

## Vcarve tools/functions/commands

### Dogbones
There's a relatively easy way to add dogbones to your drawings in V-carve. If you don't know what dogbones are or what they do [read this](https://github.com/fellesverkstedet/workshop-wiki/wiki/CNC-advanced-topics#dogbones).

To add dogbones in Vcarve you'll need to go to the fillet tool on the left under "edit objects", as shown in the image below.

<img src="https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/210416%20Dogbone1%20med%20pil.jpg" width="800">

Then make sure you take a radius for the dogbones which matches the radius of your milling bit (Be carefull not too mix radius & diameter) and add a tiny bit more (0.25 mm for example) to allow for changing tolerance afterwards in your toolpaths. More explanations on why you would need this will follow.
<img src="https://github.com/fellesverkstedet/workshop-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/210416%20Dogbone2%20med%20pil.jpg" width="800">

