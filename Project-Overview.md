# 1. Overview

## 1.1. Scope
Scope of this project is creating a Linux character driver and ioctl for TTL 1602A LCD Display component.

![Overview](https://github.com/cu-ecen-aeld/final-project-orcun-gokbulut/blob/main/wiki/final-project.png)

## 1.2. Purpose
Purpose of the project is learning intricacies of communicating with external device in kernel without using a bus driver. Since 1602A is relatively slow device it does not need extra circuitry for interfacing and it seems to be controllable with non-realtime kernel (I hope so).

## 1.3 Goals
Goals of this project are listed bellow;
* Using Raspberry PI GPIO pins as parallel interface and establishing duplex communications with 1602A.
* Creating a breadboard circuit to drive 1602A component.
* A character device that is used for printing out subset of ascii text.
* Creating ioctl interfaces to access additional functionalities of the 1602A component.
* Creating user space utilities for configuring kernel driver and accessing extra functionality.


# 2. Target Build System
* Yocto shall be used as build system for the target hardware image.

# 3. Hardware Platform
* Raspberry Pi 4 Model B 4gb shall be target hardware for driver development and utility software. [Raspberry PI Model B Product Brief](https://datasheets.raspberrypi.com/rpi4/raspberry-pi-4-product-brief.pdf)
* 1602A LCD Display component shall be the target device that would be controlled by driver which is going to be developed. [1602A Datasheet](https://www.openhacks.com/uploadsproductos/eone-1602a1.pdf)
* Various circuit components and COTS logic level shifters shall be used. [TXS0108e Datasheet](https://www.ti.com/lit/ds/symlink/txs0108e.pdf)
* One or more breadboards shall be used as circuit board.
* Personally bought hardware and components shall be used for development and testing for this project.

# 4. Open Source Projects Used
* No extra open source software or middle-ware shall be used other than yocto provided.

# 5. Previously Discussed Content
* Brand new project source code structure shall be formed from scratch.

# 6. New Content
N/A

# 7. Shared Material
N/A

# 8. Source Code Organization
* All source code (firmware, driver, utility programs, etc) related to this project shall be contained in a single repository.
* URL of the repository shall be [https://github.com/orcun-gokbulut/final-project-orcun-gokbulut](https://github.com/orcun-gokbulut/final-project-orcun-gokbulut).

# 9. Team project members:
* Yigit Orcun Gokbult - Sole Developer

# 10. Schedule Page
[Schedule Page](https://github.com/users/orcun-gokbulut/projects/7)