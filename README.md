# Xiaomi Poco X3 NFC (surya) Custom Kernel

[![Total Downloads](https://img.shields.io/github/downloads/Michikoextv2/CI-SuperPotato/total?style=for-the-badge&label=Total%20Downloads)](https://github.com/Michikoextv2/CI-SuperPotato/releases)
[![Total Views](https://gitviews.com/repo/Michikoextv2/CI-SuperPotato.svg?label=Total%20Views)](https://github.com/Michikoextv2/CI-SuperPotato)

This repository contains the custom kernel source code and releases for the Xiaomi Poco X3 NFC (device codename: surya). 

## Overview

This kernel is built with a focus on stability and efficiency while maintaining balanced performance. It is designed to work reliably across AOSP-based ROMs, MIUI, HyperOS, and other ported distributions.

## Supported Devices

| Device | Codename |
|---|---|
| Xiaomi POCO X3 NFC | `surya` |
| Xiaomi POCO X3 | `karna` |

## Kernel Variants

This project provides two distinct kernel variants built from different base sources to accommodate various ROM requirements:

* **SuperPotato**
  * **Base:** Rethinking
  * **Description:** Built upon the rethinking kernel tree.
 
## ROM Compatibility

| ROM Type | Status |
|---|---|
| AOSP-based ROMs | Supported |
| MIUI | Supported |
| HyperOS | Supported |
| Ported ROMs | Supported |

## Flashing Instructions

1. Reboot the device into a custom recovery.
2. Flash the selected kernel `.zip` package (SuperPotato).
3. Reboot the system.

*Note: It is highly recommended to back up your current `boot` and `dtbo` partitions before flashing.*

## Credits and Acknowledgments

* [Cilok-LAB](https://github.com/Cilok-LAB) for the rethinking kernel base.
* All open-source contributors and testers.
