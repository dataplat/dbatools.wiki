Coming soon.

### Brainstorm: ###
* Similar output from different functions.
As an example, the different %disk% functions by default filter out some disks (anything with "\\*", non-NTFS disks, etc.). This behavior should be consistent across functions.

* Output containing information regarding diskspace (other sizes, RAM?) should use the same basic unit (bytes, KB, MB, GB?).

* Output containing numbers should omit thousands separators, as these can be difficult to handle further down the line.

* Decide what (time consuming) commands should have time reports: Copy-SqlLogin has, Sync-SqlLoginPermissions hasen't got any reports

* Write-Debug for all $sql

* $sql statements should be named $sql when possible

* if ($servercount -eq 1 -and $SqlServer.count -eq 1) to handle piping. It's tough. (will expound later)

* Sync-SqlLoginPermissions doesnt have time reports, and other copy commands do. Which ones will report time? Not all fa sho.