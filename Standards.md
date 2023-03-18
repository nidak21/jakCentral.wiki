## For Repos
Most repos should have a directory structure organized like
```
bin/                  - source code for executables
lib/                  - source code for modules, maybe under /python/
tests/                - automated tests
tests/Runtests        - runs all tests or a list of specified tests
tests/test_module.py  - automated tests for a specific module
...
Install               - install script:  Install -dev|-live|-to dir
Readme.txt|md
```