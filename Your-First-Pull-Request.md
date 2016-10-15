<h4>Overview</h4>
Here are 8 basic steps to submitting a pull request, which is essentially asking to commit your code to the dbatools development repository.
<ol>
<li>Create a github account then download and install <a href="https://desktop.github.com/">GitHub Desktop</a></li>
<li>Fork the dbatools repository</li>
<li>Open your fork in GitHub Desktop</li>
<li>Create a branch</li>
<li>Publish your branch</li>
<li>Code up a storm</li>
<li>Commit your code to your local repository</li>
<li>Create a pull request first to your local repo if you created a branch, then ultimately, to ctrlbold/dbatools.</li>
</ol>

<h4>Login</h4>
First, login with your GitHub username and password.

<img src="https://dbatools.io/wp-content/uploads/2016/10/0-login.png" alt="2" style="max-width=500px;" class="aligncenter size-medium wp-image-929" />

<br>&nbsp;
<h4>Click Options ensure your email is listed</h4>
First, ensure that your email is filled out so that you can be <a href="https://help.github.com/articles/why-are-my-contributions-not-showing-up-on-my-profile/">listed as as a contributor</a>.

<a href="https://dbatools.io/wp-content/uploads/2016/10/1-configure-including-email.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/1-configure-including-email.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-930" /></a>

<br>&nbsp;
<h4>Make a fork of the dbatools repository</h4>
Because you don't have write permissions to the repository, you'll have to fork it to your own repo, and do your commits there.

<a href="https://dbatools.io/wp-content/uploads/2016/10/2-fork.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/2-fork.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-931" /></a>

<br>&nbsp;
<h4>Clone your fork to GitHub Desktop</h4>
Now you have to download your fork so that you can begin to make changes. Click <strong>Clone or Download</strong> then <strong>Open in Desktop</strong>.

<a href="https://dbatools.io/wp-content/uploads/2016/10/3-open-in-desktop.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/3-open-in-desktop.png" alt="2" style="max-width=500px;max-height=600px;"  class="aligncenter size-medium wp-image-932" /></a>

<h4>Choose the directory where your project will be cloned</h4>
Remember that where ever you save the project, you will need to import the module from there (ex. <strong>Import-Module C:\GitHub\dbatools\dbatools.psd1</strong>). If you already have dbatools installed, consider uninstalling/deleting it so that you don't get confused.

<h4>Change your base</h4>
Now that the repo has been cloned, ensure you're starting from the proper branch. We recommend developing from the sqlcollaborative/development branch because that has the latest changes. The master branch only gets updated once a month.

<a href="https://dbatools.io/wp-content/uploads/2016/10/4-changebase.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/4-changebase.png" alt="2" style="max-width=500px;max-height=600px;"  class="aligncenter size-medium wp-image-932" /></a>


<br>&nbsp;
<h4>Next, make a branch</h4>
This step is semi-optional. While you <em>can</em> commit straight to your master, the <a href="https://guides.github.com/introduction/flow/">"proper way"</a> and create a branch first. Name your branch something useful like bugfix-agentjobs or feature-orphanedusers.

<a href="https://dbatools.io/wp-content/uploads/2016/10/5-createbranch1.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/5-createbranch1.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-933" /></a>

To learn more about branching, click <a href="http://learngitbranching.js.org/">here</a>.

<br>&nbsp;
<h4>Then Publish your branch to your repo</h4>
Just click Publish. Some <a href="https://sethrobertson.github.io/GitBestPractices/">tutorials</a> say to do this last, but if you would like a code review along the way, the branch will have to be public.

<a href="https://dbatools.io/wp-content/uploads/2016/10/6-publish.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/6-publish.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-935" /></a>

<br>&nbsp;
<h4>Code up a storm</h4>
Please ensure you've read the <a href=https://dbatools.io/join-us/guidelines/>coding guidelines</a>. Examine some of the functions to get familiar with the way dbatools is coded. If you have questions, we're more than happy to answer! If you're having design questions, don't be afraid to ask. This is a learning experience for all of us and the more SQL PowerShell coders we've got out there, the better!

<br>&nbsp;
<h4>Commit to branch</h4>
I think it's subjective how often you commit. Sometimes I commit just a few lines, sometimes I commit huge chunks. <a href="http://stackoverflow.com/questions/1039817/git-commit-frequency">This StackOverflow discussion</a> suggests one commit per "logically separate changeset". Other people say do it more often. It's up to you.

<br>&nbsp;
<h4>But First!</h4>
If you are working on a new command, you will need to modify your local **dbatools.psd1** so that your new command will be exported. Please <strong>do not commit the dbatools.psd1</strong> or the Pull Request will be refused until dbatools.psd1 has been removed (which [requires command line knowledge](https://github.com/sqlcollaborative/dbatools/wiki/uncommit-psd1)). 

To avoid committing the psd1, you can either discard the changes (but you'll have to put them back) or uncheck the box and  simply don't commit it.

<a href="https://dbatools.io/wp-content/uploads/2016/10/7.5-discard.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/7.5-discard.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-934" /></a>

<br>&nbsp;
<h4>Now, commit to branch!</h4>
One of the best pieces of advice that I read was "you always have enough time to compose a meaningful commit message." It's true. Please make your summary meaningful. Not necessarily long, just meaningful. I add a description probably once every 20 commits if I can't sum up my commit well in the summary. <a href=https://github.com/sqlcollaborative/dbatools/commits/development>Here's a list of commits</a> to give you an idea of summaries.

<a href="https://dbatools.io/wp-content/uploads/2016/10/7-commit.png"><img src="https://dbatools.io/wp-content/uploads/2016/10/7-commit.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-934" /></a>

<br>&nbsp;
<h4>Create your pull request!</h4>
<a href="https://dbatools.io/wp-content/uploads/2016/07/fork7.png"><img src="https://dbatools.io/wp-content/uploads/2016/07/fork7.png" alt="2" style="max-width=500px;max-height=600px;" class="aligncenter size-medium wp-image-936" /></a>

CONGRATS! We're so happy that you've decided to join us.

From here, I'll likely either ask you to make a few changes, or accept the pull the make them myself. There are some style particulars that are hard to convey here, so I'll add them.

Thank you for helping to enhance the SQL Server DBA community!
