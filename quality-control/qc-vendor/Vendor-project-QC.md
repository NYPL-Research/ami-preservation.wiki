## Overview of QC for vendor assets

### Introduction

Quality control (QC) is conducted in accordance with best practices to ensure that deliverables generated for preservation and access meet our technical specifications, metadata requirements, and adhere to best practices for handling and digitization of NYPL’s audiovisual collections.



Our QC workflow is currently comprised of the following processes:

  * Fixity check: custom scripts that incorporate Bagit.py
  * JSON validation using ajv
  * MediaConch specification conformance check
  * Manual bag, content, & metadata inspection


Our QC workflows vary slightly between Vendor and In-House deliverables, so the following handbook is divided to reflect that. The following sections will provide step-by-step instructions for carrying out our QC processes.

### Vendor Deliverables

For Vendor deliverables, QC is performed directly on hard-drives (with the exception of audio deliverables that can be migrated to our server and made accessible to the audio engineers).

#### Mounting Drives Read-Only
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

#### JSON Validation

  - Run the following command(s) in Terminal to check if JSON is valid against schema
      - ```cd path/to/ami-metadata```
      - ```ajv validate -s path/to/versions/#.#/schema/digitized.json -r "versions/#.#/schema/*.json" -d "dir_of_bags/*/data/*/*.json"```
      - Select entire output of validation and export as DRIVEID_jsonvalidationlog.txt into log folder
      - ```grep -o |
      -c -i -h -r invalid  path/to/ICC/Logs/Project/DRIVEID_jsonvalidationlog.txt```

  - **JSON invalid?:**
      - Run validation on individual failed files to retrieve specific errors and create a list to send failure report to vendor.  
          - To check for further errors, you must copy the file, fix the first error on the copy version, and validate the copy to see if more errors pop up - the validator will fail a file at the first error it encounters and stop there.

#### Media specification validation (MediaConch)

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

##### MediaConch Failures Procedure

  - CLI: _TBD_
      - Review the JSON metadata for the files to see if there are attributes of the file or source object that would require you to use a different policy for those specific Preservation Master files.
      - If there definitely is something wrong with the file, if it is critical and appears systematic, notify vendor immediately to prevent creation of more bad files. If it seems like a one-off, make note of it in the log and save for the full QC report on the entire shipment/invoice.

  - GUI:
      - Under “Results”, VIEW the report by clicking the ```[[SYMBOL GOES HERE]]``` symbol in the column under “Policy”. You can display the report in different formats using the “Display” drop down menu provided in the viewing window. MediaConch Text / HTML are easiest on the eyes.

**MEDIACONCH SCREENSHOT GOES HERE**

*Media Conch GUI, with PAMI Policy & “Download policy report” bubble showing.*


  - *Note on MediaConch limitations & Interlacing* MediaInfo does not always adequately report all characteristics of a file (or may report them incorrectly). If a file fails, review the report to see why it failed. Investigate and determine whether there is actually something wrong with the file, or just a flaw / glitch with the software / policy.
  - For more accurate confirmation of interlacing / Scan Type, use Ffmpeg - run the following command, which checks the field dominance of the first 1000 frames of video: ```ffmpeg -filter:v idet -frames:v 1000 -an -f rawvideo -y /dev/null -ipath/to/file.mov```
