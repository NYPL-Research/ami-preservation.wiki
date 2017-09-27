# Introduction
Audio and Moving Image quality control (QC) processes are conducted to ensure that preservation and access deliverables meet our technical specifications and metadata requirements and adhere to best practices for handling and digitization of NYPL’s audiovisual collections.

Our QC workflow is currently comprised of the following processes:
* Fixity check using custom scripts that incorporate Bagit.py
* JSON metadata validation using [ajv](https://github.com/epoberezkin/ajv)
* Technical specification conformance check using [MediaConch](https://mediaarea.net/MediaConch/)
* Manual bag, content, and metadata inspection

Our QC workflows vary slightly between Vendor and In-House deliverables, so this handbook is divided to reflect those differences.

