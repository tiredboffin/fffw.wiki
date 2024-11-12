The SoCs used in many Fujifilm cameras between 2010 and 2015 can generally be grouped under the "EXR Processor" series. While these processors developed more powerful image processing capabilities (DSP) over time, they retained the same CPU architecture. This makes them quite similar from a reverse-engineering perspective.

The processors in the proposed group are:

| Processor Name | CPU | SoC Marking|
|----------------------------|---|--|
|EXR Processor|Dual(?) ARM Cortex-R4F|FF4224|
|EXR Processor Pro|Dual ARM Cortex-R4F|FF4224, co-processor FF4226|
|EXR Processor II|Dual Cortex-R4F|FF4227|

The FF4226 module was initially introduced in the X-Pro1

![[Pasted image 20241112224546.png]]

Based on the snippet from the X-Pro1 schematic diagram, the module appears to correspond to the "Co-Pro" block (highlighted in red) placed between the sensor and the main SoC (highlighted in blue). Both the module and the "Co-Pro" block are linked to two 1Gb DDR2 SDRAM modules, confirming the match.

![[Pasted image 20241112230211.png]]

Starting with the X100S EXR Processor II, the "co-processor" functionality was likely (TBC) integrated into the single-chip module FF4427 first introduced in X100S camera.

#### Inconsistencies

- On the X-E2, the CPU0 returns a Main ID Register value of `0x411FC144`, which clearly identifies it as a ARM Cortex-R4. The ARM Cortex-R4 is typically designed for **single-core** implementations. Although it supports features like **lock-step operation**—where two cores run in tandem for fault tolerance—this is distinct from a conventional multi-core setup where each core operates independently. However, the EXR Processor Pro and EXR II firmware includes code that strongly indicates simultaneous execution on two ARM CPUs, each running its own instance of the RTOS kernel.

- The XPro-1 schematic diagram shows an ARM1136J-S CPU, which is likely a copy-paste error.

