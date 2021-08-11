**I can't update from v1 to v2 (or later)**

This is a bug in the update script. To resolve this issue, edit /arnix/bin/update-arnix.sh and change `curl -s` to `curl -L`. Then update to v2.

**X failed**

Open an issue on GitHub so that we can get it fixed