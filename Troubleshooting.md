## Installation Errors

- If the errors occur before you see a line beginning with `pip install ...`, you may have problems with your C compiler. You need to install GCC, or, if that's not possible, you can try using included ones that have been pre-built for your system. Replace `make` in the [[install instructions|Installation]] with `make prebuilt` and carry on as before.

- If the errors occur _after_ you see `pip install ...`, you may have an issue with your pip installation. Try entering `pip --version` on the command line. If you get an error that the command `pip` is not found, you need to install it. Follow the instructions here: <https://pip.pypa.io/en/latest/installing.html>.
    
- If you have pip but are still encountering errors, try running the install without the `user=1` part. You do not need the `user=1` option if if you are installing into a virtualenv (https://virtualenv.pypa.io/en/latest/installation.html), or are on Mac OS X running a version of Python from the homebrew package manager.

## Errors during `test_swga.py`

- If you chose to use prebuilt binaries, they may be incompatible with your system, and you will need to compile them on your machine. To do this, use `make` instead of `make prebuilt` in the [[Installation]] instructions. You will need a relatively up-to-date version of GCC.

## Other errors

- Any other errors during that arise should be posted to the swga mailing list, or filed as issues here on GitHub.