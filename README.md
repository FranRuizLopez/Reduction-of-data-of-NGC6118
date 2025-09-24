# Data Reduction of Observations of Galaxy NGC6118

This repository contains the workflow, scripts, and results of the **data reduction process** applied to the observations of the spiral galaxy **NGC6118**.  
The project was carried out during the **2025/2026 academic year** as part of the **FISYMAT Master's program** at the **University of Granada**.

The main goal of this project is to reduce the observational data obtained during a single night of observing NGC6118 and to process the resulting images in order to identify **HII regions** within the galaxy.

## Overview of the Data Reduction Process

The data reduction workflow involves several key steps to clean and prepare the images for scientific analysis:

1. **Preparation of Calibration Frames**  
   - Obtain **SuperBias** and **SuperFlat** images for each filter.
   - These frames will be used to correct the galaxy images from instrumental and observational effects.

2. **Processing the Galaxy Image**  

   Once the calibration frames are prepared, the galaxy images are processed using the following steps:

   - **Cosmic Ray Removal**: Eliminate noise produced by cosmic rays that contaminate the observation.  
   - **Subtract the SuperBias**: Remove the statistical noise inherent to the CCD.  
   - **Divide by the SuperFlat**: Correct for variations in pixel-to-pixel sensitivity.  
   - **Remove Background Noise**: Reduce any unwanted background signal, such as light pollution or residual instrumental effects.  
   - **Remove Defective Pixels**: Mask or correct pixels that are defective or saturated.  
   - **Normalize by Exposure Time**: Divide the image by its exposure time to allow comparison between images.  
   - **Create the 'SuperImage'**: Combine processed images from each filter to obtain a final high-quality image of the galaxy.

3. **Identification of HII Regions**  

   After obtaining the cleaned, calibrated galaxy image, the next step is to **identify and analyze the HII regions** within NGC6118. This involves detecting emission-line regions associated with star-forming areas in the galaxy and preparing them for further scientific analysis.


