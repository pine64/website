---
title: "Switching your PineTime between InfiniTime and Wasp-os"
draft: false
menu:
  docs:
    title: "Switching InfiniTime and Wasp-os"
    parent: "PineTime/Software"
    identifier: "PineTime/Software/Switching_between_InfiniTime_and_Wasp-os"
    weight:
aliases:
  - /wiki/Switching_your_PineTime_between_InfiniTime_and_Wasp-os
---

{{< admonition type="warning" >}}
Use wasp-os 0.5 or later. PineTimes made since September 2024 ship with bootloader 1.0.1 and a new flash chip. The `reloader-factory.zip` of wasp-os 0.4 and older installs bootloader 1.0.0, which does not support that chip and leaves those watches unable to start. The reloader-factory package of wasp-os 0.5 installs bootloader 1.0.1, which supports both chips.
{{</ admonition >}}

## Introduction

Both InfiniTime and wasp-os are very cool OSes for the [PineTime](/documentation/PineTime) and many people will want to try both. This is possible, even with a sealed device!

Both use the same Nordic (legacy) DFU protocol for updating firmware over the air, but their Bluetooth stacks and bootloaders are different. That is why switching goes through the [reloader](https://github.com/wasp-os/wasp-reloader): a small program that replaces the bootloader, and is sent to the watch like a firmware update.

Flashing can be done with any of

* [wasptool](https://pypi.org/project/wasptool/), wasp-os's command line tool (Linux, macOS and Windows): run it with `uvx wasptool`
* [Gadgetbridge](https://www.gadgetbridge.org) (Android)
* [Amazfish](https://github.com/piggz/harbour-amazfish) (SailfishOS and Linux)
* [Siglo](https://github.com/alexr4535/siglo) (Linux desktop and PinePhone) (use the 'Manual OTA File' option)

Charge the watch fully before you start. Running out of power while the bootloader is replaced can brick a sealed watch.

This guide has been last updated for wasp-os 0.5.

## InfiniTime to wasp-os

With wasptool, wake the watch so that InfiniTime shows a watch face and run:

```sh
uvx wasptool update
```

wasptool downloads the reloader and wasp-os from [wasp-os.org/builds](https://wasp-os.org/builds/) and sends both. With another app, download `reloader-mcuboot-pinetime-<version>.zip` and `wasp-os-pinetime-<version>.zip` from [wasp-os.org/builds](https://wasp-os.org/builds/), then:

* Make sure the watch is running InfiniTime and can be found by your companion device (PC, phone, etc).
* Flash `reloader-mcuboot-pinetime-<version>.zip`.
* After flashing, the watch boots with the InfiniTime bootloader (large green pine cone), then shows the reloader (small blue pine cone that slowly turns white), and then starts the wasp-os bootloader, which shows a pine cone with an arrow and advertises as *PineDFU*.
* Flash `wasp-os-pinetime-<version>.zip`.
* Wasp-os should now boot. Enjoy!

See the [wasp-os installation guide](https://docs.wasp-os.org/install.html) for more.

## Wasp-os to InfiniTime

Download `reloader-factory-pinetime-<version>.zip` from [wasp-os.org/builds](https://wasp-os.org/builds/). It installs InfiniTime bootloader 1.0.1 and the InfiniTime 0.11.0 recovery firmware, from which you can install the latest InfiniTime.

* With wasptool, run `uvx wasptool ota reloader-factory-pinetime-<version>.zip` while wasp-os runs: wasptool restarts the watch into its bootloader first. With another app, hold the button until the pine cone with the arrow appears, and flash the zip to *PineDFU*.
* The reloader runs (small blue pine cone), then the InfiniTime bootloader starts the recovery firmware.
* Flash the [latest InfiniTime](https://github.com/InfiniTimeOrg/InfiniTime/releases) (`pinetime-mcuboot-app-dfu-<version>.zip`) with Gadgetbridge or another InfiniTime companion app. The recovery firmware is old, so this may take a second try.
* InfiniTime should now boot. Enjoy!

PineTimes with bootloader 1.0.2 (the newest batches, with a new display) end up with bootloader 1.0.1 this way. InfiniTime works with it; the bootloader's own logo may show rotated on the new display.
