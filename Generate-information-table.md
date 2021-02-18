The easiest way is to use imageJ:

1. Set measurments  
   Analyze -> Set Measurements -> Bounding rectangle
2. Make selection and measure (obtain the location of top left corner and the size)  
3. Copy location info to the **location section** of `extractPicture_PositionsAndInfo.tsv`
4. Assign sample information to each location in the **sample info section** of `extractPicture_PositionsAndInfo.tsv`

If polygon selection is needed, please record macros while making the polygon selection:  
Plugins -> Macros -> Record  
Then copy the recorded macro string to the **location section** of `extractPicture_PositionsAndInfo.tsv`
