To configure auto-display-manager I recommend that you use the autodm-config script provided. Its built-in help and usage commands are there for you but I also describe the commands below.

- help, usage - self-explanatory.
- list - lists the configuration file which is in human-friendly YAML format.
- set - sets the display definition. Display definitions are in fact XRandR presets to be applied when given output is being connected. It has the parameters: \<name\> \<string\> [xrandr_parameters], where name is the identifier you want the output to have, string is the name of the output in XRandR (run xrandr command without parameters to find out, it is always at the beginning of the line) and xrandr_parameters are the XRandR parameters for the output that you can find in XRandR documentation (like --auto and such). There is one special identifier called main. If you create a display definition with this name, associated output will not be disabled at the start of the script. Use it to identify your main display (eg. laptop screen) to avoid errors and complete blackness. Also note that this command can be used to modify the created display definition.
- unset - unsets the display definition. Use it to completely remove a display definition from your configuration. It has only one required parameter: \<name\>, which is the same as for the set command.
- switch - switches the display profile to the one defined.
- next_profile - switches to the next profile in alphabetical order or the first profile in case last profile is selected
- remove - removes the defined display profile.

All the commands have the optional display profile name parameter that can be put before them. When no profile name is given, 'default' is assumed.