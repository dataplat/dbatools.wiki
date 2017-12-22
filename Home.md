Here, we'll help you understand how to contribute to the project, and talk about fun stuff like styles and guidelines.

## Refresh early and often
We're only working with like 5 basic files in this repo so there' potential for merge conflicts. Please merge early and often.

## Contributing
So first, about contributing. We have a detailed [contributing.md](https://github.com/sqlcollaborative/dbatools/blob/master/contributing.md) that you should read. It will answer your questions. But if you're tl;dr, here are the basics:

* We are **inclusive** and *want* you to contribute
* We can help you figure this stuff out
* You can contribute in a [number of different ways](https://github.com/sqlcollaborative/dbatools/blob/master/contributing.md) that don't require you to know PowerShell
* If you have an idea for a new command, it [must be approved first](https://github.com/sqlcollaborative/dbatools/blob/master/contributing.md)
* This ensures the new command aligns with the spirit of the toolset
* Some commands may be more appropriate for [Microsoft's official SQL Server module](https://sqlps.io/vote)
* We encourage you to participate in the design of Microsoft's official module as well!
* Ready to get started with your first Pull Request? Check out [our tutorial](https://github.com/sqlcollaborative/dbatools/wiki/Your-First-Pull-Request)

## Style Guide
We have a [Style Guide](https://github.com/sqlcollaborative/dbatools/wiki/Style-Guide) that you must read. It will answer your questions. Here are the basics:

* [Start with a template](https://github.com/sqlcollaborative/dbatools-templates) 
* Ensure your command works remotely and locally
* There are a number of internal commands that are used within the module. Check out the "internal" folder
* Use Dynamic Parameters where possible
* Try to support SQL Server 2000-Azure
* If you have to choose between SQL Server 2000 and Azure, go with Azure and ensure that you inform your users that your command does not support SQL Server 2000
