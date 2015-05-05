auto-display-manager runs as a daemon and is meant to be started on system startup (see [[Installation]] for information about wrapper needed to do that and check out my phsp project to easily manage it). It has pretty self-explanatory commands, which are displayed in the usage line when ran without parameters, but I will also describe them here:

* start - starts the daemon and detaches it to the background process.
* kill - kills the daemon based on pidfile.
* status - checks the daemon status based on state file.
* pause - pauses the daemon leaving the process runnning.
* resume - resumes the daemon from pause.

The daemon and displays current state is stored in state.yml file in working files directory, and its pid is stored in autodm.pid file in the same directory. You are free to use these files as the source for information on connected displays and daemon state.