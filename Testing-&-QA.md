## The code review process
If you're new to the team or PowerShell itself, the project owner will likely offer to review your code in full outside GitHub, or you can submit the code as a pull request for it to be reviewed on GitHub if you prefer.

We will offer advice and pointers where necessary. Even if you consider yourself a PowerShell expert, take advantage of this offer. You can't get this kind of training for free in many places and you still might learn something new!

If you're an established contributor, your code will be reviewed by QA through GitHub, using the dedicated review functionality. This will involve inline comments against your code, along with a request to make changes if necessary, or approval of the code to be merged. Once all parties are happy, QA will merge the code into the development branch.

## Testing your own code
We encourage you to test your own code as much as you can. This leaves time for QA to pick up on real issues, rather than obvious bugs which prevent the code from working at all, or as advertised.

### "What should my lab look like?"
In order to ensure we have a diverse collection of environments, we do not want to give detailed suggestions on how to configure your lab. Build it how you'd build it at work. Or for school. Or for play time. Our labs tend to include one or more of the following:

* An older version of SQL Server
* A newer version of SQL Server
* Multiple instances on one server
* Clustered instances
* Data and Log files on different hard drives
* Data and Log files on the same hard drive
* Mount points
* No mount points
* Firewall enabled
* Firewall disabled

All of these are valid test configurations because all of these exist in the real world, even if some make DBA's sad.
 
## What we look for
We try to support SQL Server 2000 through to 2016, clustering, database mirroring. QA is done with environments covering these versions/features.

We are also expanding the toolset to support Availability Groups and will be introducing more automation to the testing we perform, leaving time for real work.

### New commands
We will read every line. Looking for obvious things, like typos, mad stuff we might need to do extra testing for, code we don't necessarily understand and might want to talk to you about, so we can learn. Inline comments will be made to point these things out, which will be part of the overall review.

### Template content
Did you start with one of our templates? Great! Did you leave stuff in there which doesn't belong? Not so great! We'll point it out if you do.

### Documentation and Help
Working help is fundamental to a good command in PowerShell, it's key to the discoverability for newcomers and experienced users alike. If you don't have working and accurate help, expect to find out about it! Are the switches in the command represented in the help? Are there any switches mentioned which no longer exist?

### Examples
We'd prefer you to include some examples, which helps with the discoverability. We will also begin our testing with these examples and make sure they work as advertised, because this is likely to be what a real user will do first once they've read your help.

### We will try and break your command
Once the obvious stuff is out of the way, we will try to imagine ingenious ways in which we can break the command, much like a user will do, even though they're just trying to use it! This can include things like random typos, trying to stop the command part way through, feeding multiple servers manually through the command line or pipeline, piping things into and out of the command into others. Using known broken servers or older versions of SQL Server, different editions, offline/read only databases.

### We will scrutinize the output
Did you tell us in the help the output will look a certain way, under certain conditions or with a particular switch? We'll hold you to that. Is your output something a user might expect to pipe into another command? We'll try that too. Can it be formatted using the usual options available, such as Format-Table? Are your column headings consistent?

Multiple people may test or review your command. We all have different levels of experience, sometimes it just might not be possible to test something to the degree it requires. Once the typical stuff is done, we might pass the torch onto someone else to do more testing.

### Bug fixes and minor changes
Only the changes will be reviewed. We're not going to waste time reading every line again, we'll only look at the changes you've made, making inline comments as required as part of a GitHub review.

Try to limit your changes. If you include fixes for 6 different commands in one pull request, that's going to take longer to work through, test and ultimately merge. In the interests of keeping things flowing quickly, only modify files which are needed to fix or change what is needed in that branch.

## Do not change the manifest/module files
The dbatools.psd1 and dbatools.psm1 files should not be modified as part of your pull request. These files are managed by the admins as part of the release process.
