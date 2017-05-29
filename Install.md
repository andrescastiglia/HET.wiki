**Installation**

[Download](https://het.codeplex.com/SourceControl/latest) release MSI installer and run it on your server

**Directories**

Windows Service Directory

`%ProgramFiles%\acastiglia\Het`
_(reserved)_


Extensible Service Directory

`%ProgramFiles%\acastiglia\Het\Library`
_(reserved)_



Component Repository: 

`%ProgramFiles%\acastiglia\Het\Repository`
_(your .dll here)_


Also you can separate components on applications. Each application run in separate memory and have a respective config file config .

Examples:
`%ProgramFiles%\acastiglia\Het\Repository\App1` 
_(dll & App1.config)_


`%ProgramFiles%\acastiglia\Het\Repository\SecondApp`
_(dll & SecondApp.config)_