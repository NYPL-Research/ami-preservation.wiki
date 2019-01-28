# Audio
# Video

## DVD Workflow

### Step 1: Make an ISO

# Post Digitization

## Metadata

### Import MediaInfo Metadata into Filemaker

Open the FilemakerPro 15 database:

  * Click the `Layout` dropdown menu at the top left and select `tbl_techinfo`

  * From the taskbar at top of the screen, go to **File > Import Records > File...**
  
  * A window will open, find the file path of the extractedMediaInfo.csv that you just created and click **Open**

  * The `Import File Mapping` menu will appear. To properly import select:

    * `Don't Import First Record...`

    * `Arrange by` dropdown > `Matching Names`

  * Click  **Import**

  * The `New Import Options` menu opens, then select `perform auto-enter…`

  * Click  **Import**.

A menu will appear that says the records are imported, click **Okay**. This will give you the data set of all the files that you just imported. (Note: you will still be in the `tbl_techinfo` layout.)

  * In the first column to the left titled `inhouse_bag_batch_id`, copy and paste the _workorderID_ into the first empty field.

  * While the cursor is still in that field, click `Command +` (Mac) or `Control +` (Windows) which autofills the ID into the remaining fields in that column for all the records that were just imported.

  * The window `Replace Field Contents` appears, click **Replace**.

Notes: The _workorderID_ you add to the `inhouse_bag_batch_id` column in the `tbl_techinfo` layout must match the _workorderID_ in the `Master::production data entry` layout (to find this layout, go to top left `Layout` dropdown menu).

  * For example: the `asset.referenceFilename` column that contains the _workorderID_ in the `tbl_techinfo` layout must be identical to `asset.referenceFilename` column in the `Master::production data entry` layout.

  * Make sure to include the `_pm` and remove the `_ffv1` from the filename!

In the `Master::production data entry` layout, the appropriate file extension (i.e., the `asset.fileExt` column) must be preselected for the fields to populate appropriately.

  * To confirm everything entered correctly and sycned, sceroll right to ensure that all of the columns with `technical` information (i.e., `technical.durationHuman`, etc.) see if the correct fields are populated
