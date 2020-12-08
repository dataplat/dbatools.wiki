# Introduction

PR [sqlcollaborative/dbatools PR 6997](https://github.com/sqlcollaborative/dbatools/pull/6997) introduced the addition of [DevContainers](https://code.visualstudio.com/docs/remote/create-dev-container) support for our repository. This works with both VS Code (remote container development) and [GitHub Codespaces](https://github.com/features/codespaces).

> Note: If you are using Devcontainers for the first time on your machine with VS Code you should be prompted to install the required extensions and dependencies the first time you open our repository.

## Prerequisites

Docker Desktop must be installed and running for the Visual Studio Code use; whether you are using stable or insiders build.

Use of GitHub Codespaces is tied to your GitHub account being added to the beta program at this time (2020). It is unknown when/how this will be managed once it becomes generally available by GitHub. Once it does then you just ensure you have enabled/signed up for that feature under your GitHub account.

# General environment info

The `dockerfile` and `docker-compose` files within the `.devcontainer` provide exact details on what containers are built and how they are configured. This section is to provide a brief summary and call out a few particular details.

The base image used: `mcr.microsoft.com/mssql/server:2019-latest`. (_You can see the full list of tags here for convenience: https://mcr.microsoft.com/v2/mssql/server/tags/list_). 

There are three containers of SQL Server created. You can modify the base image if you would like to use a different version, but be aware that some older versions may not play nice with the configuration/modification to the image done in the `dockerfile` (_miles may vary_): 

1. dbatools1
1. dbatools2
1. dbatools3

## Environment Variables

Environment variables have been added to provide an easier reference to the instances. `MY_SERVERS` list all three instances above. You can reference this in bash shell using `%MY_SERVERS%` or in PowerShell `$env:MY_SERVERS` to grab the names. Another variable also exists for the primary instance, dbatools1, that VS Code will join or be loaded into: `MY_SERVER`.

![image](https://user-images.githubusercontent.com/11204251/100529595-a8bd9780-31ae-11eb-83c1-aa6ebbb206c0.png)

```powershell
PS /workspace> $servers = $env:MY_SERVERS.Split(',')
PS /workspace> $servers
dbatools1
dbatools2
dbatools3
PS /workspace> 
```

## Login as

All the images have the same `sa` password based on the environment variable value `SA_PASSWORD` so you can create one credential to use against all instances:

![image](https://user-images.githubusercontent.com/11204251/100529659-66e12100-31af-11eb-826e-130195db7680.png)

```powershell
PS /workspace> Import-Module ./dbatools.psd1
PS /workspace> $cred = [pscredential]::new('sa',(ConvertTo-SecureString $env:SA_PASSWORD -AsPlainText -Force))
PS /workspace> $serversCn = Connect-DbaInstance -SqlInstance $servers -SqlCredential $cred
PS /workspace> $serversCn.NetName
ef4266d0e0a7
5dae5ae59158
519bccb6e0fc
PS /workspace> $serverCn | ft

ComputerName Name      Product              Version   HostPlatform IsAzure IsClustered ConnectedAs
------------ ----      -------              -------   ------------ ------- ----------- -----------
dbatools1    dbatools1 Microsoft SQL Server 15.0.4073 Linux        False   False       sa
dbatools2    dbatools2 Microsoft SQL Server 15.0.4073 Linux        False   False       sa
dbatools3    dbatools3 Microsoft SQL Server 15.0.4073 Linux        False   False       sa

PS /workspace> 
```

## ms-mssql.mssql extension

The SQL Server extension for VS Code can be utilized for a more ADS type access to the instance objects (via explorer panel). If you use the VS Code or GitHub Codespaces, utilizing the Sync feature in VS Code will ensure these exists between environments.

![image](https://user-images.githubusercontent.com/11204251/101502302-67f41a00-3936-11eb-9e7e-090620bb9e5b.png)

# Test Framework

An update has been made to our `constants.ps1` file via [PR 7022](https://github.com/sqlcollaborative/dbatools/pull/7022) that will allow you to run our tests framework against the SQL Server instances. We utilize the `constants.ps1` file to set some session variables (i.e., `$script:instance1`), and these are utilized within each Pester test. This will allow you to run our tests for a given command within the secluded environment of a container.

# VS Code Remote Container Development

1. Clone our repository
1. Reload VS Code (close, reopen; or utilize Command Palette option)
1. Once the extensions initialize you should receive a prompt to reopen in a container

![image](https://user-images.githubusercontent.com/11204251/100529590-95123100-31ae-11eb-8ffb-e3d4527b1aa5.png)

Being that VS Code reopens the workspace into the container you can either just close the VS Code window or utilize the command palette option to reopen in local:

![image](https://user-images.githubusercontent.com/11204251/100529812-a8260080-31b0-11eb-97aa-982ab03d033e.png)

# GitHub Codespaces

> Note this is in beta, so be aware miles may vary on experience

To test for GitHub Codespaces (requires your account has been added to the beta):
1. Navigate to the repo on GitHub
1. Switch to the devcontainer branch
1. Click the drop-down for Code
1. Click `Open with Codespaces`
1. Click `+ New codespace`

When you first create the codespace,e it will initialize the environment for Codespaces itself, and then begin building the container.

![image](https://user-images.githubusercontent.com/11204251/100529870-2d111a00-31b1-11eb-9f4a-f87d2ea302e4.png)

If all goes well VS Code (web) will open and the workspace loaded:

![image](https://user-images.githubusercontent.com/11204251/100529923-b6285100-31b1-11eb-87e0-07026dc19d14.png)

You can also access this via a PR (for maintainers):

![image](https://user-images.githubusercontent.com/11204251/101498984-56a90e80-3932-11eb-9c4e-48a70e418296.png)

> If you utilize VS Code sync feature and tied it to your GitHub user all your preferences and extensions will be installed; in addition to the ones set to install by default by the devcontainer definition.