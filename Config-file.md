This file is stored in ~/.auto-display-manager/config.yml and describes auto-display-manager' s configuration in YAML format. Its structure is built as follows:


    ---
    :displays:
    - :display1_key
    - :display2_key
    - ...
    :profiles:
    - profile1_name
    - profile2_name
    - ...
    profile1_name:
      :display1_key:
        :str: DISPLAY1_STRING
        :options: "display1_xrandr_options"
      :display2_key
        :str: DISPLAY2_STRING
        :options: "display2_xrandr_options"
    profile2_name:
      display1_key:
        :str: DISPLAY1_STRING
        :options: "display1_xrandr_options"
    ...


where ... means more similar entries. This file is updated by autodm-config, but feel free to edit it manually if you know what you are doing.

## Conversion from v. 0.1 to v. 1.0 and later

Version 1.0 introduced display profiles to the config file. You can use the provided `autodm-config-convert-01-10.rb` script to convert your old configuration file to the new format. Your old configuration will be saved as a 'default' display profile.