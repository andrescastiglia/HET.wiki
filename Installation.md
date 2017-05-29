*Installation*
[url:Download|https://het.codeplex.com/SourceControl/latest] release MSI installer and run it on your server

*Directories*
Windows Service Directory
{code:markdown}
%ProgramFiles%\acastiglia\Het
{code:markdown}
_Reserved_

Extensible Service Directory
{code:markdown}
%ProgramFiles%\acastiglia\Het\Library
{code:markdown}
_Reserved_

Component Repository: 
{code:markdown}
%ProgramFiles%\acastiglia\Het\Repository
{code:markdown}
_your .dll here_

Also you can separate components on applications. Each application run in separate memory and have a respective config file config .

Examples:

{code:markdown}
%ProgramFiles%\acastiglia\Het\Repository\App1 
{code:markdown}
_dll & App1.config_

{code:markdown}
%ProgramFiles%\acastiglia\Het\Repository\SecondApp 
{code:markdown}
_dll & SecondApp.config_