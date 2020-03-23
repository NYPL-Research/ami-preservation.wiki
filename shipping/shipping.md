# AMI Pre-digitization inventory, shipping, & logistics
## Creation of Metadata Inventory & Shipping Documents

* SFP sends CMS export to PAMI

### Creation of Vendor Project Worksheet:
* MPC / MPA creates a copy of the Vendor Project Worksheet Template: [20##_###_keyword_###_metadataInventory_DATE - TEMPLATE](https://docs.google.com/spreadsheets/d/1IaWGYeKfHa6YcWiHXGkfQ1wMFL8oqu6SmpeKbPMjZV4/edit?usp=sharing), and renames the copy to match the Statement Of Work ID for the current project. This worksheet comprises the master from which to seek quotes, make adjustments, and finally check-out/in boxes of media for the project.
* MPC / MPA opens the newly created & renamed project worksheet and imports the contents of the CMS batch export into the 'metadataInventory' tab of the project worksheet, ensuring that the data is entered into the correct columns (matches the CMS export).

## CMS export spreadsheet editing
Batch spreadsheets exported from CMS often contain characters and values which are incorrect, inconsistent data, or formatted in such a way that the value will cause an error in our vendors' import systems and/or the resulting JSON metadata files generated during the digitization workflow. Even after copying/importing the data into a Google Sheet, these values and characters must be manually removed / updated before the spreadsheet (the "...metadataInventory.xlsx" sheet) is sent to vendors for either preliminary quotes or database import.
### Search for the described content and make edits as instructed:
* **Face**: mainly applies to audio; delete contents for other media types (optical video that has faces will just need to be fixed by vendors; this will be rare)
* **Diameter**: delete any ```0``` values (```0``` is not a valid diameter)
* **Stock length (minutes)**: delete all column contents (values are inconsistent - some say “10min” “10” “10 minutes” “10:00:00” etc. and would mess up the vendor’s import)
* **Metadata version**: add current version (per May 2017 = 2.0.0)
* **Media Type**: Use the Filter function to identify and narrow down format types, and update values to match required JSON schema values for 'source.object.type':(Example: ```video cassette``` becomes ```video cassette analog``` or ```video cassette digital``` depending on what format the video is). Use Filter to double-check once your are done that all values in that column adhere to the schema.
* **Make sure ```U-matic``` is spelled with LOWERCASE “m”**
* **Find & Replacements**:
Using Find/Replace (with the "search using regular expressions" option turned ON, and "this sheet" selected for the sheet you're working on), review the specific ranges mentioned below and find/replace as described:
*  Find & delete the following characters in the vendor's DNC reports & HDmanifests
  * new line: ```\n```
  * vertical tab: ```\v```
  * tab: ```\t```
  * carriage return: ```\r```
  * new line [similar to carriage return but they both appeared separately]: \n
  * Select whole sheet: Find & replace ```“``` in Box ID with two single-quotes placed side by side, without spaces (Example: ```Audio Reel 10"``` becomes ```Audio Reel 10''```
  * Select whole sheet: Find & replace all ```\``` with ```-```
  * Semicolon: ```;``` becomes ``` - ``` (space dash space)
* Double check to make sure you replaced all values as needed (sometimes the first one you find is skipped...)

## Arrangements and coordination with shipping companies

### Media Inventory & Physical Preparation
* Box Check-Out:
  * The template for the box check-out sheet is included in the Vendor Project Worksheet template. When you import the CMS batch export data, the 'box-barcode-list' tab in that sheet should be autopopulated using the values from the 'metadataInventory' tab. Do not alter the locked sheets.
  * the 'box-check-out' and 'box-check-in' tabs are pre-filled with formulas that should pull the box barcodes from the autopopulated list. The check-out/in sheets may need to have rows added to them in order to accommodate the actual number of boxes that exist in the project. To do this, 'add rows' and drag drag formulas in columns A & B down to the last row, so that all formulas are working properly for all rows. Test by entering in valid and invalid barcodes into the column.
  * Boxes are pulled by SFP team & PAMI staff by staging boxes on carts to prepare for movement.
  * Once a cart is full and ready to move, PAMI Media Preservation Coordinator or Assistant scans box barcodes into the prepared Box Check-Out sheet - before they are moved to LSC room 306. The check-out sheet confirms that the scanned barcode matches the list of barcodes that is expected from the finalized Metadata Inventory in the Vendor Project Worksheet. If any discrepancies occur, box barcodes must be checked against the metadataInventory spreadsheet tab.
* Boxes on carts are brought to LSC room 306 and palletized; wrapp 2 with plastic if possible to give shippers a head start;
* IF SHIPPING TO MULTIPLE VENDORS: Print paper signs with the destination city tape to top of each pallet to distinguish multiple shipments to different vendors.


### Troubleshooting the Box Check-Out/In sheets
* Column B ("Inventory Box Barcodes Confirmation") value defaults to the value "CHECK BARCODE". Therefor, if you scan a box and the barcode is not on the expected barcode list, Column B will remain colored red with the CHECK BARCODE value, instructing you to double-check the barcode.
* If Column B turns orange, it means that you have already scanned that box barcode, or there is a duplicated barcode, and you must double check this box.
* If Column B simply returns the same barcode number you just scanned, then all is well. Proceed with barcode-scanning.

## Pre-Shipping Administrative Duties
* PAMI Manager creates an estimate of the number of items the budget will cover.
* Preliminary batch is generated by Preservation and Collections Processing Manager.
  * Preliminary batch data is provided to vendors to gauge cost estimate.
* Vendor provides preliminary quote.
* Preliminary quote is compared to budget and adjustments are made to the batch as needed to accommodate budget constraints.

## Batching & Creation of Digitization Project SOW
* Batch is created / finalized
* Metadata inventory sheet undergoes data cleanup
* MPC/MPA creates box checkout list, generates box count and pallet count estimate
* MPC/MPA drafts tentative schedule for box migration and shipping dates
* MPC/MPA reviews loading dock / shipping calendar to ensure no conflicts, creates tentative calendar appointments for potential shipping dates
  * Note: Thursdays are generally off-limits at LSC
* MPC/MPA inquires with shipping vendors and provides the following information:
  * Pickup and drop-off locations
  * Pallet count & instructions
  * Loading dock info / requirements
  * Recipient loading dock info / requirements
  * Receive quotes & select shipper
* Creation of Shipping SOW
    1. Draft a final Shipment SOW (convert any quotes into PDF format)
* Contact Procurement (2020 contacts: Joel Schlissler & Carey Weiler)
MPC/MPA emails procurement staff, describing the proposed timeline, shipper info, and attaching shipment documentation:
  * Pdf: shipping vendor inquiry email
  * Pdf: shipping vendor quote
  * Pdf: finalized agreement email (statement of work)

* Procurement form is completed by MPC
* Requisition is entered into workday by MPC
* MPC/MPA confirms shipper arrival times week-of for pickup and drop-off
* MPC/MPA confirms that invoices have been paid following completion of shipment

### Considerations:
* A4 & Clancy have off-site storage for layovers
* Balance LSC storage capacities with incoming and outgoing timelines for all projects

### Truck and Dock Requirements:
* Truck must be climate controlled
* Pallets must not be stacked or dismantled; pallets must be wrapped by shipper
* Delivery must take place MON-WED or FRI, between 8am-5pm (deliveries not accepted SAT/SUN or any day after 5pm)
* "Straight truck" required, no more than 27" off ground (dock ceiling is short)
* Lift gate required, ideally ~94" x 70" ("tractor trailer" or “gesticulating” lift gates are preferred to accommodate the incline of the dock floor.
* Dock is 29" high from the ground, and only 19.5 ft long; outside of loading dock is a steep incline - short truck required.

## Shipping
* Shippers arrive & pick up media
* Shippers and digitization vendors sign-off on shipping document once shipping / receiving is complete, document is emailed to MPC/MPA as a pdf attachment.

## Return Shipment Procedures
* MPC/MPA contacts digitization vendor to confirm new shipping dates and pallet count.
* (follow above workflow for shipping procedures)

## General Shipping Info
(tbd)
