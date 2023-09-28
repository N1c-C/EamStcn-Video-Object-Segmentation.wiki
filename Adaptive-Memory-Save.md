
# Trigger Function for Adaptive Memory Save


The adaptive save function determines the amount of pixel change in the image and segmentation masks between frames to determine if a frame should be saved to memory.

The image difference D<sub>f</sub> between frames is calculated from: 
<p align="center">
    <img width="40%" src="https://github.com/N1c-C/EamStcn-Video-Object-Segmentation/assets/103114303/e2e2f4e9-eaa7-4d4c-96d6-67657bc98444"></p>
     
The mask difference D<sub>m</sub> between frames is calculated as:
<p align="center">
    <img width="40%" src="https://github.com/N1c-C/EamStcn-Video-Object-Segmentation/assets/103114303/91ef1f4b-11f5-44bb-a9ed-314c6892b040"></p>

In turn, the rate of  image and mask variation IV<sub>f</sub> and IV<sub>m</sub> can be found from:
<p align="center">
    <img width="35%" src="https://github.com/N1c-C/EamStcn-Video-Object-Segmentation/assets/103114303/f8332a1f-0d13-4454-b975-072c56818475"></p>


The control model was used to experimentally determine the threshold values th<sub>f</sub> and th<sub>m</sub> by plotting their values for DAVIS-17 validation sequences and examining the results.
The values chosen were th<sub>f</sub> = 4 and th<sub>m</sub> = 1 which results in similar ranges for IV<sub>f</sub> and IV<sub>m</sub>. 

<br/>

# Adaptive Save Algorithm
A single object video sequence with little or no motion does not require a high save-to-memory rate since little changes from the first to the last frame. Whereas multi-object sequences or videos with lots of rapid movement require a higher save rate to capture the differences in objects at critical points through time.<br/>

Analysis of different types of motion in various video sequences from the DAVIS-17 dataset enables a simple set of rules to be established to determine when to save the current frame to memory. Note: these are very experimental and can be adjusted to suit the application.<br/>

1.	The mask variation value (IV<sub>m</sub>) is greater than 0.3, or if it is above  0.25 and the image variation (IV<sub>f</sub>) is also higher than 0.25
•	
2.	IV<sub>f</sub> is greater than 0.5 and  IV<sub>m</sub> is less than 0.1, or if IV<sub>f</sub> goes above 0.6 and IV<sub>m</sub> is larger than 0.15
•	
3.	If there are more than three objects and IV<sub>m</sub>  is greater than 0.1
