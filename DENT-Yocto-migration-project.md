## Scope

The statement of work (SoW) is defined on the TSC mailing list:

* https://lists.dent.dev/g/tsc/topic/104372504


## Parties

* Sandeep Nagaraja (DENT TSC Chair)
* Sridhar Rao (LF)
* Damir Samardzic (Project coordinator)


## Project timeline

Project start date: May 22, 2024

Estimated project timeline:

<table>
<tr>
<th align="left">Work package</th>
<th align="left">End date</th>
</tr>
<tr>
<td>

WP 1 Implementation of a BSP Yocto layer
</td>
<td>

**2024-10-10**
</td>
</tr>
<tr>
<td>

* WP 1.1 Initial BSP layer for one platform
</td>
<td>2024-06-27</td>
</tr>
<tr>
<td>

* WP 1.2 Import of platforms from SONiC and ONL
</td>
<td>2024-09-12</td>
</tr>
<tr>
<td>

* WP 1.3 Initial ONIE NOS installer
</td>
<td>2024-10-10</td>
</tr>
<tr>
<td>

WP 2 Implementation of a DentOS Yocto layer
</td>
<td>

**2024-11-21**
</td>
</tr>
<tr>
<td>

* WP 2.1 Adding support for an out-of-tree Marvell Prestera driver
</td>
<td>2024-11-21</td>
</tr>
<tr>
<td>

* WP 2.2 Building a prototype of a DentOS Yocto layer
</td>
<td>2024-11-21</td>
</tr>
</table>



## Status

#### Status update 2024-11-16
* WP 2 pull requests created and awaiting feedback
  * [PR for WP 2.1 on `meta-switchbsp`](https://github.com/dentproject/meta-switchbsp/pull/4)
  * [PR for WP 2.2 on `meta-dentos`](https://github.com/dentproject/meta-dentos/pull/1)

#### Status update 2024-11-13
* Resolving compilation issues with the driver and the previously imported kernel
* The driver based on v4.0.3 is needed for Linux v5.15
* Setup `meta-dent` as base with dependency on `meta-switchbsp`
* Adding new `core-image-minimal` example with Poky → DentOS  rename

#### Status update 2024-11-06
* Working on WP 2.1 Adding support for an out-of-tree Marvell Prestera driver
* Added new build recipe inheriting the `module.bbclass` with `kernel-module-` prefix by default
* Researching WP 2.2 Building a prototype of a DentOS Yocto layer
* From "Poky" to "DentOS", either as `meta-dent` or `meta-dentos` as base and dependent on `meta-switchbsp`

#### Status update 2024-10-23
* Awaiting feedback on opened PR for WP1.3 on `meta-switchbsp`
* Researching WP 2.1 Adding support for an out-of-tree Marvell Prestera driver
  * https://github.com/Marvell-switching/switchdev-prestera

#### Status update 2024-10-16
* Resolved issue with SERIAL_CONSOLES not being defined for TN48M platform
* Added custom BitBake image recipe `core-image-minimal-onie`
* Opened [PR for WP 1.3 on `meta-switchbsp`](https://github.com/dentproject/meta-switchbsp/pull/3) and awaiting feedback

#### Status update 2024-10-09
* Porting https://github.com/opencomputeproject/onie/tree/master/demo/installer scripts
* Working on custom image BitBake recipe for generating compatible ONIE images
* Preparing pull request for WP 1.3

#### Status update 2024-09-25
* Initial research for WP 1.3 Initial ONIE NOS installer
* Porting https://github.com/opencomputeproject/onie/tree/master/demo/installer scripts
* Integrating self-extracting installer image target

#### Status update 2024-09-18
* Opened [PR for WP 1.2 on `meta-switchbsp`](https://github.com/dentproject/meta-switchbsp/pull/2) and awaiting feedback
* Initial research for WP 1.3 Initial ONIE NOS installer

#### Status update 2024-09-11
* Decided against porting `sonic-net/sonic-linux-kernel`, customized Yocto kernel will be used
* Implemented SONiC import in `meta-switchbsp/scripts/import-platforms`
  * Generic BSP definitions, added `switch-kmeta` extension
  * Support for `x86_64-accton_as4630_54pe-r0` and `arm64-marvell_rd98DX35xx-r0`
* Working on DENT platform (ONL) import for `meta-switchbsp/scripts/import-platforms`
  * `arm64-delta-tn4810m-r0`
  * `arm64-delta-tn48m-r0`
  * `arm64-accton-as4224-52p-r0`
  * `arm64-accton-as5114-48x-r0`
  * `arm64-accton-as4564-26p-r0`

#### Status update 2024-09-04
* Working on platform import script at `meta-switchbsp/scripts/import-platforms`
* Preparing import of `sonic-net/sonic-linux-kernel` to handle SONiC case
* Working on SONiC platforms import path, finding the best way to map individual instances:
  * as single machines in Yocto
  ```
  meta-switchbsp/conf/machine/arm64-marvell_db98cx8580_16cd-r0.conf
  ```
  * or to combine multiple into a single generic machine type
  ```
  meta-switchbsp/conf/machine/arm64-marvell.conf
  ```

#### Status update 2024-08-07
* Investigating additional documentation e.g. `s3ip_sysfs_hld.md`,  `baseline-network-linux-hld.md`, and `brcm_pdk_pddf.md`
* Initial design of a platforms migration script

#### Status update 2024-07-24
* Pushed updates based on feedback for WP1.1 on `meta-switchbsp`
* Investigating SONiC repositories e.g. `sonic-buildimage` and `sonic-linux-kernel`
* Initial design of a platforms migration script

#### Status update 2024-07-17
* Follow up on PR for WP 1.1 on `meta-switchbsp` regarding Freescale boards
* Investigating SONiC repositories e.g. `sonic-buildimage` and `sonic-linux-kernel`
* Initial design of a platforms migration script

#### Status update 2024-07-10
* Opened [PR for WP 1.1 on `meta-switchbsp`](https://github.com/dentproject/meta-switchbsp/pull/1) and awaiting feedback
* Investigating SONiC repositories e.g. `sonic-buildimage` and `sonic-linux-kernel`

#### Status update 2024-07-03
* Completed WP 1.1 and waiting for feedback
* Started initial research on WP 1.2
* Investigating SONiC repositories e.g. `sonic-buildimage` and `sonic-linux-kernel`

#### Status update 2024-06-26

* Ported the DENT project Linux kernel fork repository as OE-Core / Yocto build recipes
* Split TN48M machine definitions from the unified machine definitions for all ARM64 devices
* Added initramfs generation based on `core-image-tiny-initramfs` and tested boot on device
* Cleaning up repository and preparing for release on 2024-06-27

#### Status update 2024-06-19

* Hardware setup on Sartura side, prepared local test bed with Delta TN4810M-DN device and a remote one with the Delta TN48M device
* Created an initial meta BSP layer as a Git repository using default OE-Core / Yocto scaffolding
* Added initial platform definitions for the Delta device
* Successful compilation and boot of the generic "Linux Yocto" kernel image on the device
* Currently working on porting the DENT project Linux kernel fork repository as OE-Core / Yocto build recipes
