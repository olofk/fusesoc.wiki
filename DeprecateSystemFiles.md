Move everything from the .system files in the .core file instead. This will be easier to maintain and avoids a lot of extra code. A few problems remain:

* Making sure it is backwards-compatible, so that existing .system files still work
* Figure out how to handle the scripts. pre_build_scripts are defined for simulators in .core and for build tools in .system
