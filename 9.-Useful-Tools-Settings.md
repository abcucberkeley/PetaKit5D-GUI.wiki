# 1. Crop Tab

   ![alt_text](images/Useful_Tools_Settings/image1.png "image_tooltip")

   1. Refer to section 2A in the General section for instructions on Adding Paths
   2. Refer to section 2C in the General section for instructions on Channel Patterns
   3. *Crop Type explanation needed
   4. The crop’s 3D Bounding Box can be set by entering the desired values into the spinboxes
   5. *lastStart explanation needed
   6. Add Padding will pad the region outside the bbox if it is checked
   7. Parse Cluster will attempt to submit cluster jobs if a scheduler is available
   8. CPUs per task sets the desired number of cores to use for a cluster job
   9. Use Master Compute Node will also use your current node to process cluster jobs if it is checked
   10. Job Log Dir will set the directory where you would like your job logs to output to (This can usually just be left as is)
   11. Uuid is the unique identifier for jobs when saving the log files. It is fine to leave this blank
   12. Save as 16 Bit will output data as 16 bit if checked

# 2. FFT Analysis

   ![alt_text](images/Useful_Tools_Settings/image2.png "image_tooltip")

   1. Refer to section 2A in the General section for instructions on Adding Paths
   2. Overwrite will overwrite the current output data if it is checked
   3. xy Pixel Size is the pixel size in the x and y axes in Microns
   4. Actual Pixel size in Z is the actual pixel size in the z axis
   5. *Spin boxes explanation needed
   6. Save 3D Stack will save the output as a 3D stack if checked

# 3. FSC Analysis

   ![alt_text](images/Useful_Tools_Settings/image3.png "image_tooltip")

   1. Refer to section 2A in the General section for instructions on Adding Paths
   2. Refer to section 2C in the General section for instructions on Channel Patterns
   3. Channels should map to your channel patterns
   4. xy Pixel Size is the pixel size in the x and y axes in Microns
   5. Actual Pixel size in Z is the actual pixel size in the z axis
   6. *dr explanation needed
   7. *dtheta explanation needed
   8. *resThresh, resThreshMethod, and resAxis explanation needed
   9. *Spin boxes explanation needed
   10. The 3D Bounding Box can be set by entering the desired values into the spinboxes
   11. Suffix will set the suffix of the output filename
   12. iterInterval is the interaction interval for the FSC resolution plot
   13. Master Compute will also use your current node to process cluster jobs if it is checked
# 4. MIP Generator

   ![alt_text](images/Useful_Tools_Settings/image4.png "image_tooltip")

   1. Refer to section 2A in the General section for instructions on Adding Paths
   2. Refer to section 2C in the General section for instructions on Channel Patterns
   3. Axis will determine the axis from which to generate the MIP (If multiple are selected then the last axis will be used)
   4. zarrFile should be checked if your input data is in the Zarr format
   5. largeZarr should be checked if your input data is large scale Zarr data
   6. Parse Cluster will attempt to submit cluster jobs if a scheduler is available
   7. CPUs per task sets the desired number of cores to use for a cluster job
   8. Use Master Compute Node will also use your current node to process cluster jobs if it is checked
   9. Job Log Dir will set the directory where you would like your job logs to output to (This can usually just be left as is)
   10. Uuid is the unique identifier for jobs when saving the log files. It is fine to leave this blank
   11. Save as 16 Bit will output data as 16 bit if checked

# 5. Parallel Rsync (Linux/Mac only)

   ![alt_text](images/Useful_Tools_Settings/image5.png "image_tooltip")

   1. Source Folder is the source folder that will be synced from
   2. Destination Folder is the destination folder that files will be copied to from your Source Folder
   3. CPUs Per Task sets the desired number of cores to use for a cluster job
   4. Max Number of Streams will set the maximum number of files that can be transferred at a time

# 6. PSF Detection/Analysis

   ![alt_text](images/Useful_Tools_Settings/image6.png "image_tooltip")

   1. Mode will decide whether you want to do Analysis only or both Detection and Analysis
   2. Refer to section 2A in the General section for instructions on Adding Paths
   3. Refer to section 2C in the General section for instructions on Channel Patterns
   4. Channels should map to your channel patterns
   5. xy Pixel Size is the pixel size in the x and y axes in Microns
   6. Step Size is the actual pixel size in the z axis
   7. Skew Angle is the skew angle of the stage
   8. A deskew will be performed on your input data if the Deskew box is checked
   9. Flip Z Stack will flip the stack in Z if checked
   10. Check Objective Scan if your data is already deskewed
   11. *Z Stage Scan explanation needed
   12. Save as 16 Bit will output data as 16 bit if checked
   13. *RWFn explanation needed
   14. Source String will set a source description for the plots
   15. *Bg Factor explanation needed
   16. Master Compute will also use your current node to process cluster jobs if it is checked
   17. Crop size will set the crop size for the psf
   18. *distThresh explanation needed

# 7. Resample

   ![alt_text](images/Useful_Tools_Settings/image7.png "image_tooltip")

   1. Refer to section 2A in the General section for instructions on Adding Paths
   2. Result Path is the full path to the output folder
   3. Resample Factor determines the size to resample the image to
   4. *Interp Method explanation needed
   5. Save as 16 Bit will output data as 16 bit if checked
   6. Input is Zarr should be checked if your input data is in the Zarr format
   7. Save as Zarr will save your output as Zarr files
   8. Parse Cluster will attempt to submit cluster jobs if a scheduler is available
   9. Master Compute will also use your current node to process cluster jobs if it is checked
   10. CPUs per task sets the desired number of cores to use for a cluster job
   11. Uuid is the unique identifier for jobs when saving the log files. It is fine to leave this blank
   12. Job Log Dir will set the directory where you would like your job logs to output to (This can usually just be left as is)

# 8. Tiff/Zarr Converter

   ![alt_text](images/Useful_Tools_Settings/image8.png "image_tooltip")

   1. Mode will set whether you want to Convert Tiff files to Zarr files or Zarr files to Tiff files
   2. Refer to section 2A in the General section for instructions on Adding Paths
   3. Refer to section 2C in the General section for instructions on Channel Patterns
   4. Block Size will determine the chunk size of the output zarr files
   5. *Partial File explanation needed
   6. Parse Cluster will attempt to submit cluster jobs if a scheduler is available
   7. CPUs Per Task sets the desired number of cores to use for a cluster job
   8. Use Master Compute Node will also use your current node to process cluster jobs if it is checked
   9. Uuid is the unique identifier for jobs when saving the log files. It is fine to leave this blank
   10. Max Trial Num is the max amount of retries the system will do if something fails when using parse cluster
   11. Unit Wait Time will specify how long the system will wait to see if computing is finished if a failure occurs.