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

* Scripts should use single quotes for strings ('someone') instead of double quotes ("someone"), whenever possible. This cuts down on format. Reserve the use of double quotes for strings where variable replacement is required (ie. "my name is $name").

* Remember to check for supported SQL Server version/edition. If the function only works against SQL Server 2008R2+, the function should check for the presence off that version. The same goes for Editions (express/standard/enterprise, etc.) features.

* Remember to check is a database is available before trying to access it, and not read only before trying to change it.

**Links of interest:**
* Microsofts _Strongly Encouraged Development Guidelines_: [https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx](https://msdn.microsoft.com/en-us/library/dd878270(v=vs.85).aspx)
* PowerShell scripting best practices: [https://blogs.technet.microsoft.com/pstips/2014/06/17/powershell-scripting-best-practices/](https://blogs.technet.microsoft.com/pstips/2014/06/17/powershell-scripting-best-practices/)