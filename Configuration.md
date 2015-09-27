
## Configuration Files

xRadar currently makes use of two separate configuration files: "settings" and "profile."

### Settings

The default settings file is located at `~/.xradar.settings.edn` (or `$HOME/xradar.settings.edn` for windows). 
xRadar uses this to remember various settings input through the GUI, such as the voice configuration
and connections.

This file *may* be edited, but organization, formatting, and comments will be lost when using the
GUI elements. xRadar makes no attempt to preserve such things when writing.

### Profile

The default profile file is located at `~/.xradarrc.edn` (or `$HOME/xradarrc.edn` for windows). 
xRadar will not create this file automatically, and it is optional. It is used to provide custom
mappings and settings. Anything set in a Profile file will always override values in the Settings.
If you want multiple configurations, simply create multiple profile files and pass the relevant
one to xRadar at launch. If you want different settings per profile, you may specify which
settings file to use (see below).

## Format

xRadar uses the [edn](https://github.com/edn-format/edn) format for its configurations. Settings
are generally provided using a tag, followed by data

### Mappings

Mappings are specified with the format `#map/MODE/KEYS ACTION`. 
Special keys such as escape are placed it angle brackets, such as `<esc>`. Modifiers are also placed
in brackets, such as `<ctrl-alt-F>`. Note that letter keys are case-sensitive; the previous example
means the shift key must also be pressed to trigger. The [default mappings](https://github.com/dhleong/x-radar/blob/master/resources/default-bindings.edn) can be referenced.

### Settings

Settings are specified with the format `#set/SETTING VALUE`. There are no default settings to reference,
but here are some that you can specify in your profile:

```edn
; If you want a settings file unique to this profile, you may provide it like this:
#set/settings-file "path/to/settings.edn"

; A set of sections to draw:
#set/draw [:geo :labels]

; The number of output lines to draw
#set/output-size 5

; Smoothing value for rendering
#set/smoothing 3

; import aliases from VRC-style alias file
#set/alias-file "~/VRC/ZNY_ALIAS.txt"

; atis-maker; supports VRC-style alias vars and functions
; Each line of the ATIS should be a separate string; this example
;  would produce a three-line ATIS.
#set/atis ["$radioname()" "Serving LGA" "Feedback at http://nyartcc.org/feedback"]

; Airports you want to handle for arrivals and departures.
;  The formatting is flexible, and is the same for both.
;  These are just a couple examles
#set/arrivals [KLGA]
#set/departures (KLGA)
```