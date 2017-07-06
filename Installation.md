There is not much of an installation for auto-display-manager as it is a Ruby script. However, you must make sure you have these dependencies installed on your system for it to properly work:

- Ruby 2.x (preferrably 2.2.2 or higher)
- XRandR (tested with version 1.4.3)
- RandR on X Server (tested with version 1.4)
- grep command
- (optional) notify-send for profile switching notifications

All the configuration and working files will be placed in your ~/.auto-display-manager path. There is currently no way of changing that, but you must make sure you have proper access rights to this path (you should have them by default).

If you want to use this script system-wide, you will have to create simple wrappers for autodm and autodm-config, which have this general format:

    #!/bin/bash
    cd auto/display/manager/source/path && path/to/your/ruby/interpreter ./autodm(-config) $@

You can even place those wrappers in /usr/bin if you are root, so that you have simple access to auto-display-manager from anywhere. You can use wrapper templates included in the repository.