# ChatVChat_Aggrecan

* **Developed by:** Héloïse & Thomas
* **Developed for:** Léa
* **Team:** Di Nardo
* **Date:** August 2025
* **Software:** Jupyter Notebook (for analysis) and Napari (for visualization)


### Images description

3D stacks acquired on Zeiss LSM 980 confocal microscope:
  - Objective: 25x
  - File format: .czi
  - Voxel size: 0.1129 µm (XY), 1.00 µm (Z)

3 channels:
  1. Aggrecan extracellular matrix protein - Alexa Fluo 561
  2. ChAT/VChAT motor neurons - Alexa Fluor 488
  3. Nuclei - DAPI (not used)

### Notebook description

1.  Detect motor neurons in 3D using the 2D-stitched version of Cellpose
2.  Exclude cells that touch the XY image borders, appear in fewer than 4 z-slices, and fall outside the defined volume range
3.  For each cell, compute the following spatial compartments, with erosion and dilation distances defined by the user:
    - Inner cell: eroded cell
    - Inner shell: cell - eroded cell
    - Outer shell: dilated cell - cell
    - Entire shell: dilated cell - eroded cell
4.  For each cell, measure the volume of each compartment and the background-corrected mean Aggrecan intensity within each compartment
5.  Aggrecan background intensity is estimated on each z-slice by applying a Gaussian filter + Li thresholding, and measuring the mean intensity within the inverted mask (background region)

### Usage instructions

1. Log in to the WS2 workstation in the ORION image analysis room
2. Open the Command Prompt
3. Activate the Conda environment by running:
```
conda activate chatvchat_aggrecan
```
5. Launch Jupyter Notebook by running:
```
jupyter notebook
```
6. In your web browser, navigate to and open the `ChatVChat_Aggrecan.ipynb` notebook
7. Enter the required parameters in the designated cell
8. Run all cells to perform the data analysis
9. Run the visualization cells to review the results in Napari

### Dependencies

* Conda environment **chatvchat_aggrecan**
* Cellpose fine-tuned model `cyto3_chatVchat_17-07-25` 

Both the **chatvchat_aggrecan** environment and the `cyto3_chatVchat_17-07-25` model are installed on the WS2 workstation in the ORION image analysis room.

To install the environment on another computer, use the `environment.yml` file provided in the repository. If you experience issues installing Cellpose v3.1.1 (preferably the GPU-enabled version), please follow the official installation instructions here: https://github.com/MouseLand/cellpose

The dataset used for Cellpose model fine-tuning is stored in the ORION storage space on the **ISIS_PROD_NAS** server.

### Version history

Version 1 released on August 4, 2025.

