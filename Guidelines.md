Coming soon.

### Brainstorm: ###
* Similar output from different functions.
As an example, the different %disk% functions by default filter out some disks (anything with "\\*", non-NTFS disks, etc.). This behavior should be consistent across functions.

* Output containing information regarding diskspace (other sizes, RAM?) should use the same basic unit (bytes, KB, MB, GB?).

* Output containing numbers should omit thousands separators, as these can be difficult to handle further down the line.

* Decide what (time consuming) commands should have time reports: Copy-SqlLogin has, Sync-SqlLoginPermissions hasen't got any reports