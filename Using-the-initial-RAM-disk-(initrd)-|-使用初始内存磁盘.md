Written 1996, 2000 by Werner Almesberger and Hans Lermen

Source: <https://docs.kernel.org/admin-guide/initrd.html>。为方便阅读，英文原文中加入了对应的中文翻译。

initrd provides the capability to load a RAM disk by the boot loader. This RAM disk can then be mounted as the root file system and programs can be run from it. Afterwards, a new root file system can be mounted from a different device. The previous root (from initrd) is then moved to a directory and can be subsequently unmounted.

初始内存磁盘（initrd）提供了让引导加载程序加载随机存取内存（RAM）磁盘的功能。这个 RAM 磁盘随后可以被挂载为根文件系统，并且可以从它上面运行程序。之后，可以从另一个设备挂载一个新的根文件系统。先前（来自 initrd 的）根文件系统随后会被移动到一个目录中，并且随后可以被卸载。

initrd is mainly designed to allow system startup to occur in two phases, where the kernel comes up with a minimum set of compiled-in drivers, and where additional modules are loaded from initrd.

初始内存磁盘（initrd）主要设计用于实现系统分两个阶段启动。在第一阶段，内核依靠一组最少的内置驱动程序启动；在第二阶段，从初始内存磁盘（initrd）加载额外的模块 。

