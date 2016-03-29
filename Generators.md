In some cases files need to be transformed before they can be used by an EDA tool. This can for example be Migen, Chisel, MyHDL code or any other code that needs to be generated from a source description. Here are some ideas for how to implement such functionality

## Providers as generators

Cores can have a provider section that generates hdl code from a source description, rather than downloading from an external source. Examples of this can be found in the `logicore` and `coregen` providers here https://github.com/andrzej-r/fusesoc/tree/andrzej-r/fusesoc/provider and cores that uses this feature can be found here https://github.com/andrzej-r/orpsoc-cores/tree/nexys4ddr/systems/nexys4ddr/nexys4ddr_ddr2

Benefits of this method is that the result is cached, so that generation only need to happen once. It also reuses the existing provider infrastructure.

## Scripts as generators

Calling external scripts to do the generation avoids the need of adding code to FuseSoC for each generator. This however requrire that the scripts have access to enough information of FuseSoC internals to be able to do their job. An idea how to solve this is to provide an API to fetch properties from FuseSoC cores

Benefits of this method is that cores themselves can freely implement any logic. Main drawback is that it requires a shell script language (problem on windows for example) to work and that it can be tricky to properly integrate with FuseSoC

## Separate generator mechanism

Cores can add a section to their .core files to let FuseSoC know that they contain a generator. When FuseSoC parses the core libraries it will register all generators, so that other cores can use them, either via a separate command-line argument, or by adding a section to a top-level core to run the generator during simulation/build. Further info here https://github.com/olofk/fusesoc/issues/75

