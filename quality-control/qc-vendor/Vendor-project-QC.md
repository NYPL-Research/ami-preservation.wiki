# Overview of QC for vendor assets

## Introduction

Quality control (QC) is conducted in accordance with best practices to ensure that deliverables generated for preservation and access meet our technical specifications, metadata requirements, and adhere to best practices for handling and digitization of NYPL’s audiovisual collections.



Our QC workflow is currently comprised of the following processes:

  * Fixity check: custom scripts that incorporate Bagit.py
  * JSON validation using ajv
  * MediaConch specification conformance check
  * Manual bag, content, & metadata inspection


Our QC workflows vary slightly between Vendor and In-House deliverables, so the following handbook is divided to reflect that. The following sections will provide step-by-step instructions for carrying out our QC processes.

## Vendor Deliverables

For Vendor deliverables, QC is performed directly on hard-drives (with the exception of audio deliverables that can be migrated to our server and made accessible to the audio engineers).

### Mounting Drives Read-Only
The most important thing about doing QC.

  * Open Terminal
  * Open Disk Utility
  * Plug in/turn on hard drive
  * Unmount using Disk Utility (or using Terminal command ‘umount’)
  * Make note of diskID:
    * In Disk utility, click “info” or select the drive on the list and type ‘command+i’
      * or use Terminal command ‘list’
  * In Terminal, type the following, where “diskID” = the diskID you just found (i.e. disk1s2):
    * Diskutil mount readOnly diskID
  * Your disk should be mounted read-only now

### JSON Validation

  - Run the following command(s) in Terminal to check if JSON is valid against schema
    - ```cd path/to/ami-metadata```
    - ```ajv validate -s path/to/versions/#.#/schema/digitized.json -r "versions/#.#/schema/*.json" -d "dir_of_bags/*/data/*/*.json"```
    - Select entire output of validation and export as DRIVEID_jsonvalidationlog.txt into log folder
    - ```grep -o -c -i -h -r invalid  path/to/ICC/Logs/Project/DRIVEID_jsonvalidationlog.txt```

  - **JSON invalid?:**
    - Run validation on individual failed files to retrieve specific errors and create a list to send failure report to vendor.  
        - To check for further errors, you must copy the file, fix the first error on the copy version, and validate the copy to see if more errors pop up - the validator will fail a file at the first error it encounters and stop there.

### Media specification validation (MediaConch)

  - **Option A (Mac only):** Use Mediaconch CLI to ensure that files meet NYPL specifications
    - Check that Mediaconch CLI is installed. If it is not, install it.
    - If you’ve cloned the ami-tools Github repo, you can find all of NYPL’s Mediaconch Policies within the ami-files directory. Otherwise, they can be found on ICC.
    - Basic terminology is to use the “find” command to locate the type of file you’ll be cross-checking against the policy (.mkv, .wav, etc.), and then applying the relevant MediaConch policy. Open Terminal to run the following commands for the specific media type & file roles you are inspecting
    - The CLI report is output as a .csv file. Move this file into the log folder for the batch your are reviewing.

| Media Type | File Role | Commands|
|:-----------|:----------|:--------|
|Video       |PM         | <ul> <li> ```cd /Volume/DRIVEID/``` </ul> </li> <ul> <li>```find ./ -name "*.mkv" -exec mediaconch -p path/to/video_PM_policy.xml "{}" \; > /path/to/destination/DRIVEID_Medicaconch_PMs.csv```</ul> </li>|
|Video       |SC         |<ul> <li> ```cd /Volume/DRIVEID/``` </ul> </li> <ul> <li> ```find ./ -name "*.mp4" -exec mediaconch -p path/to/video_SC_policy.xml "{}" \; > DRIVEID_Medicaconch_SCs.csv```</ul> </li>|
|Audio       |PM         |<ul> <li> ```cd /Volume/DRIVEID/``` </ul> </li> <ul> <li> ```find ./ -name "*_pm.wav" -exec mediaconch -p path/to/audio_PM_policy.xml "{}" \; > DRIVEID_Medicaconch_PMs.csv``` </ul> </li>|
|Audio       |EM         |<ul> <li> ```cd /Volume/DRIVEID/``` </ul> </li> <ul> <li> ```find ./ -name "*_em.wav" -exec mediaconch -p path/to/audio_EM_policy.xml "{}" \; > DRIVEID_Medicaconch_EMs.csv``` </ul> </li>|

  - **Option B:** Use MediaConch GUI to check a selection of Preservation Master files, or a single file, against the NYPL PAMI Preservation Master policy.Under “Check Files”:
    - Select the NYPL Policy from the drop down list for the appropriate media type you are inspecting (analog / digital, audio / video)
    - Select Display MediaConch HTML
    - Choose Files: Select multiple PMs all at once &gt; done
    - Click “Check Files” on the ‘Checker’ interface
    - Adjust the number of items viewed in the list to 100 (upper left hand corner of results)

