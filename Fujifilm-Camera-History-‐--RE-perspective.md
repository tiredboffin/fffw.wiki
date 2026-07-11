Based on [[CPU-and-OS-History-Table]]

## Prehistory

The Fujifilm Fujix DS-1P, developed in collaboration with Toshiba and released in 1988, is often considered the first “truly digital” camera. According to the [Digitalkamera Museum](https://www.digitalkameramuseum.de/en/cameras/item/fujix-ds-1p-3), it used an SRAM battery-powered card. Similarly, the follow-up Fujix DS-X, released in 1989, and Fujix DS-100, released in 1991, also used battery-powered memory cards.

I think the Fujix DS-100 is probably the earliest camera that is realistically available for reverse engineering. In practice, however, it is too rare and the earliest Fujifilm digital camera that can still occasionally be found on eBay is perhaps the Fujix DS-200F from 1993.

Another interesting early line is the Nikon-co-branded [Fujix DS-5xx series](https://camera-wiki.org/wiki/Nikon_E2/E3), developed between 1994 and 1998. In these cameras, Fujifilm supplied the digital “brains,” integrating them into what was essentially a film-era Nikon SLR body.

Clip-it was another brand used for Fujifilm digital pocket cameras in 1996–1998,  the Clip-it DS-8 was also rebadged as the Apple QuickTake 200.

In general, very little is known about the hardware and firmware of these early cameras and they are not very practical reverse-engineering targets today. Locating both the firmware and working hardware that still functions is extremely difficult, if not impossible. Even DPReview’s [Fujifilm timeline](https://www.dpreview.com/products/timeline?year=all&brand=Fujifilm&category=cameras) starts only with the 1998 Fujix DS-300.

The earliest cameras I have managed to obtain so far are the Clip-it DS-7 from 1996 and the Clip-it DS-10 (also known as DX10) from 1997. However, I have not yet had time to analyze these cameras so I do not yet know what CPU or RTOS they used.

To my knowledge, the first Fujifilm camera to mention the CPU model and be marketed as using a new "RISC CPU" was the Clip-it 50, also known as the DX-8, announced in May 1998. It was soon followed by the MX-500, MX-600 Zoom, MX-2700, MX-1500 and, in May 1999, the “Dual RISC CPU” MX-2900.

These cameras used Fujifilm Image Processor SoC and a _separate_ M32R/D core based SoC -- and the MX-2900 even had two of them -- an off the shelf Mitsubishi 32-bit "microcomputer", the M32000D4BFP-80 chip, with a 16-bit data bus and 2 or 4 MB of fast internal DRAM.

## Ancient History (2000-2010)

In January 2000, Fujifilm introduced the FinePix brand, including the FinePix S1 Pro. It was based on a Nikon F-mount film SLR body, but fitted with an APS-C (!) first-generation SuperCCD sensor design.

Leaked service manuals for this generation of FinePix cameras, including the S1 Pro, 4900Z, 6800Z, 6900Z, and others, often include detailed schematics that reference a main chip labeled FF4125. 

Firmware updates for these cameras were typically performed through Fujifilm service centers rather than released publicly, leaving little material available for reverse engineering. However, NOR flash dumps that I obtained from several early FF4125-based cameras contain embedded strings indicating that they used a Mitsubishi Electric M32Rx processor -- an enhanced derivative of the M32R/D used in the earlier MX-series models, with additional instructions and a full 32-bit data path -- and ran the pSOS+ real-time operating system from Integrated Systems, Inc. FF4125 also appears to have been Fujifilm’s first chip to integrate the image processor and CPU core into a single device. As far as I know, this is the earliest directly verifiable evidence of the CPU and the operating system used in Fujifilm digital cameras.

For the later generation of cameras  -- FinePix S2 Pro, FinePix S601Z and Finepix S602Z, all announced in January 2002 -- the firmware, was reportedly leaked by a Fujifilm support employee [long ago](https://www.dpreview.com/forums/threads/s602-new-firmware.430068/) and it was distributed in [S-record format](https://en.wikipedia.org/wiki/Motorola_S-record) to service centers. 

The ultra-compact line of the time -- the FinePix F401 from 2002 and the F410 early 2003 both based on Fuji MD2315 SoC (Fujifilm Micro Devices?) -- based on the recent NOR flash dumps also ran the (slightly different version of) pSOS+ RTOS but and included NEC/Renesas V850E core.

Another firmware leak comes from the FinePix S7000, announced in July 2003. String analysis indicates that it runs on a MIPS64-based Toshiba TX49 processor together with the VxWorks 5.5 RTOS from Wind River. Several later models, including the FinePix S3 Pro and S5100, appear to follow the same design path, using the TX49 family and the same VxWorks 5.5 RTOS.

More detailed Ghidra analysis of the S7000 firmware shows that most of the system software hides the underlying [VxWorks 5.5 API](https://prex.jlab.org/wiki/images/8/86/Vxworks_programmers_guide5.5.pdf) behind a higher-level “FF RTOS” interface. This layer presents a unified system API and effectively acts as the camera’s kernel-level RTOS abstraction. Some form of this “FF API” persists even in much later generations, up to the X-Processor 5 cameras.

The pSOS+-based S602Z/S2 Pro firmware does not contain this FF RTOS abstraction layer, suggesting that the layer was introduced during the transition to VxWorks 5.5. One possible explanation is that Wind River's acquisition of Integrated Systems and subsequent discontinuation of pSOS+ prompted Fujifilm to add the layer to ease migration to different RTOS - first to WindRiver's own VxWorks and later around 2005 Fujifilm ported the FF RTOS API to run on top of the µITRON 4.0, when the company adopted the [Norti MiSPO RTOS](http://www.mispo.co.jp/document/no4guide.pdf) first on M32R (for e.g. A330, Feb 2004) then on MIPS64 (for e.g. FinePix F10, February 2005) and eventually on a single-core [ARM1136F-S](https://en.wikipedia.org/wiki/ARM11) (FinePix F30, February 2006).

Fujifilm's _in-house_ camera platform continued to use single-core ARM systems running the Norti RTOS kernel, wrapped in the FF RTOS API, up until 2010. 

From a reverse-engineering perspective, pSOS+ and VxWorks 5.5 based cameras I think are a somewhat exotic targets. Although [pSOS+](https://manualzilla.com/doc/5780678/psosystem-system-calls) and [VxWorks 5.5](https://bitsavers.org/pdf/windRiver/VxWorks-5.5/DOC-14604-ND-00_OS_Libraries_API_Reference_200206.pdf) are well documented (with some public [code](https://edelivery.windriver.com/release/vxworks/vxworks-5.5.1/source/GCC2.9.6_VxWorks5.5.1.zip)) and MIPS64 ABI is well supported by Ghidra (the same cannot be said for the ancient [m32r](https://github.com/tiredboffin/ghidra-m32r) and [V850](https://github.com/tiredboffin/ghidra-v850-fuji) though), only 2 Fujifilm models (S3 Pro and S710) have publicly available firmware for analysis. On the other hand, there is a special joy in reversing ancient architectures -- dead or dying CPUs and operating systems. It has little practical value, but offers a quiet satisfaction, like repairing an old VHS player to watch long-forgotten tapes.

Firmware for more modern cameras running Norti RTOS is more widely available. Three models use Norti on MIPS64, more than ten models run Norti RTOS on ARM, and one model, the F440, uses M32R (though I cannot say much about that one yet).

##  Classical Antiquity (2010-2016)

With the launch of the X100 in September 2010, Fujifilm introduced a new, more capable "EXR Processor" SoC built around a dual-core ARM Cortex-R4F and an unidentified dual-kernel µITRON-like real-time operating system. The FF RTOS API was ported to this new dual-processor RTOS while keeping the same API.

_Note_: Dual-processor µITRON and shared memory Cortex-R4 systems are not standard, and the SoC has other unique characteristics. For more details, see [EXR Processor](https://github.com/tiredboffin/fffw/wiki/EXR-Processor-Family)

The ARMv7-R-based CPU lacks an MMU (of ARM1136), instead implementing the simpler, potentially faster [ARM Protected Memory System Architecture](https://developer.arm.com/documentation/den0042/a/The-Memory-Protection-Unit). This architecture makes "EXR Processor" cameras somewhat more accessible for reverse engineering due to the absence of address translation, also making them easier to exploit.

In 2012, the original "EXR Processor" SoC was upgraded to the "EXR Pro Processor" design, first seen in the X-E1 and X-Pro1 models. This update added an image processing co-processor as a standalone module while retaining the original "EXR Processor" as the primary SoC.

A new "EXR II Processor" SoC was introduced in 2013, integrating the image co-processor and EXR Processor into a single module. The X100S was the first X-series camera based on this new SoC. Fujifilm continued using the "EXR II Processor" SoC until 2016 X-E2s.

In total, there are over 20 cameras based on the "EXR", "EXR Pro" and "EXR II" processors. While they vary in hardware -- sensor size, resolution, EEPROM chips, and DRAM -- they share most key many elements, for e.g. the boot ROM, kernel loader, RTOS, and significant portions of application code. From a reverse-engineering standpoint, they are quite similar, allowing most techniques and tools to be applied across all "EXR*" cameras with minimal modifications (for e.g. to support compressed segments).

## Middle ages (2016-2021)

With the X100F, Fujifilm introduced the "X Processor Pro" SoC, based on a dual-core ARM Cortex-A7 architecture running the ThreadX SMP RTOS. The kernel also implements  µITRON as a layer on top of ThreadX API.

From a reverse-engineering standpoint, the use of a standard GIC interrupt controller, a conventional SMP design, and the public availability of ThreadX source code make it significantly easier to follow the structure and logic of Fujifilm’s low-level subsystems. Fujifilm maintained the same abstraction layer  -- the FF RTOS API  -- between the RTOS and the application layer, allowing insights from “X-Processor Pro” cameras to be applied to  analysis of earlier “EXR” models. Studying newer cameras can reveal details about older ones -- and vice versa.

With the X-T3, the "X Processor Pro" was upgraded to the "X Processor 4," featuring a quad-core ARM Cortex-A7 and FPU. However, from a reverse-engineering perspective, it appears quite similar to the "X Processor Pro."

Firmware for cameras equipped with IBIS (X-H1, X-T4, X-S10, GFX100, etc.) includes Thumb-2–based code that runs on a dedicated module responsible for controlling IBIS operation and coordinating it with the lens stabilization system (OIS).

The GFX100 (September 2018) introduced a new Linux subsystem for the networking stack (including support for 5 GHz Wi-Fi), and this setup later became standard in X-Processor 5–based systems. This Linux subsystem is bundled into a single firmware file alongside the “normal” firmware. Linux is booted on one of the four ARM cores by an FF RTOS task.

## Parallel History (2007-2020)

Fujifilm has worked with several different ODM vendors over the years, creating a remarkable zoo of camera designs from a reverse-engineering perspective. Many models appear to have been developed -- and likely manufactured -- by Sanyo’s Xacti division, as they use Sanyo’s EV1 and EV2 main SoCs. These models are ARM-based; however, there are also Fujifilm-branded cameras built on Altek, Zoran, Ability and perhaps other platforms that feature ARCompact, MIPS and more exotic CPU architectures.

These same ODMs supplied designs for other manufacturers too --  Nikon, Kodak, Olympus, Panasonic etc -- particularly for their lower-end compact lines. From a reversing perspective, if these cameras are of any interest, it might make more sense to group reversing efforts by ODM vendor rather than by brand. For example, this [hack](https://chdk.setepontos.com/index.php?topic=6484.msg87768#msg87768) equally applies to  many Altek based cameras (for e.g. Finepix AV200, Nikon Coolpix L23 etc).

I think the most interesting “non-Fujifilm” Fujifilm-branded cameras are _interchangeable-lens_ cameras released in 2016–2020 (X-A3+, XA10+, XF10 and X-T100+) , all continuing to use the [Xacti design](https://www.fujirumors.com/fujifilm-outsourced-development-x-line-rd-needed-fujifilm-gfx/) (now Xacti Corporation, not Sanyo DI Solutions). To my knowledge, these cameras have not yet been thoroughly analyzed, and it remains unclear how much -- if anything -- they share with Fujifilm’s true in-house camera designs.

## Modern History (2022-2025)

The new "X Processor 5" SoC was first introduced in the X-T5 camera. This SoC is based on a quad-core ARM Cortex-A53 and runs the ThreadX SMP ARM64 RTOS, with Linux handling network stack and also some network-related tasks (for example,  frameio, ftp transfers etc).

The firmware includes references to the [CEVA XM6 IP](https://www.ceva-ip.com/product/ceva-xm6/), which is likely the engine behind subject auto-detection.

Reverse engineering the "X Processor 5" is quite similar to working with the "X Processor 4" though it requires adjustments for 64-bit addressing and RAM mapping of all devices is different.

With recent updates, Fujifilm signed firmware images of X Processor 5 cameras with ECDSA -- likely to comply with the [EU RED requirements](https://www.etsi.org/deliver/etsi_en/303600_303699/303645/03.01.03_60/en_303645v030103p.pdf), which took effect in 2025 and mandate protection against unauthorized or malicious firmware modifications. As a side effect, this also blocks the only known method of firmware downgrading -- based on header modification -- since the firmware header is now included in the signed data. 

