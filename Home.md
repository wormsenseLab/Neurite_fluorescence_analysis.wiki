Welcome to the Neurite_fluorescence_analysis wiki!

This document contains detailed explanation about the methods used for the automated analysis of punctate and diffuse fluorescence in ALM neurites.

We will use the image below as an example to illustrate how the code functions. This image shows a dual color fluorescence micrograph of an ALM neuron, where MEC-4 is labeled in green and NID-1 is labeled in red. Both proteins have punctate localization along the ALM. The raw data for this image was collected on the Keyence BZ-X1000 inverted epifluorescence microscope and the overlapping panels were stitched together using the proprietary automated image stitching software from Keyence.

![image](https://user-images.githubusercontent.com/42414664/206114502-89280592-e520-4a25-9d68-9248f962abe0.png)

This document contains the following sections:
1. Image pre-processing
2. Details of the analysis methods used in the code
3. How to interpret the output files


STEP 1: Tracing the neurite to straighten it and save as a straightened and cropped image.


* Open the raw image in Fiji/ImageJ and use the "Segmented Line" tool to trace the neuron as shown below. Always start tracing at the part of the neurite closest to the cell body and trace all the way to the distal end of the neurite. 

<img width="960" alt="image" src="https://user-images.githubusercontent.com/42414664/206115533-38de85a8-8bf9-4129-be76-f3b817180e07.png">



* Set the line width to 20. Also check the box next to "Spline fit" to obtain a smooth line.
<img width="960" alt="image" src="https://user-images.githubusercontent.com/42414664/206119480-40f4b605-278e-4bec-a7c0-02ea71ef3cfe.png">


* Use the "Straighten" function to generate a straightened image of the neurite.
<img width="960" alt="image" src="https://user-images.githubusercontent.com/42414664/206120954-b5746ae1-6954-4969-9fc2-ad81bd0bf304.png">


* This generates a long image that is 20 pixels wide, where the central rows of pixels contain the neurite.
<img width="843" alt="image" src="https://user-images.githubusercontent.com/42414664/206121424-fa0f0ba8-980a-49b2-9bbb-dcb565724815.png">
<img width="870" alt="image" src="https://user-images.githubusercontent.com/42414664/206123130-15522fb6-0003-4b6e-a153-26dc0a48d366.png">


* Save this straightened image file as .tif.
Name the file in the following format: <date (yyyymmdd)>_<strain identifier>_<serial number>.tif
Example: 20190923_GN941_01.tif
Save all the straightened images in the same directory to be batch processed for analysis.