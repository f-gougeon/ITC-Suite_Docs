# ITC-Suite_Docs --- Main documentation directory

## Individual tree crown (ITC) approach to forest inventory

Most forest inventories in Canada are still produced largely through the interpretation of images and anchored by field surveys, 
a tedious and costly process. 
Improvements in the accuracy, timeliness and cost-effectiveness of forest information are badly needed, from the local to national and global levels.

With the advent of higher-resolution satellite and aerial sensors, as well as more sophisticated computer image analysis, Canadian Forest Service researchers 
at the Pacific Forestry Centre have been working on a different approach. 
Instead of delineating large ensembles like forest stands and then assessing their content, they recognized that it would be more useful 
for computers to delineate individual tree crowns(ITCs), assess their species and then regroup them into forest stands (if needed).

The researchers have developed the ITC Suite, consisting of about 35 computer programs that use this approach. 
The system is semi-automatic, requiring people only to provide sample areas or trees with which to “train” the computer in species recognition, and then to assess the results.

![PRF_ITCs_Classif.jpg](./images/PRF_ITCs_Classif.jpg)

__Figure 1 -__ ITC-based forest inventory of part of the Petawawa Research Forest, Ontario.


Training the computer to consistently recognize more than a dozen species over the inventory area involves masking the non-forested areas and then delineating ITCs in all of the images, 
classifying them into species, and regrouping them into typical forest stands (Figure 1). 
Precise species composition and other forest information is produced for each stand in a format directly transferable to a Geographic Information Systems (Figure 2).

![ITCPCD_Resuts.jpg](./images/ITCPCD_Resuts.jpg)

__Figure 2 -__ ITC-based stand information typically transferred to GeographicInformation Systems.


Aerial LiDAR data or stereo image autocorrelation can be used to produce precise Digital Canopy Model(DCM), 
which can in turn can be used to assess forest stand heights or ITC heights. 
Wood volumes can be calculated the conventional way, but using more precise species compositions, 
or on a stand basis, or on an ITC basis, as functions of species, crown area, and height.

For stand’s species composition and ITC-based volume, check the following:
<P>
Gougeon, F.A.; Leckie, D.G; Woods M. 2023.
<A HREF="https://ostrnrcan-dostrncan.canada.ca/handle/1845/218112">
Individual Tree Crown (ITC) Inventory and Analysis of the Petawawa Research Forest:
Stand’s species composition and ITC-based volume.</A>
PFC Information Report. BC-X-460.
Natural Resources Canada, Canadian Forest Service, Pacific Forestry Centre, 
Victoria, B.C., Canada. nn p.
</P>

Even though the ITC-Suite was originally developed to analyse aerial multispectral data,
images from the current generation of high-resolution satellites can also be used for ITC-based forest analysis, see:

<P>
Gougeon, F.A.; Labrecque, P.; Guérin, M.; Leckie, D.G. 2019.
<A HREF="https://ostrnrcan-dostrncan.canada.ca/handle/1845/222640">
Semi-automatic individual tree crown analysis of forests from high spatial resolution 
satellite images: Comparison with a Quebec ecoforestry map.</A>
PFC Information Report BC-X-445.
Natural Resources Canada, Canadian Forest Service, Pacific Forestry Centre, 
Victoria, B.C., Canada. 24&nbsp;p.
</P>

Of course, the ITC-Suite can also be used to analyse data from drone acquisitions, 
although it is generally advisable to degrade the image resolution to around 30-50 cm/pixel.

In addition, the ITC Suite has been used for a variety of specialized inventories (e.g., single species or snag detection, damage and health issues, gap assessments) 
and has specialized modules for regeneration assessments.

While the ITC information is currently regrouped at the forest stand level, 
it may soon be gathered and used directly for forest management and operation planning. 

With high-resolution satellite or aerial images, precise, accurate and timely semi-automatic ITC-based forest inventories could replace the costly process being used today.

