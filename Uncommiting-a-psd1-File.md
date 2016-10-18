Changes to the .psd1 and .psm1 are not permitted. If you accidentally committed a .psd1 file in your Pull Request, you can use the command line to undo this.

`git checkout upstream/development .\dbatools.psd1`

where upstream is a `remote` to sqlcollab's version of dbatools

    $ git remote -v
    origin  git@github.com:schwartzmx/dbatools.git (fetch)
    origin  git@github.com:schwartzmx/dbatools.git (push)
    upstream        https://github.com/sqlcollaborative/dbatools (fetch)
    upstream        https://github.com/sqlcollaborative/dbatools (push)`
    
    git remote add upstream https://github.com/sqlcollaborative/dbatools
