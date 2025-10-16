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

#### Milestone 1: minimal PoE support

 * Features
    * A minimal generic PoE subsystem in the Linux kernel, exposing a simple netlink based user-space interface that allows to enable/disable PoE on PSE ports, to read the status of PSE ports, and to read the hardware/software version from the PSE controller
   * A corresponding minimal PD69200 driver implementing the hardware-specific parts needed to offer the minimal features described in the above item.
   * A minimal driver for the TI TPS23811 PoE controller
   * Changes to ethtool to be able to enable/disable PoE, read the status of PSE ports, and read the hardware/software version from the PSE controller.
   * Documentation of the netlink interface, in the appropriate format/location ex- pected by the Linux kernel community.

 * Status
   * Kernel side: **completed**, is in linux master, will be in Linux 6.10
   * User-space side: **completed**, is in `ethtool` 6.9

 * Patch series iterations
   * [Version 1](https://lore.kernel.org/all/20231116-feature_poe-v1-0-be48044bf249@bootlin.com), November 16, 2023
   * [Version 2](https://lore.kernel.org/all/20231201-feature_poe-v2-0-56d8cac607fa@bootlin.com), December 1, 2023
   * [Version 3](https://lore.kernel.org/all/20240208-feature_poe-v3-0-531d2674469e@bootlin.com), February 8, 2024
   * [Version 4](https://lore.kernel.org/all/20240215-feature_poe-v4-0-35bb4c23266c@bootlin.com), February 15, 2024
   * [Version 5](https://lore.kernel.org/all/20240227-feature_poe-v5-0-28f0aa48246d@bootlin.com), February 27, 2024
   * [Version 6](https://lore.kernel.org/all/20240326-feature_poe-v6-0-c1011b6ea1cb@bootlin.com), March 26, 2024
   * [Version 7](https://lore.kernel.org/all/20240409-feature_poe-v7-0-11e38efd4dee@bootlin.com), April 9, 2024
   * [Version 8](https://lore.kernel.org/all/20240414-feature_poe-v8-0-e4bf1e860da5@bootlin.com), April 14, 2024
   * [Version 9](https://lore.kernel.org/all/20240417-feature_poe-v9-0-242293fd1900@bootlin.com), April 17, 2024, **merged**

 * Kernel commits
    * [regulator: core: Propagate the regulator state in case of exclusive get](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e4ead3cdfd798092288f3a06b405cf98ded6fa10)
    * [MAINTAINERS: net: Add Oleksij to pse-pd maintainers](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=57f73805b99d3b454be87d405cc473b8feb84a1a)
    * [of: property: Add fw_devlink support for pse parent](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=93c0d8c0ac309cc927c0b5e9a52af4c954d66da5)
    * [net: pse-pd: Rectify and adapt the naming of admin_cotrol member of struct pse_control_config](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b010bf72da5ada39f4e722fa28d4275df8673229)
    * [ethtool: Expand Ethernet Power Equipment with c33 (PoE) alongside PoDL](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b58be8db6327b21e0c7fbee559b8eb47f5110efe)
    * [net: pse-pd: Introduce PSE types enumeration](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=47e0dd53c5eb9dab66689592523f31ea39fc32fa)
    * [net: ethtool: pse-pd: Expand pse commands with the PSE PoE interface](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4d18e3ddf427d93a2895a1c9d61477e1f1726cad)
    * [netlink: specs: Modify pse attribute prefix](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=57b30d2a5475eb837fe1124f15f93a2a230c7bf3)
    * [netlink: specs: Expand the pse netlink command with PoE interface](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f8586411e40ea8152c7a030e4f1d9bd9005e2628)
    * [MAINTAINERS: Add myself to pse networking maintainer](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=edd79f084ad40991c28341ae07c9f429fac799aa)
    * [net: pse-pd: Add support for PSE PIs](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9be9567a7c59b7314ea776f56945fe3fc28efe99)
    * [dt-bindings: net: pse-pd: Add another way of describing several PSE PIs](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=b17181a88fb90d7eab51ab7576e8985cc2a8d1bc)
    * [net: pse-pd: Add support for setup_pi_matrix callback](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=29e28d1d7a16a3f6dba55c1df5cc6e0f9edf3017)
    * [net: pse-pd: Use regulator framework within PSE framework](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=d83e13761d5b0568376963729abcccf6de5a43ba)
    * [dt-bindings: net: pse-pd: Add bindings for PD692x0 PSE controller](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9c1de033afad216d02fb4efec22d40dd000e72c2)
    * [net: pse-pd: Add PD692x0 PSE controller driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=9a993845189004a923b78d0df643e47970147337)
    * [dt-bindings: net: pse-pd: Add bindings for TPS23881 PSE controller](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f562202fedadacdd39f954a371259c2d820aa9b4)
    * [net: pse-pd: Add TI TPS23881 PSE controller driver](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=20e6d190ffe1c8922500d7a4b21bb7fbc703d712)
    * [net: pse-pd: pse_core: Add missing kdoc return description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fb1676ed71144d09afabcfe8925736d32bb02cb0)
    * [net: pse-pd: pse_core: Fix pse regulator type](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=326f442784c27da7ea91907d668bb192f1650f71)
    * [net: pse-pd: Kconfig: Add missing Regulator API dependency](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2fa809b90617817fec2802c7cfaeb2c66fd04c2b)
    * [net: pse-pd: Use EOPNOTSUPP error code instead of ENOTSUPP](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=144ba8580bcb82b2686c3d1a043299d844b9a682)
    * [net: pse-pd: Kconfig: Fix missing firmware loader config select](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7eadf50095bc35c0e17e66cab617a934888edc20)
    * [netlink: specs: Fix pse-set command attributes](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=42354e3c3150cf886457f3354af0acefc56b53a2)


 * `ethtool` commits
   * [ethtool: pse-pd: Add support for Power over Ethernet (clause 33)](https://git.kernel.org/pub/scm/network/ethtool/ethtool.git/commit/?id=b2346ce2616aa4144dafca0847d39d861463d4ea)

#### Milestone 2: improved power capabilities

 * Features
   * PSE ports can be configured to set the power limit
   * PoE power limit can be read from PSE ports
   * PoE current power/voltage can be read from PSE ports
   * PoE class can be read from PSE ports
   * PoE fail or off reason can be read from PSE ports.

 * Status
   * Kernel side: **completed**, is in Linux 6.11
   * User-space side: **completed**, will be in upcoming ethtool 6.12

 * Patch series iterations for the kernel side
   * [Version 1](https://lore.kernel.org/all/20240529-feature_poe_power_cap-v1-0-0c4b1d5953b8@bootlin.com), May 29, 2024
   * [Version 2](https://lore.kernel.org/all/20240607-feature_poe_power_cap-v2-0-c03c2deb83ab@bootlin.com), Jun 7, 2024
   * [Version 3](https://lore.kernel.org/all/20240614-feature_poe_power_cap-v3-0-a26784e78311@bootlin.com), Jun 14, 2024
   * [Version 4](https://lore.kernel.org/all/20240625-feature_poe_power_cap-v4-0-b0813aad57d5@bootlin.com), Jun 25, 2024
   * [Version 5](https://lore.kernel.org/all/20240628-feature_poe_power_cap-v5-0-5e1375d3817a@bootlin.com), Jun 28, 2024
   * [Version 6](https://lore.kernel.org/all/20240704-feature_poe_power_cap-v6-0-320003204264@bootlin.com), July 4, 2024, **merged**

 * Kernel commits
   * [net: ethtool: pse-pd: Expand C33 PSE status with class, power and extended state](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=e46296002113b4556baffd5dc68c4f9e22dae13a)
   * [netlink: specs: Expand the PSE netlink command with C33 new features](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=c8149739af864227485abe4f79184c25a601211f)
   * [net: pse-pd: pd692x0: Expand ethtool status message](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=ae37dc574259f2750e9e2666591b752678fcd7cc)
   * [net: pse-pd: Add new power limit get and set c33 features](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=4a83abcef5f4f36be4e04ba18edd64226f6f4a19)
   * [net: ethtool: Add new power limit get and set features](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=30d7b6727724ce3729f2cb5b8be985d2d1931d2b)
   * [netlink: specs: Expand the PSE netlink command with C33 pw-limit attributes](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=dac3de193095a0cb579e5d31c237e3e447e4a9b6)
   * [net: pse-pd: pd692x0: Enhance with new current limit and voltage read callbacks](https://git.kernel.org/pub/scm/linux/kernel/git/netdev/net-next.git/commit/?id=a87e699c9d3315f2253626c8c66e75dec1e551b7)

 * Patch series iterations for the user-space ethtool side
   * [Version 1](https://lore.kernel.org/all/20240912-feature_poe_power_cap-v1-0-499e3dd996d7@bootlin.com), Sep 12, 2024
   * [Version 2](https://lore.kernel.org/all/20241007-feature_poe_power_cap-v2-0-cbd1aa1064df@bootlin.com), Oct 7, 2024, **merged**

 * ethtool commits
   * [ethtool: pse-pd: Expand C33 PSE with several new features](https://git.kernel.org/pub/scm/network/ethtool/ethtool.git/commit/?id=2d451b165afa)
   * [ethtool.8: Add documentation for new C33 PSE features](https://git.kernel.org/pub/scm/network/ethtool/ethtool.git/commit/?id=f64d352479fd)

#### Milestone 3: port priority

 * Features
   * PSE ports can be configured to set the priority
   * PoE priority can be read from the PoE controller

 * Status
   * Kernel side: **completed**, is in Linux 6.17
   * User-space side: **completed**, merged in the master branch, not yet in a release

 * Patch series iterations for the kernel side
   * [Version 1](https://lore.kernel.org/all/20241002-feature_poe_port_prio-v1-0-787054f74ed5@bootlin.com/), Oct 2, 2024
   * [Version 2](https://lore.kernel.org/all/20241030-feature_poe_port_prio-v2-0-9559622ee47a@bootlin.com/), Oct 30, 2024
   * [Version 3](https://lore.kernel.org/netdev/20241121-feature_poe_port_prio-v3-0-83299fa6967c@bootlin.com/), Nov 21, 2024
   * [Version 4](https://lore.kernel.org/netdev/20250103-feature_poe_port_prio-v4-0-dc91a3c0c187@bootlin.com/), Jan 3, 2025
   * This version 4 has gotten too large (27 patches), so the
     community asked to split into small series, which follow below
   * [Version 1: Arrange PSE core and update TPS23881 driver](https://lore.kernel.org/netdev/20250104-b4-feature_poe_arrange-v1-0-92f804bd74ed@bootlin.com/), Jan 4, 2025
   * [Version 2: Arrange PSE core and update TPS23881 driver](https://lore.kernel.org/netdev/20250109-b4-feature_poe_arrange-v2-0-55ded947b510@bootlin.com/), Jan 9, 2025
   * [Version 3: Arrange PSE core and update TPS23881 driver](https://lore.kernel.org/netdev/20250110-b4-feature_poe_arrange-v3-0-142279aedb94@bootlin.com/), Jan 10, 2025, **merged**
   * [Version 1: Add support for power budget](https://lore.kernel.org/all/20250113-feature_regulator_pw_budget-v1-0-01e1d95c2015@bootlin.com/), Jan 13, 2025
   * [Version 2: Add support for power budget](https://lore.kernel.org/all/20250115-feature_regulator_pw_budget-v2-0-0a44b949e6bc@bootlin.com/), Jan 15, 2025, **merged**
   * As the series *Add support for power budget* has been merged, we
     then went back to the original series, and restarted after
     version 4.
   * [Version 5: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250218-feature_poe_port_prio-v5-0-3da486e5fd64@bootlin.com/), Feb 18, 2025
   * [Version 6: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250304-feature_poe_port_prio-v6-0-3dc0c5ebaf32@bootlin.com/), Mar 4, 2025
   * [Version 7: Add support for PSE budget evaluation strategy](https://lore.kernel.org/all/20250408-feature_poe_port_prio-v7-0-9f5fc9e329cd@bootlin.com/), April 8, 2025
   * [Version 8: Add support for PSE budget evaluation strategy](https://lore.kernel.org/all/20250416-feature_poe_port_prio-v8-0-446c39dc3738@bootlin.com/), April 16, 2025
   * [Version 9: Add support for PSE budget evaluation strategy](https://lore.kernel.org/all/20250422-feature_poe_port_prio-v9-0-417fc007572d@bootlin.com), April 22, 2025
   * [Version 10: Add support for PSE budget evaluation strategy](https://lore.kernel.org/all/20250506-feature_poe_port_prio-v10-0-55679a4895f9@bootlin.com/), May 6, 2025
   * [Version 11: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250520-feature_poe_port_prio-v11-0-bbaf447e1b28@bootlin.com/), May 20, 2025
   * [Version 12: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250524-feature_poe_port_prio-v12-0-d65fd61df7a7@bootlin.com/), May 24, 2025
   * [Version 13: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250610-feature_poe_port_prio-v13-0-c5edc16b9ee2@bootlin.com/), June 10, 2025
   * [Version 14: Add support for PSE budget evaluation strategy](https://lore.kernel.org/netdev/20250617-feature_poe_port_prio-v14-0-78a1a645e2ee@bootlin.com/), June 17, 2025, **merged**

 * Patch series iterations on the `ethtool` side
   * [Version 1: Add support for PSE priority feature](https://lore.kernel.org/all/20250620-b4-feature_poe_pw_budget-v1-0-0bdb7d2b9c8f@bootlin.com/), June 20, 2025
   * [Version 2: Add support for PSE priority feature and PSE event monitoring](https://lore.kernel.org/all/20250813-b4-feature_poe_pw_budget-v2-0-0bef6bfcc708@bootlin.com/), August 13, 2025
   * [Version 3: Add support for PSE priority feature and PSE event monitoring](https://lore.kernel.org/all/20250820-b4-feature_poe_pw_budget-v3-0-c3d57362c086@bootlin.com/), August 20, 2025, **merged**

 * Kernel commits
   * [net: pse-pd: Remove unused pse_ethtool_get_pw_limit function declaration](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=514dcf78afe6b99fba5e885be295356856dd424b)
   * [net: pse-pd: Avoid setting max_uA in regulator constraints](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=675d0e3cacc3ae7c29294a5f6a820187f862ad8b)
   * [net: pse-pd: Add power limit check](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=6e56a6d47a7fad705a1a1d088237b0858c01a770)
   * [net: pse-pd: tps23881: Simplify function returns by removing redundant checks](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=0b567519d1152de52b29b2da2c47aa0f39a46266)
   * [net: pse-pd: tps23881: Use helpers to calculate bit offset for a channel](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4c2bab507eb7edc8e497e91b9b7f05d76d7e32bb)
   * [net: pse-pd: tps23881: Add missing configuration register after disable](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f3cb3c7bea0c08e821d8e9dfd2f96acd1db7c24e)
   * [net: pse-pd: Use power limit at driver side instead of current limit](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=e0a5e2bba38aa61a900934b45d6e846e0a6d7524)
   * [net: pse-pd: Split ethtool_get_status into multiple callbacks](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=3e9dbfec499807767d03592ebdf19d9c15fd495b)
   * [net: pse-pd: Remove is_enabled callback from drivers](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=4640a1f0d8f2246f34d6e74330d7e7d2cf75605b)
   * [net: pse-pd: tps23881: Add support for power limit and measurement features](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7f076ce3f17334964590c2cce49a02c0851c099a)
   * [net: pse-pd: Fix missing PI of_node description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=10276f3e1c7e7f5de9f0bba58f8a849cb195253d)
   * [net: pse-pd: Clean ethtool header of PSE structures](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=5385f1e1923ca8131eb143567d509b101a344e06)
   * [regulator: Add support for power budget](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=42d7c87b4e1251f36eceac987e74623e7cda8577)
   * [regulator: dt-bindings: Add regulator-power-budget-milliwatt property](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=367a8200a91025289f9664e468fbc2b67c95e70e)
   * [net: pse-pd: Introduce attached_phydev to pse control](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fa2f0454174c2f33005f5a6e6f70c7160a15b2a1)
   * [net: pse-pd: Add support for reporting events](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=fc0e6db30941a66e284b8516b82356f97f31061d)
   * [net: pse-pd: tps23881: Add support for PSE events and interrupts](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=f5e7aecaa4efcd4c85477b6a62f94fea668031db)
   * [net: pse-pd: Add support for PSE power domains](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=50f8b341d26826aa5fdccb8f497fbff2500934b3)
   * [net: ethtool: Add support for new power domains index description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1176978ed851952652ddea3685e2f71a0e5d61ff)
   * [net: pse-pd: Add helper to report hardware enable status of the PI](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=c394e757dedd9cf947f9ac470d615d28fd2b07d1)
   * [net: pse-pd: Add support for budget evaluation strategies](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=ffef61d6d27374542f1bce4452200d9bdd2e1edd)
   * [net: ethtool: Add PSE port priority support feature](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=eeb0c8f72f49a21984981188404cfd3700edbaff)
   * [net: pse-pd: pd692x0: Add support for PSE PI priority feature](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=359754013e6a7fc81af6735ebbfedd4a01999f68)
   * [net: pse-pd: pd692x0: Add support for controller and manager power supplies](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=24a4e3a05dd0eadd0c9585c411880e5dcb6be97f)
   * [dt-bindings: net: pse-pd: microchip,pd692x0: Add manager regulator supply](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=2903001ee3b4be2e98d4da7f96f9edc4115cf2d3)
   * [net: pse-pd: tps23881: Add support for static port priority feature](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=56cfc97635e9164395c9242f72746454347155ab)
   * [dt-bindings: net: pse-pd: ti,tps23881: Add interrupt description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=82566eb4ea518812f9ad51588b9c0af8a144f76c)

 * ethtool commits
   * [ethtool: pse-pd: Add PSE priority support](https://git.kernel.org/pub/scm/network/ethtool/ethtool.git/commit/?id=9ad8e2929bcfb71f93b8751e544988f7ab7899ac)
   * [ethtool: pse-pd: Add PSE event monitoring support](https://git.kernel.org/pub/scm/network/ethtool/ethtool.git/commit/?id=9ad8e2929bcfb71f93b8751e544988f7ab7899ac)

#### Milestone 4: PD69200 persistent configuration

 * Features

   * Supporting the functionality of storing a persistent configuration in the PD69200 controller. Indeed it has a command Save System Settings, and another Restore Factory Default that respectively allow to save the current settings of the controller into a non-volatile memory so that they are reapplied automatically after a reset, and allow to erase those custom setting

 * Status
   * Kernel side: **completed** but with a different approach than persisting the configuration, as it was rejected upstream
   * User-space side: **N/A**

 * Patch series iterations for the kernel side

   * [Version 1: net: pse-pd: pd692x0: Add permanent configuration management support](https://lore.kernel.org/netdev/20250822-feature_poe_permanent_conf-v1-0-dcd41290254d@bootlin.com/), August 22, 2025
   * [Version 2: net: pse-pd: pd692x0: Add permanent configuration management support](https://lore.kernel.org/netdev/20250829-feature_poe_permanent_conf-v2-0-8bb6f073ec23@bootlin.com/), August 29, 2025
   * [Version 3: net: pse-pd: pd692x0: Add permanent configuration management support](https://lore.kernel.org/netdev/20250915-feature_poe_permanent_conf-v3-0-78871151088b@bootlin.com/), September 15, 2025
   * At this point, networking maintainer Jakub Kicinski [rejected the whole idea](https://lore.kernel.org/netdev/20250917141912.314ea89b@kernel.org/), saying *I vote we leave it out for now*. Since the goal of this feature is mostly to make sure that upon a switch reboot, the power is preserved on ports, we moved on to a different approach with the following iterations.
   * [Version 1: Preserve PSE PD692x0 configuration across reboots](https://lore.kernel.org/netdev/20250930-feature_pd692x0_reboot_keep_conf-v1-0-620dce7ee8a2@bootlin.com/), September 30, 2025
   * [Version 2: Preserve PSE PD692x0 configuration across reboots](https://lore.kernel.org/netdev/20251013-feature_pd692x0_reboot_keep_conf-v2-0-68ab082a93dd@bootlin.com/), October 13, 2025, **merged**

#### Milestone 5: Integration in DENT

 * Features
   * Extend poed to support using the kernel-based PoE support

 * Status: need input from DENT on the approach

#### Third party work

In addition to the work funded by DENT and done by Bootlin to bring PoE support in the Linux kernel, other contributors have joined the effort, showing that this upstream work is getting traction:

 * Thomas Wismer has [sent 3 patches](https://lore.kernel.org/netdev/20251004180351.118779-2-thomas@wismer.xyz/) to extend the Texas Instruments tps23881 driver contributed by DENT/Bootlin to also support the TPS23881B variant in addition to the TPS23881. This shows that the driver and PoE support is being used.
 * Piotr Kubik has [contributed a driver for the Si3474 PSE controller](https://lore.kernel.org/netdev/6af537dc-8a52-4710-8a18-dcfbb911cf23@adtran.com/), which after 7 iterations was merged upstream and will be part of the upcoming Linux 6.18 release
 * Kyle Swenson has [sent a patch series adding a driver for the LTC4266 PSE controller](https://lore.kernel.org/netdev/20250603230422.2553046-1-kyle.swenson@est.tech/), which after 2 iterations hasn't been merged, as the contributor didn't follow-up with new iterations.

#### Misc PoE fixes

 * [net: pse-pd: Fix ethnl_pse_send_ntf() stub parameter type](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=99aa0bbb082e7c0660751832acca897493c3082c)
 * [ethtool: pse-pd: Add missing linux/export.h include](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=96c16c59b705d02c29f6bef54858b5da78c3fb13)
 * [dt-bindings: pse: tps23881: Clarify channels property description](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=42fa8f17e453ca142d3ed1b2a7b264bf52e8599e)
 * [net: pse-pd: tps23881: Clarify setup_pi_matrix callback documentation](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=dad51ea09040f9ac2ea2a0f694e5e3ed5cf167b9)
 * [net: pse-pd: pd692x0: Fix power budget leak in manager setup error path](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=1c67f9c54cdc70627e3f6472b89cd3d895df974c)
 * [net: pse-pd: pd692x0: Skip power budget configuration when undefined](https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git/commit/?id=7ef353879f714602b43f98662069f4fb86536761)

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
