CAPI2 will replace the CAPI1 format as the description format for .core files. FuseSoC will support both formats. This page is a living document for sketching out CAPI2

# File format

YAML will be used as the file format for CAPI2.

# New features

## Lock files

CAPI2 will support lock files to ensure predictable rebuilds of projects

## Use flags

Enable conditional expressions dependent on the selected tool, target and user-specified flags. Will use something similar to gentoo ebuild-style syntax. e.g xilinx ? (xilinx_memory.v) !xilinx (generic_memory.v)

## Function calls

Strings will support syntax for function calls that will be expanded to strings upon parsing.

Examples:
* get root directory of a core when exact version is not yet known. e.g. get_root(>=or1k_bootloaders-0.9) to refer to files in another core
* Get tool version e.g. get_version(vivado) to enable conditional expressions for certain versions of tools

## Multiple testbench targets

Support for multiple testbenches in a design

## Generators

Support running external commands to create/modify files on-the-fly

## External provider files

Optionally specify provider section in an external file to easier use the same core file from different locations

# Structure

## top-level
* name : Core VLNV identifier
* description : Description string
* filesets : dict of filesets
* build : Options for building FPGA image
* sim : Dict of testbench targets
* parameters : Dict of parameters

## filesets[fileset]
Name of fileset

Optional subelements
* files : list of files in fileset
* file_type : Default file type of fileset
* depend : List of dependencies

## files[_file_]
file name relative to core root

Optional subelements
* is_include_file : bool
* file_type : str. Overrides default fileset file_type

## depend
Core VLNV identifier with optional range. e.g. 
* ">=core_a-0.2"
* =core_b-1.0
* core_c

## build
* toplevel : Name of toplevel module
* filesets : List of filesets to use when building
* _tool_ : Tool-specific section. Only one is allowed. Values are icestorm, ise, quartus, vivado

## sim[_target_]
* toplevel: Name of toplevel module
* filesets : List of filesets to use for this simulation target
* _tool(s)_ : Tool-specific sections with additionl simulator options

## parameters[_parameter_]
Name of parameter

* datatype    : Data type of parameter (bool, int, str, file)
* default     : Default value if parameter is not specified
* description : Description string
* paramtype   : Type of parameter (vlogparam, vlogdefine, plusarg)
* scope       : Determines visibility when used as dependency of another core (private/public)

## provider
**TODO**

## vpi
**TODO**

## dpi
**TODO**

# Open issues

## Scripts
Need to define script hooks. Should these be target-specific? Which stages need hooks? pre/post for export, setup, build, run ?
How is information passed? env vars to scripts? Can scripts affect core files, or is this the responsibility of generators? Are scripts needed at all, or are generators enough?

## Use flags
Where are these defined? FuseSoC probably needs to define a few implicit ones, such as running `fusesoc sim --sim=icarus --testbench=de0_nano_core_tb de0_nano` will set `tool_icarus`, `flow_simulation` (not sure about that one), `target_de0_nano_core_tb`

## Default simulator
Where should this be defined? Also, how to indicate a testbench only supports a subset of simulators?



