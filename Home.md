##### Table of Contents
1. [Motivation](#motivation)
2. [SwitchDev based Open Networking Operating System (NOS)](#switchdev-based-open-networking-operating-system-nos)
3. [DentOS](#dentos)
    1. [Features by Version](#features-by-version)
4. [Software Licenses](#software-licenses)
5. [Reporting Issues](#reporting-issues)

Motivation
----------

dentOS is a switchdev based Networking Operating System (NOS) built on top of Open Network Linux.  
dentOS is maintained by Dent Community and was initially born to fulfill the Amazon retail store needs.

switchdev is an infrastructure in the Linux kernel which facilitates the
offloading of the kernel's forwarding plane to capable ASICs.

switchdev allows users and developers to utilize current ASICs by using a
standardized and well-known API exposed by the Linux kernel instead of
relying on proprietary APIs implemented in binary user space blobs.

For more information about DENT please refer to [https://www.dent.dev][2].  
For more information about Open Network Linux please refer to [http://opennetlinux.org][3].  
For more information about switchdev please refer to the kernel's [Switchdev documentation][1].  
For more information about the Mellanox Switch/Router offload please refer to [https://github.com/Mellanox/mlxsw/wiki][4].  
For more information about the Marvell Switch/Router offload please refer to [https://github.com/Marvell-switching/Switchdev-prestera/wiki][5]

SwitchDev based Open Networking Operating System (NOS)
------------------------------------------------------

![Architecture view](pictures/dent_os_arch.png)

DentOS
------

#### Features by Version

| DentOS version             | Content                                                   | Supported Platforms                                          |
|:--------------------------:|:----------------------------------------------------------|--------------------------------------------------------------- |
| [1.0](1.0-Release-notes)   | Please refer to “Arthur” Release (v1) Q4 2020 in the [Roadmap][6] section | See [Supported platforms][7] section.                                                   |

Software Licenses
-----------------

Licenses for the software are described under the [LICENSE](LICENSE) file.  Download or use of the software implies consent.


Reporting Issues
----------------

To report issues in the Wiki please send an email to: `dentos [at] amazon [dot] com`


[1]: https://www.kernel.org/doc/Documentation/networking/switchdev.txt
[2]: https://www.dent.dev
[3]: http://opennetlinux.org
[4]: https://github.com/Mellanox/mlxsw/wiki
[5]: https://github.com/Marvell-switching/Switchdev-prestera/wiki
[6]: https://dent.dev/dent-os
[7]: https://github.com/dentproject/dentOS/wiki/1.0-Release-notes#supported-platforms