#### MediaConch Failures Procedure

  - CLI: _TBD_
    - Review the JSON metadata for the files to see if there are attributes of the file or source object that would require you to use a different policy for those specific Preservation Master files.
    - If there definitely is something wrong with the file, if it is critical and appears systematic, notify vendor immediately to prevent creation of more bad files. If it seems like a one-off, make note of it in the log and save for the full QC report on the entire shipment/invoice.

  - GUI:
    - Under “Results”, VIEW the report by clicking the ```[[SYMBOL GOES HERE]]``` symbol in the column under “Policy”. You can display the report in different formats using the “Display” drop down menu provided in the viewing window. MediaConch Text / HTML are easiest on the eyes.

**MEDIACONCH SCREENSHOT GOES HERE**

*Media Conch GUI, with PAMI Policy & “Download policy report” bubble showing.*


  - *Note on MediaConch limitations & Interlacing* MediaInfo does not always adequately report all characteristics of a file (or may report them incorrectly). If a file fails, review the report to see why it failed. Investigate and determine whether there is actually something wrong with the file, or just a flaw / glitch with the software / policy.
  - For more accurate confirmation of interlacing / Scan Type, use Ffmpeg - run the following command, which checks the field dominance of the first 1000 frames of video: ```ffmpeg -filter:v idet -frames:v 1000 -an -f rawvideo -y /dev/null -ipath/to/file.mov```

