# Description
This persistence technique creates a LNK file and places it in the user's startup folder. In this module, you will provide a LNK file name and system command to execute.

# Privileges Required
Non-admin privileges

# Arguments/Options Required

* <b>-c </b> - command to execute
* <b>-a </b> - arguments to command to execute (if applicable)
* <b>-f </b> - the file to create/delete
* <b>-m </b> - method (add, remove, check, list)

# Changes Made to Target System/Caveats
## Adding Startup Folder Persistence
* LNK file will be created in the startup folder as the current user being ran as, which is in "%AppData%\Microsoft\Windows\Start Menu\Programs\Startup".
* The icon for the LNK file will be the Internet Explorer icon
* LNK file is set to run minimized
* Modifies creation, modified, and last access time of lnk file to between 60 and 90 days before date of creation to prevent from being caught by recent file updated/added checks

## Removing Startup Folder Persistence
* LNK file is removed from current user's startup folder

# Usage/Examples
## Adding Startup Folder Persistence

`SharPersist -t startupfolder -c "C:\Windows\System32\cmd.exe" -a "/c calc.exe" -f "Some File" -m add`

## Removing Startup Folder Persistence

`SharPersist -t startupfolder -f "Some File" -m remove`

## Perform Dry Run of Startup Folder Persistence

`SharPersist -t startupfolder -c "C:\Windows\System32\cmd.exe" -a "/c calc.exe" -f "Some File" -m check`

## List Startup Folder Entries

`SharPersist -t startupfolder -m list`

# References
* https://attack.mitre.org/techniques/T1060/