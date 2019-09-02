This page is still a Work-In-Progress. Explanatory images and examples will be added in the future.

Here we will explain how to prepare your digital files for cutting using the Shopbot at Fellesverkstedet. A large part of preparing your files will depend on your specific project but below are a few general guidelines. Preparing files for CNC-milling has 2 steps: First you design your file in CAD-software and then you use CAM-software to generate the files that will run the machine.

The first thing to consider is whether you will be cutting a 2D file or a 3D file. In general 2D files have quicker production and preparation time in comparison to 3D files. 2D files are often used for cutting out shapes or for engraving text or a logo. 3D files are mostly used for making 3D shapes like sculptures, molds or landscapes.

# 2D
The important part about 2D cutting is that you will need to have a vector file as a .dxf that we can import into v-carve.
### Filetypes & software
Dxf files can usually be exported from 2D vector-based software like illustrator, inkscape, etc or using most 3D CAD-software like Rhino3D, Onshape, Fusion 360, etc. (if you use Affinity designer it's also possible to export as .svg)\


Note: importing a non-vectorised image into a vector-based software and exporting that image straight to a dxf does not result into a correct vector file. 

### Precision & units

### Layout pieces to be cut
To lay out the pieces for cutting you first draw a square with the dimensions of your material. Then position the pieces that will be cut inside the material. Leave enough space from the edges of the material as you will need space to screw the material onto the machine later. 25 mm from the edge is safe when using a 6 mm diameter bit.

Leave also enough space between the pieces as the diameter of the bit needs to pass in between them. Having 15 mm between the pieces is safe for a 6 mm diameter bit.

Note: both these distances can be pushed to a certain extent but require more attention when preparing the files in the CAM-software and during the milling process.


### Bonus: Layers
This step is not necessary but will make things easier when setting up the job later in Vcarve. Put the curves that have different operations onto different layers with their own colors.



# 3D
For 3D milling you will need an .stl file of the object you want to mill. In case your object is bigger than the material you have, you will need to split up the model into separate pieces. Each piece then becomes a separate .stl file.
Since we only have 3-axis machines at Fellesverkstedet, it's best to avoid undercuts. Undercuts are cavities that the milling bit cannot reach, as shown in the image below.
![](https://github.com/fellesverkstedet/felles-wiki/blob/master/Images%20for%20wiki/Shopbot/File%20prep/190829%20Undercuts.jpg)