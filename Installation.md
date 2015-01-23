# Requirements

- Linux or Mac OS X
- Python 2.7+
- GCC 4.8 or higher
- pip (see install instructions)

# Installation
You can install SWGA without needed admin privileges on your machine, which is useful for running on servers or shared computers. If you're in a virtualenv or on a Mac using homebrew Python (and if you don't know- you probably aren't), just omit the `user=1` parts below.

## Normal installation (without admin)

1. Download SWGA
    Open a terminal window and type the following:
    ```sh
    curl -LOk https://codeload.github.com/eclarke/swga/zip/master
    unzip master.zip
    cd swga-master
    ```
2. Compile and install
    In the `swga-master` folder, type the following, and see [[Troubleshooting|Troubleshooting]] if you have problems:

    On Linux: `make user=1`

    On Mac OS X: `make user=1 osx=1 CC=g++-4.8` 

3. Test that everything works
    Still in the `swag-master` folder, type `python test_swga.py` and make sure no errors are produced. 
