This is a draft for a new "contributing.md" which describes better how to help dbatools with newer "areas of interest"
There are a lot of TODOs I'm sure we already have guides/wikis/articles written about and it needs to be merged with what of the current "contributing.md" is still deemed current.

# Contributing
Let's sum this up saying any help is welcome. We're slowly getting ready for the 1.0 release.
Help us growing dbatools to be the best! There are several areas to do so:
 - create new commands (Powershell/TSQL knowledge required) 
 - report bugs (everyone can do it)
 - tests (Pester knowledge required)
 - code review (Powershell/TSQL knowledge required)
 - documentation ... functions, website, this guide, everything can be improved (Everyone can do it)
 
If you wanna help reaching 1.0
   - standardize param names (@wsmelton)
   - create tests for existing functions (@cl and @niphlod)
   - review existing function documentation (@gbarsley)
   - prepare for 1.0 with "code style" (Bill of Health, more on that later)

We strive to make any area "doubtless": in any case, the slack channel is pretty active and every area has one (or more) volunteer to refer to in case of doubts.   

## Documentation
Documentation is really the area we welcome any help possible. Be either the website, the help included with each command (the one popping up when you do `Get-Help functionname`), this very document, if anyone is not clear enough, you should say so. Even if you are a casual user or a Powershell newbie, we need your angle to make it as straight and clear as possible.

## Contribute New Commands
First of all, take a look at https://dbatools.io/functions/. If something similar exists, open a new issue on github (https://github.com/sqlcollaborative/dbatools/issues) that will keep track of your enhancement request. If nothing similar pops up, either ping @cl on slack
with your idea about the new command or open a new issue on github with as many details you need.

## Report Bugs
Open a new issue on https://github.com/sqlcollaborative/dbatools/issues/new and fill all the details. The title should report the affected function, followed by a brief description. The provided template holds pretty much all the details coders need to fix the issue.

## Fix Bugs
TODO: do we have an "how to open a PR" guide somewhere ?
Open a PR targeting ideally just one ps1 file (the PR needs to target the *development* branch), with the name of the function being fixed as a title. Everyone will chime in reviewing the code and either approve the PR or request changes. The more targeted and focused the PR, the easier to merge, the fastest to go into the next release. Keep them as simple as possible to speed up the process.

## Tests
Remember that tests are needed to make sure dbatools code behaves properly.
The ultimate goal is for any user to be able to run dbatools's tests within their environment and, depending on the result, be sure everything works as expected of report bugs.
dbatools works on a matrix of environments that will be hardly fully covered by a Continuous Integration system. That being said, we have appveyor (see later) set up to run at each and every commit.

### How to write tests
To save resources, and be more flexible, we split tests with tags into two main categories, "unittests" and "integrationtests".
"Unittests" do not require and instance to be up and running, and are easily the most flexible to be ran on every user computer. "integrationtests" instead require one or more active instances, and there is a bit of setup to do in order to run them. 
Every one of the "integrationtests" may need to create a resource (e.g. a database). Every resource should be named with the "dbatoolsci_" prefix. The test should try to clean after itself leaving a pristine enviroment. Try to write tests thinking thay may run in each and every dbatools's user test environment. 
The dbatools-templates repo holds examples, but you can also inspect/copy/cannibalize existing tests. You'll see that every test file is named with a simple convention Verb-Noun*.Tests.ps1, and this is required by Pester (https://github.com/pester/Pester), which is the de-facto standard for running tests in Powershell.
Tests make sure a "contract" is made between the code and its behaviour: once a test is formalized, changes to the code itself or enhancement will be written making sure existing functionality is retained, making the entire dbatools experience more stable.

TODO: how to run tests in your environment, tests\manual.pester.ps1

### Appveyor setup

Appveyor is hooked up to test any commit, including PRs. Each commit triggers 4 builds, that we call "scenario":
 - 2008R2 : a server with a single 2008R2 Express instance available ($script:instance1)
 - 2016 : a server with a single 2016 Developer instance available ($script:instance2)
 - 2016_service: used to test service restarts
 - default: a server with two instances available, one 2008R2 Express and a 2016 Developer

Builds are split among "scenario"(s) because not every test requires everything to be up and running, and resources on appveyor are constrained. 
Ideally:
 1) whenever possible, write unittests
 2) you should write integrationtests ideally running in EITHER the 2008R2 or the 2016 "scenario"
 3) default is the most resource constrained and is left to run the Copy-* commands, which are the only ones **needing** two active instances
 4) if you want to write tests that target BOTH 2008R2 and 2016, try to avoid writing tests that need both instances to be active at the same time.

Appveyor is set up to recognize what "scenario" is required by your test, simply inspecting for the presence of "$script:instance1" and/or "$script:instance2". If you need to fall into case 4), write two test files, e.g. Get-DbaFoo.first.Tests.ps1 (targeting $script:instance1 only) and Get-DbaFoo.second.Tests.ps1 (targeting $script:instance2 only). If you don't wanna wait for the entire test suite to run (i.e. you need to run only Get-DbaFoo on appveyor), you can use a "magic command" within the commit message, namely `(do Get-DbaFoo)` . This will run only tests files within the test folder matching this mask `tests\*Get-DbaFoo*.Tests.ps1`  

TODO: how to run your own appveyor before pushing a PR

### Code Coverage, AKA improving tests
A recent introduction in our CI pipeline is code coverage. https://codecov.io/gh/sqlcollaborative/dbatools/branch/development shows the percentage of the coverage. Each commit on github triggers a build on appveyor. Every build on appveyor triggers code coverage calculation, which is reported to codecov.io for public consumption. The more code is covered, the more stable the code will be. Once it reaches 100%, you can be pretty sure there will be zero surprises when you'll use the command. 
If you wanna start contributing new tests, choose the ones with no coverage. You can also inspect functions with low coverage and improve existing tests.

TODO: rewrite manual.pester.ps1 to show coverage, too
TODO: blogpost on how to improve tests improving coverage

## Standardize param names
@wsmelton to the rescuse

## Bill of Health

In order to reach 1.0, on top of everything discussed above, we choose to wait for each and every command to adhere to a fixed set of standards. 
Given most of those "checks" are on a function-by-function basis (with one or more activities tied to each "check"), we came up with the "Bill of Health". You can find the bill at (TODO: url of BillOfHealth)
When each and every function will be healthy enough, the module itself will be ready for 1.0. We may continue to use the same approach (with different checks) for later releases.
There are a few checks which need a core developer to manually sign off the "check", but there are a lot everyone else can fix too, namely ScriptAnalyzer and CodeCoverage. 

TODO: copy documentation for manually signing off checks from https://github.com/sqlcollaborative/dbatools-progressmanagement
