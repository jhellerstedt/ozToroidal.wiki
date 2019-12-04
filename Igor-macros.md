# Igor tl;dr

Install [Igor 6.3](https://www.wavemetrics.com/software/igor-pro-637-installer), but not any newer!

Download Anton's macros, copy into the following Igor-install specific folder:

~/Documents/WaveMetrics/Igor Pro 6 User Files/ User Procedures/AntonsIgorProcs

Open Igor

Open File> Procedure:
   * AntonsIgorProcs > ARUPS-MAIN.ipf
   * press "compile"

Igor data browser:
   * The red arrow indicates Igor's current working directory.

Then you can open the following macros:

# ARPES panel
![Igor ARPES panel screenshot](https://github.com/jhellerstedt/ozToroidal/blob/master/Igor_screenshots/ARPES%20panel.png)

The main panel.

   * Load ARPES... 
     * Loads the raw data into Igor's current working directory
     * This can take some time.

   * Display Header
     * Displays the header from the loaded data file: does not work correctly.

   * DataBlock (DB) Slicing
      * Dim: dimensions of the cube
           * 0 is "front to back"
           * 1 is "left-right"
           * 2 is "top to bottom": how to get k_x: k_y map (Az scan)
   * Index: select a cut along the selected dimension

   * Integrate Theta: how to get XPS data

   * Offset DB Theta: default theta beginning is -90 (deg)

   * Offset Graph Polar Angle: global theta offset for the whole wave


    * Fix Single Step in DB
      * display single cut, select bad index with cursor, click "Fix Single Step in DB"

    * General Procedures

# EDC Panel
![Igor EDC panel screenshot](https://github.com/jhellerstedt/ozToroidal/blob/master/Igor_screenshots/EDC%20panel.png)

EDC and XPS Core levels.

* Energy Window Summation
  * Sum Mode
    * Window % (better)
    * Channels (more difficult)

* Energy Window Calibration
   * E win Calibration:
   * Internal (leave it here)

* EDC Processing
   * Make k parallel plot
     * k increments: 2000 (always)

* Convert to BE
  * Convert kinetic to binding energy
  * Enter the value of the Fermi level kinetic energy (eV)

# AzScan Panel
![Igor Az scan panel screenshot](https://github.com/jhellerstedt/ozToroidal/blob/master/Igor_screenshots/Az%20Scan%20panel.png)

* Az Scan Data Extraction:
  * Get AzScan Data:
    * Generates a azimuth vs. polar angle slide for the selected kinetic energy
      * Energy (eV): enter the kinetic energy of interest
      * Width (eV): bin data in this interval
  * Mode:
     * Abs KE: absolute

* Az Scan Processing:
   * Create K Plot: makes the k_x k_y plot
   * Dropdown to select:
     * positive (named FPlot_3: Fermi plot)
     * negative (named FPlot_2)
     * both sets of polar angles (named Fplot_1)
   * Symmetrise? : mirrors either the selected positive or negative to create a complete radius

   * Plot Increments: 
     * (2000 recommended) number of pixels in the k_parallel slice
     * set to 1000 or less, for generating a "Volume K" datablock
   * Kinetic Energy:
     * (auto-populated) the selected energy from the Az Scan Data Extraction
   * Start Azimuth: lower (y-axis) bound of the selected Azimuth scan
   * End Azimuth: upper (y-axis) bound of the selected Azimuth scan

   * kmax: plot up to a certain number of inverse Angstroms (size of the k-radius)
     * depends on the photon energy: (start with 3 for 20 eV lamp; 5.5 for 83 - 150 eV synchrotron light)
   * PlotRotation(deg): rotation offset of the data before assigning the k_zero
     * This is used to make the k_x k_y assignment consistent with the high symmetry directions of the sample (e.g., the axes from LEED measurements)
   * Deg/Phi Az Corr: warps the data in an odd way (if the plane of the sample was wrong)

   * Generate Volume K: populates all energies, creates its own k-vector limits (e.g., k_x and k_y axes sizes)
     * resulting window has scrollbar to view all the energies within the block

   * Show EDC cut
     * mode:
       * Horizontal
       * Vertical
       * Cursor-cursor

# CIS Panel
![Igor CIS Panel screenshot](https://github.com/jhellerstedt/ozToroidal/blob/master/Igor_screenshots/CIS%20panel.png)