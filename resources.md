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
