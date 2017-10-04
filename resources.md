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
      * Run the script:
        ```
        python path/to/get-pip.py
        ```
      * Pip should now be installed.

* Python 2.7.12 (for bagit) & python3 (for other things)
   * Go to https://www.python.org/downloads/mac-osx/ and install Python 2.7.12.
   * Then install:
     ```
     Brew install python3
     ```
   * Note: this also installs pip3, which you need in order to install python3 scripts below)

* Bagit Python (install both)
   ```
   pip install bagit
   ```
   ```
   pip3 install bagit
   ```

* Pymediainfo
   ```
   pip3 install pymediainfo
   ```

* Mediaconch & Mediaconch CLI
   * Install the [Media Conch GUI](https://mediaarea.net/MediaConch/) then:
      ```
      brew install mediaconch
      ```

* QC Tools
   * Go to https://bavc.org/preserve-media/preservation-tools
   * QCtools reports / QCparse - not in use yet, but have been tested; are installed on c03 corner Mac
      ```
      brew install qcli
      ```








