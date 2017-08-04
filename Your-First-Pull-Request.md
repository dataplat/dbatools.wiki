<h4>Overview</h4>
Here are 8 basic steps to submitting a pull request, which is essentially asking to commit your code to the dbatools development repository.
<ol>
<li>Create a github account then download and install <a href="https://desktop.github.com/">GitHub Desktop</a></li>
<li>Fork the dbatools repository</li>
<li>Open your fork in GitHub Desktop</li>
<li>Create a branch based on the development branch</li>
<li>Publish your branch</li>
<li>Code up a storm</li>
<li>Commit your code to your local repository</li>
<li>Create a pull request to our <strong>development</strong> branch.</li>
</ol>

<h4>Login</h4>
First, login with your GitHub username and password.

<img src="https://dbatools.io/wp-content/uploads/2016/10/0-login.png" alt="2" style="max-width=500px;" class="aligncenter size-medium wp-image-929" />

<h4>Click Options ensure your email is listed</h4>
First, ensure that your email is filled out so that you can be <a href="https://help.github.com/articles/why-are-my-contributions-not-showing-up-on-my-profile/">listed as as a contributor</a>.

<a href="https://dbatools.io/wp-content/uploads/2016/10/1-configure-including-email.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/1-configure-including-email.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-930" /></a>

<h4>Make a fork of the dbatools repository</h4>
Because you don't have write permissions to the repository, you'll have to fork it to your own repo, and do your commits there.

<a href="https://dbatools.io/wp-content/uploads/2016/10/2-fork.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/2-fork.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-931" /></a>

<h4>Clone your fork to GitHub Desktop</h4>
Now you have to download your fork so that you can begin to make changes. Go to your repo, click on the dbatools fork, then click <strong>Clone or Download</strong> then <strong>Open in Desktop</strong>.

<a href="https://dbatools.io/wp-content/uploads/2016/10/3.1-open-in-desktop.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/3.1-open-in-desktop.png" alt="2" style="max-width=500px;max-height=600px;"  class="aligncenter size-medium wp-image-932" /></a>

<h4>Choose the directory where your project will be cloned</h4>
Remember that where ever you save the project, you will need to import the module from there (ex. <strong>Import-Module C:\GitHub\dbatools\dbatools.psd1</strong>). If you already have dbatools installed, consider uninstalling/deleting it so that you don't get confused.

<h4>Change your base</h4>
Now that the repo has been cloned, ensure you're starting from the proper branch. We recommend developing from the <strong>sqlcollaborative/development</strong> branch because that has the latest changes. The master branch only gets updated once a month. The development branch will also be the branch that you submit your Pull Requests to.

<a href="https://dbatools.io/wp-content/uploads/2016/10/4-changebase.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/4-changebase.png" alt="2" style="max-width=500px;max-height=600px;"  class="aligncenter size-medium wp-image-932" /></a>

<h4>Next, make a branch</h4>
While you <em>can</em> commit straight to your master, the <a href="https://guides.github.com/introduction/flow/">"proper way"</a> is to create a branch first. Name your branch something useful like bugfix-agentjobs or feature-orphanedusers.

<a href="https://dbatools.io/wp-content/uploads/2016/10/5-createbranch1.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/5-createbranch1.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-933" /></a>

To learn more about branching, click <a href="http://learngitbranching.js.org/">here</a>. We find branches extraordinarily useful when we're working on multiple issues. It's a way to isolate your changes.

<h4>Then Publish your branch to your repo</h4>
Just click Publish. Some <a href="https://sethrobertson.github.io/GitBestPractices/">tutorials</a> say to do this last, but we prefer doing it earlier on, if only for disaster recovery.

<a href="https://dbatools.io/wp-content/uploads/2016/10/6-publish.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/6-publish.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-935" /></a>

<h4>Code up a storm</h4>
Please ensure you've read the <a href=https://dbatools.io/join-us/guidelines/>coding guidelines</a>. Examine some of the functions to get familiar with the way dbatools is coded. If you have questions, we're more than happy to answer! If you're having design questions, don't be afraid to ask. This is a learning experience for all of us and the more SQL PowerShell coders we've got out there, the better!

Basically, this is what you'll do if you're working on a new command

* Add your new command to the *functions* subdirectory, in the format of Verb-DbaNoun.ps1
* Add your new command name to the list of Functions in FunctionsToExport in dbatools.psd1
* Reload the module with -Force

<h4>Commit to branch</h4>
Truth is, it's subjective how often you commit. Sometimes we commit just a few lines, sometimes we commit huge chunks. <a href="http://stackoverflow.com/questions/1039817/git-commit-frequency">This StackOverflow discussion</a> suggests one commit per "logically separate changeset". Other people say do it more often. It's up to you.

<h4>But First</h4>
As mentioned earlier, when you are working on a new command, you will need to modify your local **dbatools.psd1** so that your new command will be exported. Please <strong>do not commit the dbatools.psd1</strong> or the Pull Request will be refused until dbatools.psd1 has been removed (which <a href="https://github.com/sqlcollaborative/dbatools/wiki/uncommit-psd1">requires command line knowledge</a>). 

To avoid committing the psd1, you can either discard the changes (but you'll have to put them back) or simply uncheck the box and don't commit it.

<a href="https://dbatools.io/wp-content/uploads/2016/10/7.5-discard.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/7.5-discard.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-934" /></a>

<h4>Now, commit to branch</h4>
One of the best pieces of advice that we've read was "you always have enough time to compose a meaningful commit message." It's true. Please make your summary meaningful. Not necessarily long, just meaningful. We tend to add a description probably once every 20 commits if we can't sum up the commit well in the summary. <a href=https://github.com/sqlcollaborative/dbatools/commits/development>Here's a list of commits</a> to give you an idea of summaries.

<a href="https://dbatools.io/wp-content/uploads/2016/10/7-commit.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/7-commit.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-934" /></a>

<h4>Sync Up</h4>
<a href="https://dbatools.io/wp-content/uploads/2016/10/8-sync.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/8-sync.png"/></a>

Hit that Sync button so that you have the latest changes, and GitHub has your latest changes.

<h4>Create your Pull Request</h4>
<a href="https://dbatools.io/wp-content/uploads/2016/10/9-pullrequest.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/9-pullrequest.png" /></a>

Create your Pull Request, ensuring that you are requesting to pull into **sqlcollaborative/dbatools/development**.

If your code fixes an issue, please include the issue # in your PR (like "Updated SQL query in Copy-SqlDatabase. **Fixes #311**"). GitHub will then magically link the two.

<h4>Congrats!</h4>
We're so happy that you've decided to join us!

![](https://dbatools.io/wp-content/uploads/2016/10/10-success.png)

<h4>From here, there are a few additional steps</h4>

* A code review is performed by Chrissy LeMaire or another member of the code review team
* QA is performed by Daniel Alexander or another member of the QA team
* Your Pull Request will be approved after all required changes are performed
* As for changes, subsequent commits to your branch that you perform at our request will automatically update the Pull Request in the repository
* Your additions will be merged with master during the next release

Thank you for helping to enhance the SQL Server DBA community!