### Generating a QC list

  - ```Cd /path/to/Audio``` or Video directory
  - ```ls Audio/Video &gt; path/to/log/folder/batchID_assetlist.csv```
  - [Import csv into google sheets qc log created from template:]
    - The QC template has built-in formulas in the “list” tab.
        - Navigate to the “asset list” .csv file for the drive you are QCing.
        - Navigate to the “list” tab in your QC log
        - **Select the proper cell for either Audio or Video media that you are importing data for (i.e. if you’re importing an AUDIO asset list, select the audio cell as instructed in the log).** _The two cell have different formulas applied for the different quotas we are meeting for audio vs. video data (5% audio vs. 10% video)_
        - Once you’ve selected the cell, import _assetlist.csv_ into A1 of the “list” tab of the existing Google Sheets QC log (File>Import>Upload a file)  
            - Select **“Replace contents starting with selected cell”** and **“comma separated”** when the dialog window appears (because you are importing a .csv)
        - The line items will then be imported into the sheet, and the column next to it will generate a filtered list. This is your spot checking list.  
        - Copy/Paste Special>”Paste values only” the list of filtered Primary IDs into the “QClog” tab, in the Primary ID column. Do this for one media type at a time. (i.e. if there are both audio and video assets on a single drive, first copy the audio items list, then copy the video items list below it.
    - Proceed with spot checking.

### Content Inspection

#### General Overview

  - Content inspection can be completed either on ICC or on the drive.  
    - **On ICC:** _make sure your machine is not going to create DS_Store files or Thumbs.db files inside bags._  
      - Locate the directory that contains batch to QC in the 3_Ready_To_QC folder, if assigned by MPA.
      - Follow the below instructions (skip “Mount Read Only” section)

      - **On Hard Drive:** _Mount Drive Read Only_ before opening any directories, and follow the below instructions

  - Software requirements:
    - Text editor (Atom, Text Edit, Notepad all equally fine)
    - VLC

#### Mount Read Only
  - Open Terminal
  - Open Disk Utility
  - Plug in/turn on hard drive
  - Unmount using Disk Utility (or using Terminal command ‘```umount```’)
  - Make note of diskID:
    - In Disk utility, click “info” or select the drive on the list and type ‘command+i’
      - or using Terminal command ‘list’

  - In Terminal, type, where “diskID” = the diskID you just found (i.e. disk1s2):
    - ```Diskutil mount readOnly diskID```

  - Your disk should be mounted read-only now

#### Locate & Open QC log

**Each QC log should be easily found linked in Google Drive as an** _attachment in the Trello Card for the batch you are inspecting._ **If not, check with MPA.** _Tip: you can search for the drive ID / work order ID in the Trello search box._

      - Use the list of files that appears in the Google Sheet QC log (in the QClog tab) as your list of files to check.
        -  Drop down menus are available for noting specific identifiable errors, and there is a free-text field for general notes.

#### Spot Checking Content & JSON

  - Open and inspect JSON file using a text-editor (Atom / Notepad / Text Edit etc.) to ensure that:
    - There is one JSON file for each digital asset created from a physical object
    - JSON files are named properly  
    - all elements are properly structured
    - all fields contain values (except “bibliographic date”, which is allowed to be left empty).
    - Technical characteristics/configurations noted in JSON make sense for what you are hearing / seeing. *Note:* if content quality is questionable, make sure to check whether item was cleaned/baked/in poor condition. This will give perspective on the quality of the file.

  - Check files for anomalies
    - Manually check 30sec sections at beginning, middle, end of each file.
        - Audio things to look out for:  
            - No 5sec overlap between heads and tails of Parts or Regions;  
              - Tip: _For a quick check of the entire drive for objects with Regions, grep the directory for “p01” or “r01”_
              - Reversed content that was not transferred as a separate region
          - Video things to look out for:
  - Service Copy plays and does not contain transcoding errors / is not corrupt.

#### Bags with Closed Caption files

  - PM files should be accompanied by an .srt file, playable via VLC
  - SC files should have embedded captions, visible in VLC (you may need to activate them from VLC’s menu)

#### Logging QC Failures & Flags

  - Use the Definitions below to review and mark-off the items listed in the QC log.
  - **Be as concise as possible when noting questions and errors, so MPA does not have to double-check or clarify with you before compiling notes for Vendors.**
  - Feel free to add rows for additional assets if you encounter more errors when troubleshooting. Rows are ‘per bag’.  
  - When QC is complete, send an email to notify MPA / Asst Mgr. that there are some items to review. They will compile all notes for a shipment into a single email and communicate to the vendor. **Note:** Try to troubleshoot errors to make sure you’re not missing something about the nature of the tape that would impact the quality or structure of the file or metadata, e.g. if it was a very poor quality tape and they baked it twice and cleaned it and tried it on multiple machines.

##### Definitions

  - *Question:* A question which will help determine whether an item should be reworked or not. Example:
    - Freeze frame at the head of the Preservation Master, not noted in the JSON signalNotes. Is this freeze-frame recorded in on-tape?

  - *Flag:* A moderate or minor error that is concerning but that DOES NOT require rework, but does require. Examples:
    - An audio Edit Master was not levelled-out. The volume level is the same as the Preservation Master, which is lower than the ideal listening volume.
    - Audio channels in a video Service Copy were not mixed down the audio from the single channel audible in the Preservation Master, so Service Copy only has one channel of audible content.

  - *Fail:* A severe, systematic, or critical error that you think will most likely require retransfer, updating of metadata, and/or rebagging. Examples:  
    - The metadata for a video asset describes audible content, but the Preservation Master and Service Copy do not have audio.  
    - An audio asset appears to sound entirely backwards (reversed content on a single face -f01 -was not split out into a separate Face -f02-)

  - *Pass* No errors, or any errors listed in the notes are inconsequential, inherent to tape, or only included as supplemental information for future cataloger inquiries.
##### Urgent / Systematic errors

- If you notice that there is something consistently and terribly wrong with many files in a row, please notify MPA / Asst. Mgr immediately so we can notify vendor and avoid replicating the error in future deliverables ASAP. _(e.g. the ’barcode’ field in the JSON files is consistently “000000000”, or the ‘duration’ values are all wrong, or every value for ‘filename’ is the same across an entire batch.)_

#### Media Ingest Preparation

- Make sure all logs are stored on ICC
- Update STATS 3
- Move Trello card to proper list - Passed QC / Hold for Vendor Response (if flags / fails)
- Store drive on proper shelf in C10:
  - Shelf 1 = there is a “Passed QC” level in here
  - Shelf 9 = there is a “Hold for Vendor response” level in here.  
  - _Alternatively, give the drive back to the MPA / Asst. Mgr. or leave it on their desk and send an email._

[QC complete! - if there are failures, all failures in an entire shipment will be combined and sent as a single email; report them to the MPA]

## In-House Deliverables

### Audio

[copy existing steps from Audio documentation]

### Video

[ditto]

## Tools & Commands

### Tools

See [PAMI Tools List ](https://docs.google.com/a/nypl.org/document/d/12RUhtvKYv66v8yKCKtEvqAIIXSGPqs6HqaXaQNB6aoU/edit?usp=sharing)for descriptions, usage, and installation instructions

### Commands
**Copy all JSON files on a drive to a location**

```find /Volumes/VOLUMENAME/ -name '*.json' -exec cp {} path/to/destination ';'```