This document gives a brief overview of the use of initrd. A more detailed discussion of the boot process can be found in [\[1\]](https://docs.kernel.org/admin-guide/initrd.html#f1).

本文档简要概述了初始内存磁盘（initrd）的使用方法。有关引导过程的更详细讨论，可查阅 [\[1\]](https://docs.kernel.org/admin-guide/initrd.html#f1)。

## Operation

When using initrd, the system typically boots as follows:

使用初始内存磁盘（initrd）时，系统通常按以下步骤启动：

> 1.  the boot loader loads the kernel and the initial RAM disk
>
> 2.  the kernel converts initrd into a “normal” RAM disk and frees the memory used by initrd
>
> 3.  if the root device is not `/dev/ram0`, the old (deprecated) change\_root procedure is followed. see the “Obsolete root change mechanism” section below.
>
> 4.  root device is mounted. if it is `/dev/ram0`, the initrd image is then mounted as root
>
> 5.  /sbin/init is executed (this can be any valid executable, including shell scripts; it is run with uid 0 and can do basically everything init can do).
>
> 6.  init mounts the “real” root file system
>
> 7.  init places the root file system at the root directory using the pivot\_root system call
>
> 8.  init execs the `/sbin/init` on the new root filesystem, performing the usual boot sequence
>
> 9.  the initrd file system is removed

> 1.  引导加载程序加载内核和初始内存磁盘。
>
> 2.  内核将 initrd 转换为 “普通” 内存磁盘，并释放 initrd 使用的内存。
>
> 3.  如果根设备不是`/dev/ram0`，则遵循旧的（已弃用）`change_root`过程。请参阅下面的 “过时的根更改机制” 部分。
>
> 4.  挂载根设备。如果是`/dev/ram0`，则将 initrd 镜像挂载为根。
>
> 5.  执行`/sbin/init`（它可以是任何有效的可执行文件，包括 shell 脚本；它以用户 ID 0 运行，并且基本上可以执行 init 能做的所有事情）。
>
> 6.  init 挂载 “真实” 的根文件系统。
>
> 7.  init 使用`pivot_root`系统调用将根文件系统放置在根目录。
>
> 8.  init 在新的根文件系统上执行`/sbin/init`，执行通常的引导序列。
>
> 9.  删除 initrd 文件系统。

Note that changing the root directory does not involve unmounting it. It is therefore possible to leave processes running on initrd during that procedure. Also note that file systems mounted under initrd continue to be accessible.

请注意，更改根目录并不涉及卸载根目录。因此，在这个过程中，有可能让进程在初始内存磁盘（initrd）上继续运行。还要注意，挂载在初始内存磁盘（initrd）下的文件系统仍然可以访问 。

## Boot command-line options

initrd adds the following new options:

初始内存磁盘（initrd）添加了以下新选项：

    initrd=<path>    (e.g. LOADLIN)

      Loads the specified file as the initial RAM disk. When using LILO, you
      have to specify the RAM disk image file in /etc/lilo.conf, using the
      INITRD configuration variable.

    noinitrd

      initrd data is preserved but it is not converted to a RAM disk and
      the "normal" root file system is mounted. initrd data can be read
      from /dev/initrd. Note that the data in initrd can have any structure
      in this case and doesn't necessarily have to be a file system image.
      This option is used mainly for debugging.

      Note: /dev/initrd is read-only and it can only be used once. As soon
      as the last process has closed it, all data is freed and /dev/initrd
      can't be opened anymore.

    root=/dev/ram0

      initrd is mounted as root, and the normal boot procedure is followed,
      with the RAM disk mounted as root.

    initrd=<路径> （例如在 LOADLIN 中）
    将指定文件作为初始内存磁盘加载。使用 LILO 时，你必须在 /etc/lilo.conf 中使用 INITRD 配置变量指定内存磁盘映像文件。
    noinitrd
    initrd 数据会保留，但不会转换为内存磁盘，而是挂载 “常规” 根文件系统。可以从 /dev/initrd 读取 initrd 数据。请注意，在这种情况下，initrd 中的数据可以有任何结构，不一定要是文件系统映像。此选项主要用于调试。
    注意：/dev/initrd 是只读的，且只能使用一次。一旦最后一个进程关闭它，所有数据都会被释放，/dev/initrd 将无法再次打开。
    root=/dev/ram0
    将 initrd 挂载为根目录，然后遵循常规的引导过程，将内存磁盘挂载为根目录。

## Compressed cpio images

Recent kernels have support for populating a ramdisk from a compressed cpio archive. On such systems, the creation of a ramdisk image doesn’t need to involve special block devices or loopbacks; you merely create a directory on disk with the desired initrd content, cd to that directory, and run (as an example):

最新的内核支持从压缩的 cpio 归档文件中填充内存磁盘。在这类系统上，创建内存磁盘映像无需涉及特殊的块设备或回环设备；你只需在磁盘上创建一个包含所需初始内存磁盘（initrd）内容的目录，进入该目录，然后运行（以下为示例）：

```
find . | cpio --quiet -H newc -o | gzip -9 -n > /boot/imagefile.img

```

Examining the contents of an existing image file is just as simple:

检查现有镜像文件的内容同样简单：

```
mkdir /tmp/imagefile
cd /tmp/imagefile
gzip -cd /boot/imagefile.img | cpio -imd --quiet

```

## Installation

First, a directory for the initrd file system has to be created on the “normal” root file system, e.g.:

首先，必须在 “常规” 根文件系统上为初始内存磁盘（initrd）文件系统创建一个目录，例如：

```
# mkdir /initrd

```

The name is not relevant. More details can be found on the *pivot\_root(2)* man page.

If the root file system is created during the boot procedure (i.e. if you’re building an install floppy), the root file system creation procedure should create the `/initrd` directory.

If initrd will not be mounted in some cases, its content is still accessible if the following device has been created:

名称并不重要。更多详细信息可在 *pivot\_root(2)* 手册页中找到。\
如果根文件系统是在引导过程中创建的（即你正在制作安装软盘），那么根文件系统创建过程应该创建 `/initrd` 目录。\
如果在某些情况下不会挂载初始内存磁盘（initrd），但如果创建了以下设备，其内容仍然可以访问：

```
# mknod /dev/initrd b 1 250
# chmod 400 /dev/initrd

```

Second, the kernel has to be compiled with RAM disk support and with support for the initial RAM disk enabled. Also, at least all components needed to execute programs from initrd (e.g. executable format and file system) must be compiled into the kernel.

其次，内核必须在编译时启用对内存磁盘的支持以及对初始内存磁盘的支持。此外，至少所有从初始内存磁盘（initrd）执行程序所需的组件（例如可执行文件格式和文件系统）都必须编译到内核中。

Third, you have to create the RAM disk image. This is done by creating a file system on a block device, copying files to it as needed, and then copying the content of the block device to the initrd file. With recent kernels, at least three types of devices are suitable for that:

第三，你必须创建内存磁盘映像。这可以通过在块设备上创建文件系统，根据需要将文件复制到该文件系统，然后将块设备的内容复制到初始内存磁盘（initrd）文件来完成。对于最新的内核，至少有三种类型的设备适用于此操作：

> *   a floppy disk (works everywhere but it’s painfully slow)
> *   a RAM disk (fast, but allocates physical memory)
> *   a loopback device (the most elegant solution)
> *   软盘（在任何地方都能使用，但速度极慢）
> *   内存磁盘（速度快，但会占用物理内存）
> *   回环设备（最理想的解决方案）

We’ll describe the loopback device method:

我们将介绍回环设备方法：

> 1.  make sure loopback block devices are configured into the kernel\
>     确保回环块设备已配置到内核中。
>
> 2.  create an empty file system of the appropriate size, e.g.:\
>     创建一个大小合适的空文件系统，例如：
>
>     ```
>     # dd if=/dev/zero of=initrd bs=300k count=1
>     # mke2fs -F -m0 initrd
>
>     ```
>
>     (if space is critical, you may want to use the Minix FS instead of Ext2)
>
>     （如果空间很关键，你可能想用 Minix 文件系统代替 Ext2 文件系统）
>
> 3.  mount the file system, e.g.:
>
>     挂载文件系统，例如：
>
>     ```
>     # mount -t ext2 -o loop initrd /mnt
>
>     ```
>
> 4.  create the console device:
>
>     创建控制台设备：
>
>     ```
>     # mkdir /mnt/dev
>     # mknod /mnt/dev/console c 5 1
>
>     ```
>
> 5.  copy all the files that are needed to properly use the initrd environment. Don’t forget the most important file, `/sbin/init`
>
>     Note
>
>     `/sbin/init` permissions must include “x” (execute).\
>     复制正确使用初始内存磁盘（initrd）环境所需的所有文件。不要忘记最重要的文件 `/sbin/init`。
>
>     **注意**：\
>     `/sbin/init` 的权限必须包含 “x”（可执行权限）。
>
> 6.  correct operation the initrd environment can frequently be tested even without rebooting with the command:&#x20;
>
>     要测试初始内存磁盘（initrd）环境的正确运行，通常甚至无需重启，使用以下命令即可：
>
>     ```
>     # chroot /mnt /sbin/init
>
>     ```
>
>     This is of course limited to initrds that do not interfere with the general system state (e.g. by reconfiguring network interfaces, overwriting mounted devices, trying to start already running demons, etc. Note however that it is usually possible to use pivot\_root in such a chroot’ed initrd environment.)&#x20;
>
>     这当然仅限于那些不会干扰系统整体状态的初始内存磁盘（initrd）（例如，通过重新配置网络接口、覆盖已挂载的设备、尝试启动已经在运行的守护进程等。不过，通常在这样一个使用了 `chroot` 的 initrd 环境中，是可以使用 `pivot_root` 的 ）。
>
> 7.  unmount the file system:
>
>     卸载文件系统：
>
>     ```
>     # umount /mnt
>
>     ```
>
> 8.  the initrd is now in the file “initrd”. Optionally, it can now be compressed:
>
>     现在初始内存磁盘（initrd）已生成在 “initrd” 文件中。如果需要，现在可以对其进行压缩：
>
>     ```
>     # gzip -9 initrd
>
>     ```

For experimenting with initrd, you may want to take a rescue floppy and only add a symbolic link from `/sbin/init` to `/bin/sh`. Alternatively, you can try the experimental newlib environment [\[2\]](https://docs.kernel.org/admin-guide/initrd.html#f2) to create a small initrd.

为了对初始内存磁盘（initrd）进行试验，你可以准备一张恢复软盘，并且只添加一个从 `/sbin/init` 到 `/bin/sh` 的符号链接。或者，你可以尝试使用实验性的 newlib 环境 [\[2\]](https://docs.kernel.org/admin-guide/initrd.html#f2) 来创建一个小型的 initrd。

Finally, you have to boot the kernel and load initrd. Almost all Linux boot loaders support initrd. Since the boot process is still compatible with an older mechanism, the following boot command line parameters have to be given:

最后，你必须引导内核并加载初始内存磁盘（initrd）。几乎所有的 Linux 引导加载程序都支持 initrd。由于引导过程仍然与旧机制兼容，因此必须给出以下引导命令行参数：

```
root=/dev/ram0 rw

```

(rw is only necessary if writing to the initrd file system.)

（只有在需要对初始内存磁盘（initrd）文件系统进行写入操作时，才需要使用 `rw` 参数。）

With LOADLIN, you simply execute:

使用 LOADLIN 时，你只需执行：

```
LOADLIN <kernel> initrd=<disk_image>

```

e.g.:

```
LOADLIN C:\LINUX\BZIMAGE initrd=C:\LINUX\INITRD.GZ root=/dev/ram0 rw

```

With LILO, you add the option `INITRD=<path>` to either the global section or to the section of the respective kernel in `/etc/lilo.conf`, and pass the options using APPEND, e.g.:

使用 LILO 时，你要在 `/etc/lilo.conf` 的全局部分或相应内核的部分中添加 `INITRD=<path>` 选项，并使用 `APPEND` 传递这些选项，例如：

```
image = /bzImage
  initrd = /boot/initrd.gz
  append = "root=/dev/ram0 rw"

```

and run `/sbin/lilo`

For other boot loaders, please refer to the respective documentation.

Now you can boot and enjoy using initrd.

然后运行 `/sbin/lilo`。\
对于其他引导加载程序，请参考相应的文档。\
现在你就可以启动系统并尽情使用初始内存磁盘（initrd）了。

## Changing the root device

When finished with its duties, init typically changes the root device and proceeds with starting the Linux system on the “real” root device.

完成其任务后，`init` 通常会更改根设备，并继续在 “真实” 的根设备上启动 Linux 系统。

The procedure involves the following steps:

该过程涉及以下步骤：

*   mounting the new root file system
*   turning it into the root file system
*   removing all accesses to the old (initrd) root file system
*   unmounting the initrd file system and de-allocating the RAM disk
*   挂载新的根文件系统
*   将其转换为根文件系统
*   移除对旧的（初始内存磁盘，initrd）根文件系统的所有访问
*   卸载初始内存磁盘文件系统并释放内存磁盘

Mounting the new root file system is easy: it just needs to be mounted on a directory under the current root. Example:

挂载新的根文件系统很简单：只需将其挂载到当前根目录下的一个目录上。例如：

```
# mkdir /new-root
# mount -o ro /dev/hda1 /new-root

```

The root change is accomplished with the pivot\_root system call, which is also available via the `pivot_root` utility (see *pivot\_root(8)* man page; `pivot_root` is distributed with util-linux version 2.10h or higher [\[3\]](https://docs.kernel.org/admin-guide/initrd.html#f3)). `pivot_root` moves the current root to a directory under the new root, and puts the new root at its place. The directory for the old root must exist before calling `pivot_root`. Example:

根目录的更改是通过 `pivot_root` 系统调用来完成的，也可以通过 `pivot_root` 实用程序来实现（请参阅 `pivot_root(8)` 手册页；`pivot_root` 随 util-linux 2.10h 或更高版本一起发布 [\[3\]](https://docs.kernel.org/admin-guide/initrd.html#f3)）。`pivot_root` 会将当前根目录移动到新根目录下的一个目录中，并将新根目录置于当前根目录的位置。在调用 `pivot_root` 之前，旧根目录对应的存放目录必须存在。例如：

```
# cd /new-root
# mkdir initrd
# pivot_root . initrd

```

Now, the init process may still access the old root via its executable, shared libraries, standard input/output/error, and its current root directory. All these references are dropped by the following command:

现在，初始化进程（init process）可能仍会通过其可执行文件、共享库、标准输入 / 输出 / 错误，以及其当前根目录来访问旧的根目录。通过以下命令可以删除所有这些引用：

```
# exec chroot . what-follows <dev/console >dev/console 2>&1

```

Where what-follows is a program under the new root, e.g. `/sbin/init` If the new root file system will be used with udev and has no valid `/dev` directory, udev must be initialized before invoking chroot in order to provide `/dev/console`.

其中接下来要执行的是新根目录下的一个程序，例如 `/sbin/init`。如果新的根文件系统将与 udev 一起使用，且没有有效的 `/dev` 目录，那么在调用 `chroot` 之前必须先初始化 udev，以便提供 `/dev/console`。

Note: implementation details of pivot\_root may change with time. In order to ensure compatibility, the following points should be observed:

注意：`pivot_root` 的实现细节可能会随时间变化。为确保兼容性，应注意以下几点：

> *   before calling pivot\_root, the current directory of the invoking process should point to the new root directory
> *   use . as the first argument, and the \_relative\_ path of the directory for the old root as the second argument
> *   a chroot program must be available under the old and the new root
> *   chroot to the new root afterwards
> *   use relative paths for dev/console in the exec command
> *   在调用 `pivot_root` 之前，调用进程的当前目录应指向新的根目录。
> *   将 `.` 作为第一个参数，将旧根目录的**相对**路径作为第二个参数。
> *   在旧根目录和新根目录下都必须有 `chroot` 程序可用。
> *   之后使用 `chroot` 切换到新根目录。
> *   在 `exec` 命令中，对 `dev/console` 使用相对路径。

Now, the initrd can be unmounted and the memory allocated by the RAM disk can be freed:

现在，可以卸载初始内存磁盘（initrd），并且释放由内存盘分配的内存：

```
# umount /initrd
# blockdev --flushbufs /dev/ram0

```

It is also possible to use initrd with an NFS-mounted root, see the *pivot\_root(8)* man page for details.

也可以将初始内存磁盘（initrd）与通过网络文件系统（NFS）挂载的根目录一起使用，详情请参阅 `pivot_root(8)` 手册页。

## Usage scenarios

The main motivation for implementing initrd was to allow for modular kernel configuration at system installation. The procedure would work as follows:

实现初始内存磁盘（initrd）的主要动机是为了在系统安装时实现模块化的内核配置。具体过程如下：

> 1.  system boots from floppy or other media with a minimal kernel (e.g. support for RAM disks, initrd, a.out, and the Ext2 FS) and loads initrd
> 2.  `/sbin/init` determines what is needed to (1) mount the “real” root FS (i.e. device type, device drivers, file system) and (2) the distribution media (e.g. CD-ROM, network, tape, ...). This can be done by asking the user, by auto-probing, or by using a hybrid approach.
> 3.  `/sbin/init` loads the necessary kernel modules
> 4.  `/sbin/init` creates and populates the root file system (this doesn’t have to be a very usable system yet)
> 5.  `/sbin/init` invokes `pivot_root` to change the root file system and execs - via chroot - a program that continues the installation
> 6.  the boot loader is installed
> 7.  the boot loader is configured to load an initrd with the set of modules that was used to bring up the system (e.g. `/initrd` can be modified, then unmounted, and finally, the image is written from `/dev/ram0` or `/dev/rd/0` to a file)
> 8.  now the system is bootable and additional installation tasks can be performed

> 1.  系统从软盘或其他介质启动，使用一个最小化的内核（例如，支持内存盘、初始内存磁盘（initrd）、a.out 格式以及 Ext2 文件系统）并加载 initrd。
> 2.  `/sbin/init` 确定以下两件事所需的内容：（1）挂载 “真实” 的根文件系统（即设备类型、设备驱动程序、文件系统）以及（2）安装介质（例如，光盘、网络、磁带等）。这可以通过询问用户、自动探测或混合使用这两种方法来完成。
> 3.  `/sbin/init` 加载必要的内核模块。
> 4.  `/sbin/init` 创建并填充根文件系统（此时这个系统还不一定能完全正常使用）。
> 5.  `/sbin/init` 调用 `pivot_root` 来更改根文件系统，并通过 `chroot` 执行一个程序以继续进行安装。
> 6.  安装引导加载程序。
> 7.  配置引导加载程序，使其加载一个包含启动系统所使用的模块集的 initrd（例如，可以修改 `/initrd`，然后卸载它，最后将镜像从 `/dev/ram0` 或 `/dev/rd/0` 写入一个文件）。
> 8.  现在系统可以启动了，并且可以执行其他安装任务。

The key role of initrd here is to re-use the configuration data during normal system operation without requiring the use of a bloated “generic” kernel or re-compiling or re-linking the kernel.

在这里，初始内存磁盘（initrd）的关键作用是在系统正常运行期间重复使用配置数据，而无需使用臃肿的 “通用” 内核，也无需重新编译或重新链接内核 。

A second scenario is for installations where Linux runs on systems with different hardware configurations in a single administrative domain. In such cases, it is desirable to generate only a small set of kernels (ideally only one) and to keep the system-specific part of configuration information as small as possible. In this case, a common initrd could be generated with all the necessary modules. Then, only `/sbin/init` or a file read by it would have to be different.

第二种情况是在单个管理域中，Linux 运行在具有不同硬件配置的系统上的安装场景。在这种情况下，最好只生成少量的内核（理想情况下只有一个），并将特定于系统的配置信息部分保持得尽可能小。在这种情况下，可以生成一个包含所有必要模块的通用初始内存磁盘（initrd）。然后，只需 `/sbin/init` 或它读取的一个文件有所不同即可。

A third scenario is more convenient recovery disks, because information like the location of the root FS partition doesn’t have to be provided at boot time, but the system loaded from initrd can invoke a user-friendly dialog and it can also perform some sanity checks (or even some form of auto-detection).

第三种情况是制作更便捷的恢复磁盘。因为诸如根文件系统分区位置之类的信息无需在启动时提供，而且从初始内存磁盘（initrd）加载的系统可以调用一个用户友好的对话框，还能执行一些合理性检查（甚至某种形式的自动检测）。

Last not least, CD-ROM distributors may use it for better installation from CD, e.g. by using a boot floppy and bootstrapping a bigger RAM disk via initrd from CD; or by booting via a loader like `LOADLIN` or directly from the CD-ROM, and loading the RAM disk from CD without need of floppies.

最后同样重要的是，光盘（CD-ROM）发行商可以利用它来实现更便捷的光盘安装。例如，通过使用引导软盘，并借助初始内存磁盘（initrd）从光盘引导一个更大的内存盘；或者通过像 `LOADLIN` 这样的引导加载程序进行引导，或者直接从光盘引导，然后从光盘加载内存盘，而无需使用软盘。

## Obsolete root change mechanism

The following mechanism was used before the introduction of pivot\_root. Current kernels still support it, but you should \_not\_ rely on its continued availability.

在引入 `pivot_root` 之前，使用的是以下机制。当前的内核仍然支持它，但你**不应该**依赖它会一直可用。

It works by mounting the “real” root device (i.e. the one set with rdev in the kernel image or with root=... at the boot command line) as the root file system when linuxrc exits. The initrd file system is then unmounted, or, if it is still busy, moved to a directory `/initrd`, if such a directory exists on the new root file system.

它的工作原理是在 `linuxrc` 退出时，将 “真实” 的根设备（即在内核镜像中通过 `rdev` 设置的设备，或者在引导命令行中通过 `root=...` 设置的设备）挂载为根文件系统。然后卸载初始内存磁盘（initrd）文件系统；如果该文件系统仍在使用中，则将其移动到 `/initrd` 目录（前提是新的根文件系统上存在这样一个目录）。

In order to use this mechanism, you do not have to specify the boot command options root, init, or rw. (If specified, they will affect the real root file system, not the initrd environment.)

为了使用这种机制，你无需指定启动命令选项 `root`、`init` 或 `rw`。（如果指定了这些选项，它们将影响真实的根文件系统，而不是初始内存磁盘 (initrd) 环境。）

If /proc is mounted, the “real” root device can be changed from within linuxrc by writing the number of the new root FS device to the special file /proc/sys/kernel/real-root-dev, e.g.:

如果已挂载 `/proc`，则可以在 `linuxrc` 中通过将新的根文件系统设备编号写入特殊文件 `/proc/sys/kernel/real - root - dev` 来更改 “真实” 的根设备，例如：

```
# echo 0x301 >/proc/sys/kernel/real-root-dev

```

Note that the mechanism is incompatible with NFS and similar file systems.

This old, deprecated mechanism is commonly called `change_root`, while the new, supported mechanism is called `pivot_root`.

请注意，该机制与 NFS 及类似的文件系统不兼容。\
这种旧的、已弃用的机制通常被称为 `change_root`，而新的、受支持的机制被称为 `pivot_root`。

## Mixed change\_root and pivot\_root mechanism

In case you did not want to use `root=/dev/ram0` to trigger the pivot\_root mechanism, you may create both `/linuxrc` and `/sbin/init` in your initrd image.

`/linuxrc` would contain only the following:

如果你不想使用 `root=/dev/ram0` 来触发 `pivot_root` 机制，你可以在初始内存磁盘（initrd）镜像中同时创建 `/linuxrc` 和 `/sbin/init`。\
`/linuxrc` 只应包含以下内容：

```
#! /bin/sh
mount -n -t proc proc /proc
echo 0x0100 >/proc/sys/kernel/real-root-dev
umount -n /proc

```

Once linuxrc exited, the kernel would mount again your initrd as root, this time executing `/sbin/init`. Again, it would be the duty of this init to build the right environment (maybe using the `root= device` passed on the cmdline) before the final execution of the real `/sbin/init`.

一旦 `linuxrc` 退出，内核会再次将你的初始内存磁盘（initrd）挂载为根目录，这一次会执行 `/sbin/init`。同样，在最终执行真正的 `/sbin/init` 之前，这个 `init` 有责任构建合适的环境（可能会使用在命令行中传递的 `root=设备` 参数 ）。

## Resources

\[[[1]](https://docs.kernel.org/admin-guide/initrd.html#f1)(https://docs.kernel.org/admin-guide/initrd.html#id1)] Almesberger, Werner; “Booting Linux: The History and the Future” <https://www.almesberger.net/cv/papers/ols2k-9.ps.gz>

\[[2](https://docs.kernel.org/admin-guide/initrd.html#id2)] newlib package (experimental), with initrd example <https://www.sourceware.org/newlib/>

\[[3](https://docs.kernel.org/admin-guide/initrd.html#id3)] util-linux: Miscellaneous utilities for Linux <https://www.kernel.org/pub/linux/utils/util-linux/>