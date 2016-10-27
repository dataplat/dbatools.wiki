# Purpose
If any file is added into your Pull Request (PR) by mistake or you are simply asked to remove it, you have a few options.

# GitHub Site and File Explorer
The manual process will require you to just go and download the zip file from the main repo. So the example below I need to remove the `DynamicParams.ps1` from my PR. I am going to go to the [Development branch](https://github.com/sqlcollaborative/dbatools/tree/development) and download the zip file for that whole branch.

Next steps are done using File Explorer (or Finder for those on Macs):

1. Move the `DynamicsParams.ps1` file out of my local folder
2. Open the zip file and copy the `DynamicParams.ps1` file
3. Paste it back into my local folder.
4. Go into the tool of choice and make sure you are under the right branch (or have it checked out). In the example above for me this would be `Adjust-CopyJob-MaintenancePlans`.
5. I enter my commit message
6. Commit and sync to my branch

_Need to know which branch your PR is tied to?_ Go to the PR and near the bottom you should find a phrase similar to this:
> Add more commits by pushing to the *Adjust-CopyJob-MaintenancePlans* branch on wsmelton/dbatools.

After you go through the steps above, go to your PR and you now should see that file no longer shows up under "Files changed".

# Using the command line
You can use the command line to undo this.

`git checkout upstream/development .\dbatools.psd1`

where upstream is a `remote` to sqlcollab's version of dbatools

    $ git remote -v
    origin  git@github.com:schwartzmx/dbatools.git (fetch)
    origin  git@github.com:schwartzmx/dbatools.git (push)
    upstream        https://github.com/sqlcollaborative/dbatools (fetch)
    upstream        https://github.com/sqlcollaborative/dbatools (push)`
    
    git remote add upstream https://github.com/sqlcollaborative/dbatools
