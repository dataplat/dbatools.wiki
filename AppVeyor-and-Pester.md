## Appveyor and Pester

We have recently added Appveyor integration to dbatools. 

When a commit has been pushed to any branch the build agent will use the [appveyor.yml](https://github.com/sqlcollaborative/dbatools/blob/development/appveyor.yml) file to create an environment and then run the [appveyor.pester.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/Tests/appveyor.pester.ps1) file and set the build number.

## Tests

The tests folder also holds a number of default tests and you should add a test for each function that is added

### dbatools.Tests

The [dbatools.Tests.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/tests/dbatools.Tests.ps1) file holds the Pester test that checks the module manifest file

### InModule.Help.Tests

The [InModule.Help.Tests.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/tests/InModule.Help.Tests.ps1) holds the Pester tests to check that every function in the module has the correct help.

### Function specific Tests

Each function should have its own tests (At November 23rd 2016 most will not but we will gradually be adding them) This test file should be named $FunctionName.Tests.ps1 with a capital T.

The file should have the script analyser Pester tests at the top as shown below. It should be named FUNCTIONNAME.Tests.ps1 with a capital T


~~~~

#Thank you Warren http://ramblingcookiemonster.github.io/Testing-DSC-with-Pester-and-AppVeyor/

if(-not $PSScriptRoot)
{
    $PSScriptRoot = Split-Path $MyInvocation.MyCommand.Path -Parent
}
$Verbose = @{}
if($env:APPVEYOR_REPO_BRANCH -and $env:APPVEYOR_REPO_BRANCH -notlike "master")
{
    $Verbose.add("Verbose",$True)
}



$sut = (Split-Path -Leaf $MyInvocation.MyCommand.Path).Replace('.Tests.', '.')
Import-Module $PSScriptRoot\..\functions\$sut -Force
Import-Module PSScriptAnalyzer
## Added PSAvoidUsingPlainTextForPassword as credential is an object and therefore fails. We can ignore any rules here under special circumstances agreed by admins :-)
$Rules = (Get-ScriptAnalyzerRule).Where{$_.RuleName -notin ('PSAvoidUsingPlainTextForPassword') }
$Name = $sut.Split('.')[0]

    Describe 'Script Analyzer Tests' {
            Context "Testing $Name for Standard Processing" {
                foreach ($rule in $rules) { 
                    $i = $rules.IndexOf($rule)
                    It "passes the PSScriptAnalyzer Rule number $i - $rule  " {
                        (Invoke-ScriptAnalyzer -Path "$PSScriptRoot\..\functions\$sut" -IncludeRule $rule.RuleName ).Count | Should Be 0 
                    }
                }
            }
        }
   ## needs some proper tests for the function here
    Describe "$Name Tests"{
        Context "Some Tests" {
              It "Should have some Pester Tests added" {
                  $true | Should Be $true
              }
		}
    }
~~~~

This will run all of the Script Analyser Rules except for the ones in the -notin clause. In htis example I have excluded the test for plain text passwords as we use an [object] type for SQLCredential which will fail the test. Any additions to this clause should be discussed int eh slack channel with an administrator prior to committing to the repo The second describe block should include some functional tests for the function. It is possible to Mock the Connect-sqlserver function to test for the results. (When Rob fins the code he used he will add it here)

### Testing your functions before committing

You will want to test your functions to make sure that they will pass the tests. You can do this whilst you are writing your code by testing against the Script Analyser rules with

~~~~
Invoke-ScriptAnalyzer -Path PATHTOFUNCTION
~~~~

If you want to run all of the tests that will run when you push your commit you can run the code below (GIT:\ is the root of your GitHub folder I create a PSDrive for it)

~~~~
Invoke-ScriptAnalyzer -Path Git:\dbatools\functions\Remove-SqlDatabaseSafely.ps1
~~~~

## Questions and Feedback

We are all learning about this as we go along and we welcome any input or improvements that you can add to this process. 

Please come and talk about it with us in the [SQL Community Slack](https://sqlps.io/slack) #dbatools and we will answer any questions you have (if we knwo the answer!! - If not we will find out together :-) )
