## Blue Raster Approach for Carbon Stock Loss (Primary Forests)

![](https://media.licdn.com/media/p/2/005/05b/35c/07740d2.png)


Last updated: 1/06/2015
____________________________________________________________________________________________________________________

* In order to generate results for both Intact and Degraded Primary Forest types, create a mosaic of the Primary Forest layer and run the Zonal Statistics as Table GP tool twice (once for each layer masked out)

* Create Mosaic

 * In the geodatabase where the mosaic will be, right click and select New-->Mosaic Dataset
 * Provide a name and set the coordinate system to Eckert IV
 * Once the mosaic is built, right click the new mosaic and select "Add Rasters"
   * Change the Input Data to "Dataset"
    * Change the Raster Pyramid Option for "Minimum Rows or Columns" to 500
 * Once the process is complete, open the mosaic Attribute Table
   * Click the **Raster** button in the table
     * Right Click-->Insert Function-->Mask Function
       * Set the Included Ranges band_1 minimum to 2 and the maximum to 3