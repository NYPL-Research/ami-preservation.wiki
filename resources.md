# Resources

## Packages and Software

##### NOTE: Be aware of where on your computer you are installing scripts. If you are not familiar with command line tools and usage, ask for help.

* Download Microsoft Office / Open Office
* Applications:
   * Atom
   * Firefox
   * Chrome
   * [Homebrew](https://brew.sh/)

* MediaInfo:
   ```
   brew install mediainfo
   ```
* Git:
   ```
   brew install git
   ```
* ffmpeg - install with flags listed below:
   ```
   brew install ffmpeg --with-sdl2 --with-freetype --with-openjpeg --with-x265 --with-rubberband --with-tesseract
   ```
   * Good instructions on Reto Kramer's [website.](https://avpres.net/FFmpeg/)

* Pip:
   * First, check that you have pip installed:
      ```
      pip --version
      ```
   * If you get a version number, you can install bagit python (skip the pip instructions below and move on to installing bagit). If you get a message that pip isn’t installed, install pip:
      * Go to https://pip.pypa.io/en/stable/installing/
      * Click on the hyperlinked “get-pip.py”.
      * A tab should open that looks like a text file – save the page (Command-S) to a specific place on your computer (Desktop / Downloads / Home folder etc.).
      * In Terminal, `cd` into the directory where you downloaded the script.

## Scripts and Repos

### Github Repos

#### **[ami-metadata](https://github.com/NYPL/ami-metadata)**
* Dependencies:
   * Npm & ajv:
     ```
     brew install npm
     ```
   * Then, in Terminal:
     ```
     npm install -g ajv-cli
     ```
* For json schema validation & development. See usage instructions on GitHub.

#### **[ami-tools](https://github.com/NYPL/ami-tools)**
   _Many different scripts, mostly for bagit-related repair & validation tasks_
   * `pip3 install .` (Be sure to include the ".")
   This should automatically install the following dependencies (but here they are just in case):
      * `tqdm`
      * `xlrd`
      * `Openpyxl`
   * `Survey_drive.py`
   This will create a series of reports on a specified drive:
      * Mount drive
      * Open Terminal
      * `cd ami-tools`
      * `path/to/survey_drive.py -d path/to/Volume -o path/to/location_for_Reports`

#### **Media-ingest-json-bag-parser**
   (Copied from Stephen)
   1. Download cli branch of git repo from
      `git clone` https://github.com/NYPL/media-ingest-json-bag-parser/tree/cli
   1. `cd` to repo

      ```
      cd media-ingest-json-bag-parser
      ```
   1. Checkout cli branch from repo

      ```
      git checkout cli
      ```
   1. Install ruby version manager

      ```
      \curl -sSL https://get.rvm.io | bash -s stable
      ```
   1. Install ruby version 2.3.1

      ```
      rvm install ruby-2.3.1
      ```
   1. Install bundler gem

      ```
      sudo gem install bundler
      ```
      (enter password)
   1. Install Mysql

      1. `Brew install mysql`
      1. `gem install mysql2 -v '0.4.4'`
   1. Install gems bundled into package

      ```
      bundle
      ```
   1. Install ajv into package

      ```
      npm install
      ```
   1. Run utility

      ```
      ruby cli.rb -d /path/to/directory/of/bags
      ```
   1. Output will show in Terminal & Logs are automatically saved in: `/path/to/media-ingest-json-bag-parser/logs`