Originally developed for the PCI Catalyst/Geomatica/EASI environment, the ITC-Suite (GDAL version) is now available for the ArcGIS or ArcGIS Pro environment as shown below:

![GDAL_ITC-Suite_Main_Fig.gif](./images/GDAL_ITC-Suite_Main_Fig.GIF)

__Figure 3 -__ The ITC-Suite (GDAL version) used from a Toolbox within the ArcGIS environment

<br>



## List of ITC-Suite Programs (GDAL version)

### <ins>Pre-Processing</ins>

**AVE_FILTER - Average Smoothing**

- To produce a smoothed image useful (needed) for itcvfol_g of the ITC-Suite

**ITCAFAV - Adaptive Smoothing**

- To smooth various image areas "more or less" depending on needs.

**BMCOMBO - Bitmap combinations**

- Program to combine two bitmaps into a third one

**IMA_THR - Image Thresholding**

- To threshold (using a range) an image channel, typically to produce the non-forest mask

**NDVI_IMA - Normalized Vegetation Index Image**

-  	From two input images assumed nIR and RED, this program creates an NDVI image

**GLINV - Grey Level Invertion of an Image**

- Works with 8-bit or 16-bit images, but only 8 to 8, 16 to 16

**GRAD_DC - Gradient-based Directionality Content**

- Produces an output image related to the amount of gradient directionality found in
  small areas (blocks) of the input image in a direction commensurate with SUNANG

**HOMOGEN - Homogeneity (OR Inhomogeneity) within an image**

- Produces an output image convaying the texture "homogeneity"
	of the input image based on a specific variable (HOMOVAR)

### <ins>ITC-Analysis</ins>

**LATTOPS - Locally Adaptive Tree Tops**

- Finds treetops (TTs) in dense areas and treetops with specific shadows
	in more open areas, as designated by the directionality mask (DIRMASK).

**ITCVFOL - Individual Tree Crown Valley Following**

- Produces an output bitmap (1 bit tif) representing lines and
	areas of shaded material between tree crowns. Done by following
	valleys of shaded material (dark) between brighter tree crowns.

**ITCISOL - Individual Tree Crown Isolation** 

- Produces an output bitmap (1 bit tif) showing
	distinct individual tree crowns (ITC) using
	a rule-based approach to continue and formalize the 
	outlines of tree crowns and tree clusters partially 
	delineated by ITCVFOL

**ITCMG - ITC Mask Generator (LIT/SHADED/TT)**

- Generates a bitmap assumed representative of the lit side, shaded side, or top of tree crowns

**ITCSSG - ITC Species Signature Generator**

- Generates ITC-based signatures for different species of trees.

**ITCSC - Individual Tree Crown (ITC) Supervised Classifier**

- Classifies the ITCs into different species using a Maximum-Likelihood decision rule.

**ITCCA - Individual Tree Crown (ITC) Classification Accuracy**

- Generates a confusion matrix for testing areas versus
 the classes resulting from the ITC classifications.  

### <ins>Post-Processing</ins>

**THICKBIT - Thicken bits in a bitmap**

- Thicken bits from a bitmap, typically to make them more visible (e.g., from treetops)

**ITCSFIL -Individual Tree Crown Size Filter**

- Generates a bitmap containing only the crowns within a certain range of crown sizes, diameters, execentricity. 

**ITCPCD - ITC Polygon Content Description**

- Ouputs statistics about classified ITCs for each polygon  (forest stand) of a vector layer
  
**STEMDENS - Produces a stem density image**

-  Generates a raster image where each pixel value is relative to the number of stem/hectare in its neighbourhood.

**CCLOSURE - Produces a crown closure image**

- Generates a raster image where each pixel value is relative to canopy closure in a given neighbourhood.

**SHAD_LEN - To find length of tree shadows in sparsely treed areas**

