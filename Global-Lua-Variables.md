Some global variables have been defined in lua to make building scripts easier.

`RequiredScript` A variable containing the name of Payday lua file that the script has been run before (for `pre_hooks`) or after (for `hooks`).  
`ModPath` A variable containing the path to your mod folder, that is passed to your script after it has been run as a pre-hook or hook.  
`LogsPath` A variable containing the logs folder (`mods/logs/`) so that yours and players Payday directories don't have to be spammed with multiple log files.