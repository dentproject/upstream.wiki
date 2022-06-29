Official DENT upstream projects
===

## Linux kernel ONIE nvmem driver

#### Status

* Awaiting to execute contract between the LF and the Vendor
* Target completion date by December 31, 2022 

#### Parties

* Luka Perkov (PM)
* Steven Noble (DENT TSC Chair)
* Thomas Petazzoni (Vendor)
* Miquel Raynal (Vendor)
* Sridhar Rao (LF)

#### Goals

The DENT project is an open source network operating system utilizing the Linux Kernel, Switchdev, and other Linux based projects, hosted under the Linux Foundation.

As part of the specifications of its hardware requirements, ONIE requires the hardware platform to provide a non-volatile storage which contains vital product data assigned by the manufacturer. This non-volatile storage includes information such as the MAC address(es) allocated to the system, the serial number, the date of manufacturer, etc. The name of the EEPROM format specified here is TlvInfo, because the information contained in the non-volatile storage is found in TLVs, or Type Length and Value fields. The exact format of the information stored is specified in detail at https://opencomputeproject.github.io/onie/design-spec/hw_requirements.html.

In order to expose the information stored in this non-volatile storage in a standard way, a Linux kernel driver for the nvmem subsystem has been developed and attempted to be integrated in the official Linux kernel:

* First iteration in September 2020, https://lore.kernel.org/lkml/20200915124116.7196-1-vadym.kochan@plvision.eu/
* Second iteration on June 2021, https://lore.kernel.org/lkml/20210608190327.22071-1-vadym.kochan@plvision.eu/

From the projects' perspective, the benefits of getting the code accepted in the upstream Linux kernel include:

* Ensuring that it has reached the high quality standards required by the Linux community.
* Providing long-term maintenance, as the code will be part of all future Linux kernel releases.
* Making the code widely available: once in the official Linux kernel, all Linux distributions or embedded build systems will automatically benefit from the support for ONIE nvmem.
* Encouraging other contributors to further improve the proposed implementation.
* Promoting The DENT project as an active member of the Linux kernel ecosystem.
