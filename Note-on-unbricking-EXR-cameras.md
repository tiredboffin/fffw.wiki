This note covers **EXR, EXR Pro and EXR II** cameras with particular attention to a difference between the NAND and SD boot paths that is easy for agents to overlook when preparing recovery images.

## Boot ROM and boot sources

The boot ROM in EXR cameras can be read using tools such as `ff80` and has been available for analysis for a while. The boot ROM code is small enough to analyse manually without too much effort.

Its main job is to initialise the minimum hardware needed to boot, including DRAM and load the **stage0 loader** from permanent storage. It supports several types of storage, primarily NAND flash memory.

For recovery purposes, the interesting part is that the boot ROM also includes a path for loading code from a **FAT-formatted SD card** instead of NAND. When the camera is powered on with the SD boot key combination held down (typically Fn + back dial), it looks at the SD card and expects to find:

- Hardware configuration data,in `ffsys.bin`
- A stage0 loader in `ffboot.bin`

That stage0 loader can do something as simple as blink an LED (see the example code in `fffw/boot`) or it can reprogram NAND or run DOOM. This provides a possible recovery path for a camera bricked by a faulty firmware update.

## Possible recovery implementations

There are several ways to build recovery code (a loader) around this mechanism.

For example, I have an unpublished implementation (ffre) that directly programs one particular NAND chip through the EXR II NAND controller.

With help from agents, a more practical approach is to reuse the NAND-handling code in the normal firmware rather than reimplement it from scratch. 

- There has also been at least one successful experiment using the NAND programming function in the loaded firmware to selectively rewrite a single NAND block containing faulty code.

- Or the agents can create the loader directly from a patched standard firmware image (DAT file). The boot ROM loads it from SD and it then uses the standard firmware update functionality. 

But.

## An important difference between NAND and SD boot

The boot ROM contains the following code very early on:

```asm
800000e4  3c 01 9f e5    ldr    r0,[->fff88000]    ; = fff88000
800000e8  01 10 a0 e3    mov    r1,#0x1
800000ec  84 10 80 e5    str    r1,[r0,#0x84]      ; => fff88084
```

Or for brevity, in C:

```c
fff88000->x84_power_bits = 1;
```

Later, the boot ROM writes `0` to the same address, `0xfff88084`, on failure paths to power off the system after approximately 10,000 CPU cycles in the event of an unrecoverable error.

However, it is easy to miss that the boot ROM also writes to this register during _normal_ boot:

```c
fff88000->x84_power_bits = _ffsys->x10_bitmask & 1;
```

So if bit 0 at offset `0x10` in `ffsys` is clear, this writes `0` to the power-control register and the camera then powers off unless subsequent code writes `1` to that address in time. In the `ffsys` data stored in NAND and used by the NAND boot path, **this bit is clear**.

This appears to provide a fail-safe boot. If loading stage0 from NAND fails, the camera powers off rather than remaining in an unknown state.

That behaviour is obviously undesirable when booting from SD. Loading from SD is slower, especially when a generated stage0 loader is larger than a single sector. The camera may power off before the loader has finished loading and can write `1` to the register.

## Preparing the SD recovery image

**Set bit 0 of the byte at offset `0x10` in the SD image's `ffsys` configuration.** This makes the boot ROM write `1` to `0xfff88084`, allowing the SD loader time to finish loading and avoiding the premature power-off described above.

 tb