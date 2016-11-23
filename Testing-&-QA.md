Once you [submit your pull request](https://github.com/sqlcollaborative/dbatools/wiki/Your-First-Pull-Request), we will:

1. Perform a code review
2. Test your command to ensure it works in a variety of environments
3. Merge into the development branch
4. Release to master (once a month)

## The code review process
If you're new to the team or PowerShell itself, the project owner will likely offer to review your code in full outside GitHub, or you can submit the code as a pull request for it to be reviewed on GitHub if you prefer.

If you're an established contributor, a code review will be performed by both the code review team and QA, using GitHub's dedicated review functionality. The review will involve inline comments against your code, along with a request to make changes if necessary, or approval of the code to be merged. Once all parties are happy, QA will merge the code into the development branch.

## Testing your own code
We encourage you to test your own code as much as you can. This leaves time for QA to pick up on real issues, rather than obvious bugs which prevent the code from working at all, or as advertised.

You can leave a comment in your PR for tests for us to run, and their expected outcome. This is optional but helps hasten the review process. [Here is an awesome example](https://github.com/sqlcollaborative/dbatools/pull/254#issuecomment-253355070) of this.

We would like you to add Pester tests which will integrate with our [build process](AppVeyor-and-Pester.md)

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
* Availability Groups
* SQL Enterprise
* SQL Express

All of these are valid test configurations because all of these exist in the real world, even if some make DBA's sad.
 
## What we look for
We try to support SQL Server 2000 through to 2016, clustering, database mirroring. QA is done with environments covering these versions/features.

We are also expanding the toolset to support Availability Groups and will be introducing more automation to the testing we perform, leaving time for real work.

- Working/useful help content, including link to command on dbatools web site
- All examples work as advertised
- Does not contain template content
- Does not contain excessive/unnecessary amounts of comments
- Works remotely
- Works locally
- Works on lower versions or throws error specifying version not supported
- Works with named instances
- Works with clustered instances
- Handles offline/read only databases
- Supports multiple servers (at the command line or piped from Get-SqlRegisteredServerName)
- No un-handled errors which stop the command working with multiple servers

### New commands
If your [request to add a new command has been approved](https://github.com/sqlcollaborative/dbatools/blob/development/CONTRIBUTING.md), we will review the submitted code to look for obvious things such as typos, mad stuff we might need to do extra testing for, code we don't necessarily understand and might want to talk to you about, so we can learn. Inline comments will be made to point these things out, which will be part of the overall review.

Your command must work remotely and locally. We also like to create super efficient, beautiful code and will give you tips if your code isn't as efficient or as beautiful as it could be. Two really cool examples of efficient PowerShell are "[PowerShell v3 – Creating Objects With [pscustomobject] – it’s fast!](https://www.jonathanmedd.net/2011/09/powershell-v3-creating-objects-with-pscustomobject-its-fast.html)" and "[Coding for Speed](https://foxdeploy.com/2016/03/23/coding-for-speed/)"

### Template content
Did you start with one of our templates? Great! Did you leave stuff in there which doesn't belong? Not so great! We'll ask you to remove the unneeded parts.

### Documentation and Help
**Working help is fundamental to a good command in PowerShell**, it's key to the discoverability for newcomers and experienced users alike. If you don't have working and accurate help, we'll ask you to add them, since you know your command best (and to ensure that your command aligns with your intentions or the agreed upon functionality). 

Please ensure all parameters are documented and that any parameters that don't exist, don't exist in the Help, either.

### Examples
Please include at least three examples. We will begin our testing with these examples to make sure they work as advertised, because this is likely to be what a real user will do first once they've read your help.

### We will try and break your command
Once the obvious stuff is out of the way, we will try to imagine ingenious ways in which we can break the command, much like a user will do, even though they're just trying to use it! This can include things like random typos, trying to stop the command part way through, feeding multiple servers manually through the command line or pipeline, piping things into and out of the command into others. Using known broken servers or older versions of SQL Server, different editions, offline/read only databases.

### We will scrutinize the output
Does your Help say that the output will look a certain way, under certain conditions or with a particular switch? We'll ensure this is true. Is your output something a user might expect to pipe into another command? We'll try that too. Can it be formatted using the usual options available, such as Format-Table? Are your column headings consistent?

Multiple people may test or review your command. We all have different levels of experience, sometimes it just might not be possible to test something to the degree it requires. Once the typical stuff is done, we might pass the torch onto additional team members to perform more testing.

### Bug fixes and minor changes
We'll only look at the changes you've made, making inline comments as required as part of a GitHub review.

Try to limit your changes. If you include fixes for 6 different commands in one pull request, that's going to take longer to work through, test and ultimately merge. In the interests of keeping things flowing quickly, only modify files which are needed to fix or change what is needed in that branch.

## Do not change the manifest/module files
The dbatools.psd1 and dbatools.psm1 files should not be modified as part of your pull request. These files are managed by the admins as part of the release process.
