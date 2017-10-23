# AMI Pre-digitization inventory, shipping, & logistics
Updated: March 22, 2017
## Collection Pre-Shipment & Shipment
* Historic data (give dates)
* total quantity of items
* average items per shipment
* total number of containers
* average containers per shipment
* total shipping costs
* average shipping cost per shipment (one-way)

## Creation of Metadata Inventory & Shipping Documents

* Rick sends Rebecca CMS export; Rebecca duplicates it and creates a metadata inventory. 

### MPA makes adjustments to the following data in Rick's CMS export:
* **Face**: only for audio; delete contents for other formats / media types (optical video that has faces will just need to be fixed by vendors; this will probably be rare)
* **Diameter**: delete any ```0``` values (```0``` is not a diameter)
* **Stock length (minutes)**: delete all column contents (values are inconsistent - some say “10min” “10” “10 minutes” “10:00:00” etc. and would mess up the vendor’s import)
* **Stock Manufacturer**: Create a ```Stock Product ID``` column and split out contents of Manufacturer & product code
* **Metadata version**: add current version (per May 2017 = 2.0.0)
* **Media Type**: Change all contents to match required JSON schema values for 'source.object.type':(i.e. ```video cassette``` becomes ```video cassette analog``` or ```video cassette digital``` depending on what format the video is).
* **Make sure ```U-matic``` is spelled with LOWERCASE “m”**
* **Find & Replacements**:
  * (Do first) **Archival Box ID** column: Find & replace ```“``` in Box ID with ```inch```
  * (Do second) **Select whole sheet**: Find & replace all ```\``` with ```\\```
  * (Do last) **Select whole sheet**: Find & replace double-quotes:```“``` with escape+double-quotes: ```\“```

## Arrangements and coordination with shipping companies

### Media Inventory & Physical Preparation
* Boxes get pulled by Rick’s team; Rick’s team does inventory.
* Boxes get moved into LSC Rm. 306 / Cage
* Boxes get checked against CMS export to make sure everything is there; items may need to be checked as well if any discrepancies occur (print CMS export box list and check off manually)
  * create 'box list' sheet in 'vendorInventory' worksheet for your shipment (the one that was just cleaned): **Make pivot table of Box IDs & Box barcodes**
  * create 'box-check' sheet and copy formulas from template document to create scannable "disappearing" list
(Manual check off)
* If media is not yet boxed, each item barcode is scanned to check against metadata export using inventory document with built in formula (the “checker” sheet)
* [LINK TO SHIPPING INVENTORY TEMPLATE]

* Boxes get palletized (usually prepare only 2 pallets, unless shipper requests more prepared) and wrapped with plastic; paper signs printed and placed on each pallet to distinguish multiple shipments to different vendors.

## Pre-Shipping Administrative Duties

* Metadata inventory is sent to vendors so they can import into their system (can also happen earlier)
* Shipment doc is created for day-of-shipment (signed upon delivery & receipt of shipment)
* Obtain Property Pass
* Shippers arrive & pick up media
* Provide security with Property Pass; arrange for loading dock assistance for estimated time of delivery.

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