- From a bitmap showing tree shadows (often acquired by simple thresholding),
this program generates a bitmap containing some shadow length within
given ranges of lengths and widths


<br>

##  Notes

The Suite can be used from a Windows "Command Prompt" window or a Linux terminal shell window.
I generally prefer to use the ITC-Suite that way, but that's me.
This feature is very useful to create simple text-based scripts towards more automation.
This should also make possible the use of the ITC-Suite from other environments (e.g., R, Python)
<P>
An example of such a script is <B>Example_Gdal_ITC-Suite_Run.txt</B> (above)
</P>

<br>

##  ITC-Suite Manuals

For details on all the individual programs' parameters, please check the main "plain text" manual of the GDAL version of the ITC-Suite:

[ITC-Suite_GDAL_Info.txt](./ITC-Suite_GDAL_Info.txt)

Compiling (and running) instructions are found at (most modern starting around line 400) :

[GDAL_ITC-Suite_Compile.txt](./GDAL_ITC-Suite_Compile.txt)

If on a windows machine, you can download and may be able to use the following user-friendly version of the manual:

[ITC-Suite_GDAL.chm](./ITC-Suite_GDAL.chm)


For additional info on how to run the ITC-Suite, 
one should check the ITC-Suite Manual from 2010 (meant for the PCI environment).
It is highly recommended to read the first 12 pages to get a good overview of the ITC-Suite.

<P> Gougeon, F.A. 2010.
<A HREF="https://ostrnrcan-dostrncan.canada.ca/handle/1845/247283">
The ITC Suite Manual : A Semi-Automatic Individual Tree Crown (ITC) Approach to Forest Inventories. </A>
Natural Resources Canada, Canadian Forest Service, Pacific Forestry Centre, 
Victoria, B.C. Canada.  June 2010. 92 &nbsp;p. </P>

<P>
These Web pages illustrate some use of the ITC-Suite:

<P>
<!-- [Individual tree crown (ITC) techniques](https://cfs.nrcan.gc.ca/projects/102) -->
<!-- [Individual tree crown (ITC) techniques] (./html-pdf/FG_ITC_Techniques_2026.html.pdf) -->
<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/ITC_Techniques/FG_ITC_Techniques_2026.html"> 
Individual tree crown (ITC) techniques
</A>

<P>
<!-- [ITC analysis of satellite images](https://cfs.nrcan.gc.ca/projects/103) -->
<!--  [ITC analysis of satellite images] (./html-pdf/FG_ITC_Ana_Sat_Ima_2026.html.pdf) -->
<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/ITC_Ana_Sat_Ima/FG_ITC_Ana_Sat_Ima_2026.html"> 
ITC analysis of satellite images </A>

<P>
<!-- [ITC analysis of aerial images](https://cfs.nrcan.gc.ca/projects/113) 
[ITC analysis of aerial images](./html-pdf/FG_ITC_Ana_Aerial_Ima_2026.html.pdf) -->
<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/ITC_Ana_Aerial_Ima/FG_ITC_Ana_Aerial_Ima_2026.html"> 
ITC analysis of aerial images </A>

	
<P>
<!-- [Forest regeneration assessment techniques](https://cfs.nrcan.gc.ca/projects/114)
[Forest regeneration assessment techniques](./html-pdf/FG_Regen_2026.html.pdf) -->
<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/Regeneration/FG_Regen_2026.html"> 
Forest regeneration assessment techniques </A>
	
<P>
Publications about the ITC-Suite and its many applications can be found at:

<!-- [List of FG's Publications](./html-pdf/publications_e.html.pdf) -->
<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/FG_CV/publications_e.html"> 
Publications </A>

Thanks,
		François

<!-- [François A. Gougeon CV](./html-pdf/FG_CV_2026.html.pdf) -->

<A HREF="https://f-gougeon.github.io/ITC-Suite_Docs/FG_CV/FG_CV_2026.html"> 
François A. Gougeon CV </A>

<P>



