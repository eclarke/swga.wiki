# Requirements

- Linux or Mac OS X
- Python 2.7+ (have not tested on Python 3+)
- GCC 4.6 or higher, with C++ support (G++)
- zlib1g-dev package

# Recommended installation (self-contained, no admin required)
This method will install SWGA into a Python virtual environment (virtualenv) on your machine. This is the best choice if you are using a computer in which you do not have administrative rights (e.g. a server or cluster). You will still need **GCC 4.6** or higher installed. 

0. Choose a folder to work in. I recommend just creating a new folder; for these instructions I'll pretend it's called `swga_workspace` but you can use whatever folder you want. From a terminal window:
  ```sh
  $ mkdir ~/swga_workspace
  $ cd ~/swga_workspace
  ```

1. Install `virtualenv` locally:
    ```sh
    $ curl -O https://pypi.python.org/packages/source/v/virtualenv/virtualenv-12.0.tar.gz
    $ tar xvfz virtualenv-12.0.tar.gz
    $ cd virtualenv-12.0
    $ python virtualenv.py ~/swga_workspace
    $ cd ~/swga_workspace
    $ source bin/activate
    ```
    We're now working in a virtual environment, so all the Python packages we need will be installed here and not system-wide (and so we don't need admin privileges). To exit this virtualenv, type `deactivate`. To return to it (e.g. in a new terminal session), simply run `cd ~/swga_workspace; source bin/activate`

2. Install SWGA into your virtual environment.
    ```sh
    $ pip install git+https://github.com/eclarke/swga
    ```
   You can ignore messages about missing `libyaml` if they show up.

3. Verify everything's working:
   ```sh
   $ swga
   ```
   If you see a list of options, you're ready to get started!

Next steps: [[Quick Start]]


## A note on updating
Updating swga using these steps does not automatically remove the old version.
You must first manually uninstall the current version.

1. Enter the virtual environment `cd ~/swga_workspace; source bin/activate`.
1. Uninstall swga `pip uninstall swga`
1. Follow steps 3-5 above.