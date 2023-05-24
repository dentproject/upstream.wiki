Official DENT upstream projects
===

## Linux kernel PoE support (in-progress)

#### Parties

* Luka Perkov (PM)
* Taskin Ucpinar (DENT TSC Chair)
* Thomas Petazzoni (Vendor)
* Kory Maincent (Vendor)
* Sridhar Rao (LF)

#### Goals

The DENT project is an open source network operating system utilizing the Linux Kernel, Switchdev, and other Linux based projects, hosted under the Linux Foundation.

Many network switches provide support for Power over Ethernet, conforming with one or several of IEEE 802.3af, IEEE 802.3at or IEEE 802.3bt. The switch acts as the PSE (power sourcing equiment), which is capable of delivering power to PDs (powered device) directly using the Ethernet cable.

From a hardware perspective on the switch side, Power over Ethernet support typically requires:

* A PoE controller IC, such as the Microchip PD69200. This chip is on one side connected to the main processor over I2C or UART for control, and on the other side using another serial bus (such as SPI) to one or several PoE managers.
* One or several PoE manager ICs, such as the Microchip PD69208T4, PD69204T4, or PD69208M, which are responsible for injecting power into the Ethernet wire based on the configuration provided by the PoE controller.

As of today, the official Linux kernel does not provide any solution to support Power over Ethernet: there is no kernel subsystem nor any user-space API defined. Due to this, vendors of network equipment implementing PoE implement vendor-specific solutions, which are costly to implement and maintain, and cause fragmentation in the industry as each network product comes with its own custom solution.

To address the industry challenge of supporting PoE in Linux, the DENT Upstream Working Group has proposed to fund the PoE implementation and here the project will be tracked.

## Linux kernel ONIE nvmem driver (completed)

#### Status

* Miquel Raynal started the effort on August 18, 2022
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

#### Status update - September 23, 2022

* Hardware setup is done by Bootlin, comparing the stock image with custom changes can be done efficiently on the Replica switch (tn48m).
* The Bootlin team is confident with the approach to take, there is indeed an ongoing series which brings support for NVMEM layouts, the NVMEM maintainer agreed that this approach would fit very well the purpose of the ONIE tlv table. Link to the series written by Michael Walle: https://lore.kernel.org/linux-arm-kernel/20220901221857.2600340-1-michael@walle.cc/
* Several topics regarding this implementation are being discussed on the mailing list, but nothing blocking so far.
* There is a working software prototype working on top of the previously mentioned series. This is still WIP, the CRC feature is not yet working and the overall code needs to be cleaned up for upstream submission.
* Aside of this proof of concept, the Marvell Ethernet driver has been updated to make use of the NVMEM cells exposed by the new driver and show the usefulness of this feature.
* Possible blocking points:
  * The bindings (how the layout is described and pointed at) require extra changes in an external project. The binding maintainers agreed with the change already, but this may delay a bit the overall acceptance of Michael's series which is a prerequisite for the ONIE tlv parser to be merged.
  * Michael's series is seen as a good step forward but it took him 2 years to settle the frame. The NVMEM maintainer said he was happy with the current version. Bootlin will try to help speeding up the process.

#### Status update - November 2, 2022

* Bootlin first submission upstream:
  https://lore.kernel.org/netdev/20221028092337.822840-4-miquel.raynal@bootlin.com/T/
* Feedback received mainly about the bindings, more work is needed on
  this side.

#### Status update - November 7, 2022

* Bootlin has made changes in the way NVMEM layouts can be described.
* New proposal with all the binding changes involved (including
  Michael Walle's changes adapted to fit the new description):
  https://lore.kernel.org/linux-arm-kernel/20221104163833.1289857-1-miquel.raynal@bootlin.com/T/#m79ffb4728bab07552844cdca6e50aa0afeedb800

#### Status update - November 21, 2022

* NVMEM-layout bindings accepted and merged
* Core nvmem series updated to fit the new bindings and sent upstream:
  (co-developed by Michael Walle and Bootlin)
  https://lore.kernel.org/linux-arm-kernel/20221118185118.1190044-1-michael@walle.cc/T/#mdf036567a48cbee12b51d7bc147a601997f3b607
* Prestera bindings and driver update ongoing:
  https://lore.kernel.org/linux-kernel/20221117215557.1277033-1-miquel.raynal@bootlin.com/T/#m380ba0219d05f22a826e9dcefb9d7ae07d7b1f6b

#### Status update - December 5, 2022

* The Prestera and MVPP2 changes to use the ONIE table have been merged: https://lore.kernel.org/lkml/166971661643.29836.9423706129492957108.git-patchwork-notify@kernel.org/

* The nvmem series has received a new minor comment which Michael Walle will fix: https://lore.kernel.org/lkml/202212030011.DQpDmsBb-lkp@intel.com/

#### Status update - January 8, 2023

* The effort has been completed and expected to land in Linux kernel 6.3, more information is available here: https://lists.dent.dev/g/upstream-wg/message/19

#### Status update - March 6, 2023

* GKH has nacked the series because the layouts cannot be compiled as modules
* Bootlin has made changes on top of Michael Walle's series to make this possible:
  https://lore.kernel.org/linux-kernel/20230301152239.531194-2-miquel.raynal@bootlin.com/T/#mc0d2d3118656ce98195f6adfd0a3657e53bca006
* Greg as acknowledged the changes
* Rob has requested changes

#### Status update - March 13, 2023

* First submission of the layouts series from Bootlin (taking over Michael Walle's patches):
  https://lore.kernel.org/linux-kernel/20230301152239.531194-2-miquel.raynal@bootlin.com/T/#mc0d2d3118656ce98195f6adfd0a3657e53bca006
* Second submission of the layouts series from Bootlin with additional changes:
  https://lore.kernel.org/linux-kernel/20230307165359.225361-1-miquel.raynal@bootlin.com/T/#mbae2198fe506f9e5d95809f90ada695bc69f3ce8

#### Status update - April 27, 2023

* The final series was sent to Linus to include and shall land in 6.4 kernel release https://lore.kernel.org/lkml/ZEqE4wCJDnMJbJRU@kroah.com/
