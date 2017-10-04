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
      - ```grep -o -c -i -h -r invalid  path/to/ICC/Logs/Project/DRIVEID_jsonvalidationlog.txt```

  - **JSON invalid?:**
      - Run validation on individual failed files to retrieve specific errors and create a list to send failure report to vendor.  
          - To check for further errors, you must copy the file, fix the first error on the copy version, and validate the copy to see if more errors pop up - the validator will fail a file at the first error it encounters and stop there.

#### Media specification validation (MediaConch)

  - Option A (Mac only): Use Mediaconch CLI to ensure that files meet NYPL specifications
      - Check that Mediaconch CLI is installed. If it is not, install it.
      - If you’ve cloned the ami-tools Github repo, you can find all of NYPL’s Mediaconch Policies within the ami-files directory. Otherwise, they can be found on ICC.
      - Basic terminology is to use the “find” command to locate the type of file you’ll be cross-checking against the policy (.mkv, .wav, etc.), and then applying the relevant MediaConch policy. Open Terminal to run the following commands for the specific media type & file roles you are inspecting
      - The CLI report is output as a .csv file. Move this file into the log folder for the batch your are reviewing.
