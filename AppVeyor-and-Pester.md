## AppVeyor and Pester

We have recently added AppVeyor integration to dbatools. 

When a commit has been pushed to any branch, the build agent will use the [appveyor.yml](https://github.com/sqlcollaborative/dbatools/blob/development/appveyor.yml) file to create an environment and then run the [appveyor.pester.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/Tests/appveyor.pester.ps1) file and set the build number.

## Tests

The tests folder also holds a number of default tests and you should add a test for each function that is added.

### dbatools.Tests

The [dbatools.Tests.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/tests/dbatools.Tests.ps1) file holds the Pester test that checks the module manifest file.

### InModule.Help.Tests

The [InModule.Help.Tests.ps1](https://github.com/sqlcollaborative/dbatools/blob/development/tests/InModule.Help.Tests.ps1) holds the Pester tests to check that every function in the module has the correct help.

### Function specific Tests

We want all commands in dbatools to use the Microsoft recommended best practices and we use PSScriptAnalyzer to scan for coding best practices.

Each function should have its own tests This test file should be named $FunctionName.Tests.ps1 and should be based on the [dbatools/tests/Script Analyser Template Tests file.ps1](https://github.com/sqlcollaborative/dbatools/blob/Additional-Pester-Tests-for-Script-Analyser/tests/Script%20Analyser%20Template%20Tests%20file.ps1) and named COMMANDNAME.Tests.ps1 with a capital T.

The code is shown below

```powershell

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
```

This will run all of the Script Analyser Rules except for the ones in the -notin clause. In this example I have excluded the test for plain text passwords as we use an [object] type for SQLCredential which will fail the test. Any additions to this clause should be discussed in the Slack channel with an administrator prior to committing to the repo. The second describe block should include some functional tests for the function. It is possible to mock the Connect-SqlServer function to test for the results. (When Rob fins the code he used he will add it here).

### Testing your functions before committing

You will want to test your functions to make sure that they will pass the tests. You can do this whilst you are writing your code by testing against the Script Analyser rules with

```powershell
Invoke-ScriptAnalyzer -Path PATHTOFUNCTION
```

If you want to run all of the tests that will run when you push your commit you can run the code below (GIT:\ is the root of your GitHub folder, I create a PSDrive for it)

```powershell
Invoke-Pester GIT:\dbatools\tests
```

### Fixing the code

The output from Invoke-ScriptAnalyser is quite obvious
                           
RuleName                            Severity     FileName   Line  Message                                                     
--------                            --------     --------   ----  -------  

Here are a number of the usual fixes


PSPossibleIncorrectComparisonWithNull  

Swap $somethign -eq null to $null -eq $something

This is why https://www.spcaf.com/blog/powershell-null-comparison/

PSUseDeclaredVarsMoreThanAssigments

Remove the Variable if it isnt used

PSShouldProcess calls ShouldProcess/ShouldContinue but does not have the ShouldProcess attribute. 

add (if there are no parameters in an internal function then you need the param() as well
[CmdletBinding(SupportsShouldProcess = $true)]
param()

PSUseApprovedVerbs

either use a verb from the approved verb list Use Get-Verb for the list or add the rule to the ignore list (check with an admin that this is ok in the slack channel) line 33 in the template
$Rules = (Get-ScriptAnalyzerRule).Where{$_.RuleName -notin ('PSAvoidUsingPlainTextForPassword') }

PSUseSingularNouns 

either singularise (is that a word?) the noun or get approval from an admin and add to the ignore rule list 

PSAvoidUsingPlainTextForPassword

Ignore this rule it is already ignored at present

PSAvoidUsingWriteHost 

Change Write-Host to Write-Output

PSUseOutputTypeCorrectly 

Add [OutputType([OUTPUTTYPE])] 

PSAvoidUsingCmdletAliases 

Use the full name for the command

PSAvoidUsingEmptyCatchBlock 

Put a meanigful message in the catch block

PSUseBOMForUnicodeEncodedFile 

This one is fun - Open in Notepad ++ change the encoding to Encode in ITF-8-BOM and save

PSUseShouldProcessForStateChangingFunctions  

Add [CmdletBinding(SupportsShouldProcess = $true)] 

and for state changing operations add 

If ($Pscmdlet.ShouldProcess(TARGET, "Operation"))
{

StateChanging command

}

[Lee Holmes shows why and how](https://books.google.co.uk/books?id=78w1953mptUC&pg=PA338&lpg=PA338&dq=powershell+$Pscmdlet.ShouldProcess&source=bl&ots=z0wsqKX3ZE&sig=uQUCSa4EjCvAZ-5WRhBF50VSC3c&hl=en&sa=X&ved=0ahUKEwj--_fJhd3QAhVpIMAKHa9sCiQ4ChDoAQgrMAM#v=onepage&q=powershell%20%24Pscmdlet.ShouldProcess&f=false).
 
Once you have fixed the code in the command 

```powershell
Run Invoke-ScriptAnalyser .\functions\COMMANDNAME.ps1 
```

from the root of the repo. If you get no output or only the ignored rule PSAvoidUsingPlainTextForPassword

## Questions and Feedback

We are all learning about this as we go along and we welcome any input or improvements that you can add to this process. 

Please come and talk about it with us in the [SQL Community Slack](https://sqlps.io/slack) #dbatools and we will answer any questions you have (if we know the answer!! - If not we will find out together :-) )
