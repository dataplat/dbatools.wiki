Here are a few things to keep in mind when programming for dbatools.

<h4>Minimum requirements</h4>
One source of pride for this project is that it works on most systems. We at least try to make it work on SQL Server 2000, though sometimes it's not possible. SQL Server 2005 and above usually works well. 

If you have to pick between Azure and SQL Server, please do choose Azure, and ensure your command informs the user that SQL Server 2000 is not supported.

Also, remember that this module is intended for migrations and hence older systems, so **PowerShell v3** is the base that we'll be using to program. Some modern methods and cmdlets won't be available to you, but it's a really solid version that still supports a ton. 

Often times, clusters have to be handled differently. Try to test your command against a cluster if you've got access. If not, we're working on things with Jenkins to help automate testing.

<h4>Program Thoroughly and Optimistically</h4>
Does the user need a table to be created? Create it for them and populate the database name (dbatools) and table names with defaults. 

Program as if there is a solution. Locked out of your SQL Server because of a bad logon trigger? Program as though you can somehow populate a list of logon triggers, because we can probably find a way :D Let's work together to find a way.

Is there something you always forget as a DBA like Trace Flags? Perhaps your command can have a dictionary or your command could be the dictionary.

<h4>Use T-SQL only when appropriate</h4>
This can't be emphasized enough; SMO takes care of all the SQL commands for you, so use SMO by default. That way, the module will be compatible with all the different versions of SQL Server.

SMO can slow down on servers with thousands of databases, but we're optimistic we can get it to work quickly.

Don't know which SMO object you need? Look up the T-SQL syntax first; that's what we do. We needed to change the password for a credential, saw that it's <a href="https://msdn.microsoft.com/en-us/library/ms187923.aspx">ALTER CREDENTIAL</a> in T-SQL and guessed that the issue could be resolved with <a href="https://msdn.microsoft.com/en-us/library/ms204501.aspx">$credential.alter()</a> and sure enough that was it.

When is it appropriate to use T-SQL? When SMO can't be used. Like to find out supported features for a particular edition, in use right now by the database (stored in sys.dm_db_persisted_sku_features), if you need info from sys.key_encryptions or actually, if you want to detach a database but not modify the $databases collection.

We also use T-SQL when we need to work with FileGroups. This is because SMO slows down a great deal on servers with tons of databases and this is one easy way to ensure our commands perform well in these environments.

<h4>Don't rely on SQLPS</h4>
Do not require the user to load SQLPS or the new awesome version of SQLPS, SqlServer. This is for a number of reasons, but <a href="https://blog.netnerds.net/2016/03/can-we-get-these-3-sqlps-issues-fixed-before-sql-server-2016-rtms/">here's three</a>. Remember, we program for the lowest common denominator and expect that the user is running old versions of things.

<h4>Use these templates</h4>
The GitHub repo, <a href="https://github.com/sqlcollaborative/dbatools-templates">dbatools-templates</a> is dedicated to templates for commands. You can also look to similar commands for templates.

<h4>Get familiar with the current code</h4>
The code structure is as follows:
<ul>
  <li><a href="https://github.com/ctrlbold/dbatools/">dbatools\</a>
    <ul>
      <li>functions\<br>
        <ul>
          <li>Copy-SqlDatabase.ps1</li>
          <li>Copy-SqlLogin.ps1</li>
          <li>DynamicParams.ps1</li>
          <li>SharedFunctions.ps1</li>
          <li>…</li>
        </ul>
      </li>
      <li>tests\<br>
        <ul>
          <li>InModule.Help.Tests.ps1</li>
        </ul>
      </li>
      <li>dbatools.psd1</li>
      <li>dbatools.psm1</li>
      <li>LICENSE.txt</li>
      <li>README.md</li>
    </ul>
  </li>
</ul>

DynamicParams.ps1 stores all of the DynamicParameters. These are all of the functions that provide tab completion. Tab completion/dynamic parameters look like this:

<img src="https://dbatools.io/wp-content/uploads/2016/05/dropdown.gif" alt="dropdown" width="816" height="328" class="aligncenter size-full wp-image-705" />

SharedFunctions.ps1 are functions that are shared between the commands like Copy-SqlDatabase, etc. 

We suggest examining both of these files to see what's available to you. Also, recall there's TONS of code for you to copy/paste from, and you're encouraged to do so. If you're duplicating any functionality, just look at similar functions and copy/paste away.

<h4>This is important</h4>
In order to get your function to access the shared environment that dbatools creates, you must do the following.

<ul><li>Create your .ps1 file from the template mentioned above and place it in the functions directory</li>
<li>Add the function to dbatools.psd1 with the rest of the functions in FunctionsToExport=@()</li>
<li>Reload the module (Import-Module .\dbatools.psd1 -Force)</li></ul>

This will allow your function to access all the other functions in SharedFunctions.ps1 that are not exported such as Connect-SqlServer.

Note that the .psd1 <strong>should not</strong> be included in your pull request because it causes conflicts. We will take care of adding your function to the psd1.

<h4>Got Questions?</h4>
We're available in the <a href="/slack">Slack</a> channel #dbatools and via email (clemaire@gmail.com)