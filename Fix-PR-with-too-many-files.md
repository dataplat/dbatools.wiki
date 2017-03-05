This is for remote branches.

```
function fix-gitstuff ([Parameter(Mandatory = $true)][string]$Branch, [Parameter(Mandatory = $true)][string()]$File) {
	git checkout development
	
	$username, $oldbranch = $Branch.Split(":")
	$branch = $Branch.Replace(":","-")
	
	git checkout -b $branch development
	git pull https://github.com/$username/dbatools.git $oldbranch
	
	foreach ($f in $file)
	{
		git checkout $branch -- $f
	}
	
	git commit -m "fixing branch"
	git push origin $branch
}
```

Then, for example:

`fix-gitstuff -Branch sanderstad:Invoke-DbaLogShippingRecovery -File 'functions/Invoke-DbaLogShippingRecovery.ps1'`