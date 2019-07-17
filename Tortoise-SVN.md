# Description
This persistence technique uses a feature in Tortoise SVN called "hook scripts" as a persistence trigger. Upon a target user connecting to an SVN repo to perform an action (e.g., SVN Update), it will execute a system command that you provided. In this module you just need to provide a system command to execute.

# Privileges Required
Non-admin privileges

# Arguments/Options Required

* <b>-c </b> - command to execute
* <b>-a </b> - arguments to command to execute (if applicable)
* <b>-m </b> - method (add, remove, check)

# Changes Made to Target System/Caveats
## Adding Tortoise SVN Persistence
* Adds "hooks" registry value to the "HKCU\Software\TortoiseSVN" registry key.

## Removing Tortoise SVN Persistence
* Removes any data in the "hooks" registry value in "HKCU\Software\TortoiseSVN" registry key.

# Usage/Examples
## Adding Tortoise SVN Persistence Trigger

`SharPersist -t tortoisesvn -c "C:\Windows\System32\cmd.exe" -a "/c calc.exe" -m add`

## Removing Tortoise SVN Persistence Trigger

`SharPersist -t tortoisesvn -m remove`

## Perform Dry Run of Tortoise SVN Persistence

`SharPersist -t tortoisesvn -c "C:\Windows\System32\cmd.exe" -a "/c calc.exe" -m check`

# References
* https://tortoisesvn.net/docs/release/TortoiseSVN_en/tsvn-dug-settings.html
