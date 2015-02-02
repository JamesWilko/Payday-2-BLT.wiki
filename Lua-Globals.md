### Global Functions
`log( str )` Prints the string to the console, and saves it to the log files in `mods/logs/`.  
`getdir( dir_path_str )` Gets the child directories of the specified directory, relative to the `PAYDAY 2` folder containing `payday2_win32_release.exe`.  
`getfiles( dir_path_str )` Gets a list all of the files in the specified directory.  
`dohttpreq( url, callback(data) )` Does a HTTP (or HTTPS) request to the specified `url`, and if successful, runs the `callback` with the first argument being the data retrieved as a string.  

### Global Variables
`RequiredScript` A variable containing the name of Payday lua file that the script has been run before (for `pre_hooks`) or after (for `hooks`).  
`ModPath` A variable containing the path to your mod folder, that is passed to your script after it has been run as a pre-hook or hook.  
`LogsPath` A variable containing the logs folder (`mods/logs/`) so that yours and players Payday directories don't have to be spammed with multiple log files.