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

* Contact procurement about shipping arrangement and coordination
* Request a quote with destination, number of pallets, and preferred dates along with loading dock info from 2-3 shipping vendors (minimum two quotes) 
* Shipping vendor provides feedback along with quote 
* Review budget to see what the available funding will cover 
* Create new email for selected shipper including info about the shipment and their quote for procurement purposes 
* Follow up with procurement request 
* Submit requisition to purchasing 

* Metadata inventory is sent to vendors so they can import into their system (can also happen earlier)
* Shipment doc is created for day-of-shipment (signed upon delivery & receipt of shipment)
* Creative tentative appointment for shipping date 
* Obtain Property Pass
* Provide security with Property Pass; arrange for loading dock assistance for estimated time of delivery.

## Shipping

* Shippers arrive & pick up media
* Monitor shipping and receiving of materials 
* Sign-off on shipment once shipping/ receiving is complete 

## Return Shipment Procedures
Arrange for return of media…(insert workflow items here)

## General Shipping Info

USArt (most common shipper)
Contact: Nicole Sclair (NSclair@usart.com)
Send her # of boxes, size of boxes, origin & destination addresses, declared value for insurance (if desired).
Shipment dates depend on their shipping schedules - pickup could be anywhere from next day to a week or two after booking.
Most shipments are shared, meaning they might not be delivered immediately after pickup.
They also offer exclusive use truck, which offers more flexibility in terms of timing, but is much more expensive. This is required for very large shipments.


Initially, we often declared an excess value for insurance purposes - this value was left up to the curators and was generally based on a per-item cost.  At some point, we determined that these shipments would be covered under NYPL’s insurance policy, which covers up to $240k (need to double-check this number), so we stopped declaring a value for most shipments.


Media Preserve
Contact: Michael (Mike) Lotes or Randy Szelc  
Let the shipper know to use Dock 113 when they arrive at Media Preserve / Preservation Technologies.

Shipper Contact Information

Atelier 4 Inc
35-00 47th Avenue
Long Island City, NY 11101-2434
tel 718.433.3500 fax. 718.433.3510
Contacts: Mark Mann, Sales Associate
Jennifer Pijuan, Local Dispatch
