The Restore-DbaDatabase function consists of a number of internal functions plumbed together. The aim of these pages is to show how they all link together, where in the structure you may want to look for information for debugging, and why certain decisions were taken.

A picture is probably the easiest way to show the structure:

![Restore function flow](https://stuart-moore.com/wp-content/uploads/2017/04/Restore-flow1.png)

The core functions are:
* [Restore-DbaDatabase](https://github.com/sqlcollaborative/dbatools/wiki/Restore-DbaDatabase)
* Get-OlaHRestoreFile
* Get-XpDirTreeRestoreFile
* Get-DirectoryRestoreFile
* [Get-FilteredRestoreFiles](https://github.com/sqlcollaborative/dbatools/wiki/Get-FilteredRestoreFiles)
* Read-DbaBackupHeader
* Test-DbaLsnChain
* Test-DbaRestoreVersion
* Restore-DbFromFilteredArray

This is a rapidly moving target atm, so this documentation may be out of date. If you find any discrepancies or something doesn't make sense then please feel free to ping me on one of these channels:

* Slack - https://dbatools.io/slack/ - @stuart-moore
* Twitter - @napalmgram
* Github - https://github.com/stuart-moore/

