---
title: 鲁班猫 × Lakka 如何打包成rk格式img
summary: 把 Lakka 镜像重新打包成rkfw格式的分析
board: [鲁班猫]
os: Lakka
tags: [发行版, 移植, LibreELEC]
updated: 2026-10-30
formats: [md]
---

# RK 格式固件是怎么拼出来的

以 Lakka on LubanCat（RK3588 / RK3576 / RK3566 / RK3568）为例

---

## 核心结论

一个 Rockchip 能刷的 `update.img`（RKFW 格式）里装了三样东西：**uboot、boot、rootfs**。它们不是三个独立项目各自编译出来的，而是同一次 `make image` 的产物按磁盘布局切开后重新封装的结果：

- **uboot 段** = 厂商 `make.sh` 产出的 `*loader*.bin`（DDR+SPL）和 `uboot.img`（FIT，内含 U-Boot + BL31/BL32）；
- **boot 段** = 整盘镜像里的那个 2 GB FAT32 分区，里面装 `KERNEL`、`SYSTEM`（squashfs）、板级 dtb 和 `extlinux.conf`；
- **rootfs 段** = 整盘镜像里那个 32 MB ext4 分区，只是个占位，首次启动会被 `fs-resize` 撑满整盘。

也就是说，**Lakka 的系统本体在 boot 段（FAT）里的 `SYSTEM`，不在 rootfs 段**。这是理解这套打包最容易卡住的一点，后面单开一节讲。

| 阶段 | 谁产出 | 落到哪 |
|---|---|---|
| u-boot 源码 → loader + uboot.img | `packages/u-boot/package.mk` 调厂商 `make.sh` | u-boot 源码树 |
| 内核源码 → Image + dtb + 模块 | `packages/linux/package.mk` 调 `kernel_make` | 内核源码树 |
| 所有包 → image/system | `scripts/install` 合并 `install_pkg/*` | `build/image/system` |
| image/system → SYSTEM | `scripts/image` 调 `mksquashfs -comp zstd` | `target/*.system` |
| 全部 → 整盘 img | `scripts/mkimage` | `target/*.img.gz` |
| 整盘 img → update.img | `devices/*/tools/mk-rockchip-update.sh` | `target/*-update.img` |

---

## 一、先把名字对齐

同一个词在两个语境里指不同的东西，混淆从这里开始。

| 词 | 在 Rockchip 语境里 | 在 Lakka/LibreELEC 语境里 |
|---|---|---|
| boot | 分区名，2 GB FAT32，`0x00400000@0x00008000` | 无此概念；它只管往 FAT 里放 `KERNEL` / `SYSTEM` / dtb |
| rootfs | 分区名，从 `0x00408000` 起、可增长 | 指整个可写系统；在 Lakka 里是 squashfs 只读 `SYSTEM` + overlay |
| KERNEL | 无所谓 | FAT 里的一个文件，内容是内核 `Image`（已内嵌 initramfs） |
| SYSTEM | 无所谓 | FAT 里的一个文件，内容是 zstd 压缩的 squashfs |

记住一句：**Rockchip 的 `boot` 分区装的是 Lakka 的全部只读系统，Rockchip 的 `rootfs` 分区在 Lakka 里只是 `/storage` 的起始占位**。

---

## 二、uboot：一次 `make.sh` 出两个产物

### 源码与版本

`devices/<CHIP>/packages/u-boot/package.mk` 里 pin 的是 LubanCat 的 U-Boot fork：

```
PKG_VERSION = 8f53f800da2c25d0c6ba414fb45902a01675703a
PKG_URL     = https://github.com/LubanCat/u-boot/archive/${PKG_VERSION}.tar.gz
```

### 构建不是标准 kbuild

主线 u-boot 包会自己读 `defconfig`、自己 `make`。这里不用那套，直接调厂商脚本：

```sh
./make.sh CROSS_COMPILE=<aarch64 前缀> \
          <board>_defconfig去掉后缀 \
          <CHIP>MINIALL.ini \
          <CHIP>TRUST.ini
```

调用之前包里做了三件准备工作，任何一件漏掉都会出问题：

1. **把设备 fragment 合进 defconfig。** `devices/<CHIP>/bootloader/config` 里的 `CONFIG_BOOTDELAY=5`、`USE_SECTOR=0x4000` 等，主线包会自动合并，厂商 `make.sh` 不会。所以要 `cat >> configs/<board>_defconfig`。因为同芯片多块板可能共用一个 defconfig，还要留一份 `.lakka-pristine` 副本，每次从副本重建，避免第二次构建把每行追加两遍。
2. **处理 GCC 13 的 `-Werror`。** U-Boot 2017.09 的 Makefile 硬编码了 `KBUILD_CFLAGS += -fshort-wchar -Werror`，没有开关。`export KCFLAGS="-Wno-error"` 追加在后面才能压住。
3. **按需替换 DDR blob。** rkbin 的 `<CHIP>MINIALL.ini` 里有两处引用（`Path1=` 和 `FlashData=`），用文件名通配一次换掉。

### 两个产物

| 产物 | 内容 | 典型大小 |
|---|---|---|
| `rk356x_spl_loader_v1.23.114.bin` | DDR 训练代码 + SPL 的合体（idblock） | RK356x 481,728 B |
| `rk3576_spl_loader_v1.09.107.bin` | 同上 | RK3576 774,649 B |
| `rk3588_spl_loader_v1.18.113.bin` | 同上 | RK3588 487,872 B |
| `uboot.img` | FIT 容器，含 U-Boot 本体 + BL31/BL32 | 固定 8,388,608 B |

`uboot.img` 之所以是整数 8 MiB，是因为分区布局给它留了 8 MiB 的位置，而 FIT 头里写了 `totalsize`，尾部补零。

### 拼成容器，再落到磁盘

`projects/Rockchip/bootloader/install` 把两个文件拼成一个 16 MiB 的容器 `u-boot-rockchip.bin`：

```
容器偏移 0       ← loader（idblock）
容器偏移 16320   ← uboot.img（16320 × 512 = 8 MiB − 32 KiB）
容器总长         16,744,448 B
```

`projects/Rockchip/bootloader/mkimage` 再用 `dd bs=32k seek=1` 把它写到磁盘 **32 KiB** 处，于是盘上就是：

```
32 KiB（LBA 64）    loader
8 MiB （LBA 16384） uboot.img
```

这个 32 KiB 的偏移是 Rockchip BootROM 的硬约定（LBA 64），不是随便选的。

---

## 三、kernel：编出 Image，但 initramfs 已经缝在里面

### 配置从哪读

很多人会去看源码树里的 `arch/arm64/configs/lubancat_linux_rk356x_defconfig`。**那份从来不参与编译**，它只是随源码带进来的厂商文件，作用是当"原料"。

真正生效的是设备目录里那份：

```
projects/Rockchip/devices/RK3568/linux/lubancat-6.1/linux.aarch64.conf
```

链路是：

```
config/functions:1396   kernel_config_path()     按 devices/$DEVICE/linux/$LINUX/ 优先查找
packages/linux/package.mk:87   PKG_KERNEL_CFG_FILE=$(kernel_config_path)
packages/linux/package.mk:163  cp ${PKG_KERNEL_CFG_FILE} ${PKG_BUILD}/.config
之后 make olddefconfig 把 900 多行扩成 228 KB 的完整 .config
```

这份 conf 的内容 = 厂商 defconfig + 两处必须的改动：

- `CONFIG_SQUASHFS_ZSTD=y`：SYSTEM 用 zstd 打包，内核不认 zstd 就永远进不了系统；
- `# CONFIG_WERROR is not set`：GCC 13 会把老驱动的 `-Waddress` 警告变成致命错误。

### 编出什么

```sh
kernel_make Image dtbs modules
```

| 产物 | 说明 |
|---|---|
| `arch/arm64/boot/Image` | 内核本体，RK3568 上 44,245,504 B，RK3576 上 45,285,888 B |
| `arch/arm64/boot/dts/rockchip/<board>.dtb` | 只把当前板卡这一个拷进镜像 |
| 模块树 | 装到 `usr/lib/kernel-overlays/base/lib/modules/6.1.99-<LOCALVERSION>` |

### 关键：这不是裸内核

LibreELEC 的 `packages/linux/package.mk` 里有这么一句：

```sh
CONFIG_INITRAMFS_SOURCE="$(kernel_initramfs_confs) ${BUILD}/initramfs"
```

意思是编内核的时候把一套 initramfs **编进 Image 里**。这套 initramfs 负责：找到 FAT 分区、挂 `SYSTEM`（squashfs）、起 overlay、`switch_root`。

两个直接后果：

1. 镜像里的 `KERNEL` 文件不是裸 Image，大小 44 MB 左右，比普通内核大；
2. **不能拿厂商 SDK 编的 `Image` 直接替换**。换了不仅没有这套 initramfs，模块路径也会对不上（`6.1.99-rk3568` 这个 LOCALVERSION 与模块树绑定）。

那行 `Run /init as init process` 就是内核交棒给这段 initramfs 的时刻。如果 SYSTEM 的压缩格式不对，卡在这一行之后，看着像"内核卡死"，其实是挂不上根分区。

---

## 四、rootfs：两个东西，别混

### Lakka 侧产出

```
所有包的 makeinstall_target()  →  build/install_pkg/<pkg>
scripts/install 用 tar 合并     →  build/image/system
mksquashfs -comp zstd          →  target/*-<board>.system
```

数字（RK3568 全量 93 个核心）：

| 文件 | 大小 | 说明 |
|---|---|---|
| `*.system` | 928,747,520 B | squashfs，实际进镜像的系统 |
| `*.kernel` | 44,245,504 B | Image 的副本，打包时改名 `KERNEL` |
| `*.tar` | 988,938,240 B | 未压缩包，调试用 |
| `*.img.gz` | 948,924,391 B | 整盘镜像，构建的最终产物 |

### 整盘布局

`scripts/mkimage` 组的盘长这样：

```
+-------+-------------+-------------+-------------------------------------+----------+
|  MBR  |   loader    |  uboot.img  |      boot (FAT32, 2 GiB)            |  rootfs  |
|       |  (idblock)  |    (FIT)    |  KERNEL/SYSTEM/dtb/extlinux         |  32 MiB  |
+-------+-------------+-------------+-------------------------------------+----------+
                                                                   首次启动 grow →
```

| 区域 | 起始 | 长度 | 说明 |
|---|---|---|---|
| MBR | 0 | 32 KiB | 我们自己做分区表（厂商用 GPT，这里用 MBR） |
| loader | 32 KiB / LBA 64 | 到 8 MiB 为止 | BootROM 的硬约定位置 |
| uboot.img | 8 MiB / LBA 16384 | 8 MiB | FIT 容器 |
| boot | 16 MiB / LBA 0x8000 | 2 GiB | FAT32，卷标 LAKKA |
| rootfs | LBA 0x408000 | 32 MiB | ext4，首启撑满整盘 |

boot 分区里的文件：

```
/KERNEL                      44 MB    内核 Image（内含 initramfs）
/SYSTEM                     928 MB    squashfs
/<board>.dtb                         只有一个，当前板卡的
/extlinux/extlinux.conf               LINUX /KERNEL + FDT /<board>.dtb + APPEND ...
```

rootfs 分区（32 MB ext4）里只有一个 `.please_resize_me` 标记文件。首次启动时 `fs-resize` 看到它，就 `parted resizepart` 把分区撑到整盘，然后 `resize2fs`，`/storage` 才有可用空间。

### 所以 update.img 里的三段是什么

| RKFW 里的名字 | 从整盘镜像哪里来 | 大小 |
|---|---|---|
| `uboot` | loader 单独给，`uboot.img` 来自 u-boot 构建 | 8 MiB |
| `boot` | 盘上 p1（FAT）整段抽出 | 2 GiB |
| `rootfs` | 盘上 p2（ext4）整段抽出 | 32 MiB |

`parameter.txt` 就这么写：

```
0x00004000@0x00004000(uboot)
0x00400000@0x00008000(boot:bootable)
-@0x00408000(rootfs)
```

`-` 表示长度不定、由 grow 规则决定。

**换句话说**：如果只把 `rootfs.img` 拿去挂载，会看到里面空空如也——这很正常，它不是系统。

---

## 五、封成 RKFW

`mk-rockchip-update.sh` 做五步：

1. **解压**。`gzip -dc` 解出整盘 img 再用 `dd` 切。不要 `gzip -dc | dd count=...` 直连：`dd` 提前退出会让 gzip 收到 SIGPIPE，脚本在 `set -o pipefail` 下会以 141 中止（这个坑踩过）。
2. **找分区**。解析 MBR，确认 p1 起点是 LBA 0x8000 且文件系统是 FAT32，然后抽出 `boot.img` / `rootfs.img`。
3. **取 loader 和 uboot**。从 `install_pkg/u-boot-*/usr/share/bootloader/` 里取 `*loader*.bin` 和 `uboot.img`。路径要按 `${DEVICE}` 精确定位 `build.Lakka-<DEVICE>.aarch64`——早先用 `ls -d build.Lakka-*.aarch64 | head -1`，两个芯片的构建树并存时会取到另一颗芯片的 loader，打出来的包能刷但起不来。
4. **打 RKAF**。`afptool -pack` 把 uboot / boot / rootfs 三份加 `parameter.txt`、`package-file` 打成一个 RKAF 容器。
5. **套 RKFW 头**。`rkImageMaker -RK<CHIP>` 在 RKAF 外面套一层 Rockchip 固件头（loader 也写进去，供工具识别机型）。

结构大致是：

```
RKFW header (magic 'RKFW' 524b4657，含 loader、机型、时间戳)
└── RKAF payload (magic 'RKAF'，含 parameter.txt + 三个分区镜像)
```

RK3568 那份最终 2,187,252,298 B，RK3576 是 2,186,789,507 B，差异主要来自 loader 大小不同。

### 三个可核对的点

```sh
# 1. 魔数对不对（RKFW）
head -c 4 target/*-update.img | xxd          # 524b 4657

# 2. afptool 打印的 flash_address 与布局是否一致
#    uboot 0x00004000 / boot 0x00008000 / rootfs 0x00408000

# 3. 板卡一致性（脚本自己会做）
#    board check: image uses rk3568-lubancat-2-v2.dtb (matches --board lubancat-2-v2)
```

顺带记一个坑：`afptool -unpack` 不能直接解 `update.img`，那是 RKFW 容器，会报 `check crc failed`；它只能解里面的 RKAF 段。

---

## 六、三个常见误解

**误解一：`rootfs.img` 是系统本体。**
不是。系统本体是 boot 段 FAT 里的 `SYSTEM`，`rootfs` 段只是 32 MB 的 `/storage` 起点，首启自动扩容。

**误解二：`KERNEL` 是裸内核。**
不是，它内嵌了 LibreELEC 的 initramfs，所以能用 `LINUX /KERNEL` 这种方式被 extlinux 直接加载，不需要单独 `INITRD` 行。

**误解三：`img.gz` 和 `update.img` 可以互换。**
不能。`img.gz` 是整盘镜像，写卡后 BootROM 读不到 Rockchip 需要的元数据（实测直接写卡上电串口全无输出）；`update.img` 才是官方工具（SD_Firmware_Tool / RKDevTool）认的格式。对外只交付后者。

---

## 七、完整走一遍的命令

```sh
# 1. 出整盘镜像（构建成功后会自动打包 update.img）
env PATH="$HOME/bin:$PATH" PERL5LIB="$HOME/perl5:$PERL5LIB" \
  ./projects/Rockchip/tools/build-board.sh RK3568 lubancat-2-v2 -y

# 2. 现在 target/ 里有：
#    *.system / *.kernel / *.tar   ← 组装整盘的输入
#    *.img.gz                      ← 整盘镜像
#    *-update.img                  ← 可刷的 RKFW

# 3. 想单独重打（改了 u-boot 或换板之后）
./projects/Rockchip/devices/RK3568/tools/mk-rockchip-update.sh --board lubancat-2-v2

# 4. 验收
dd if=target/xxx.img bs=1 skip=32768   count=4 status=none | xxd -p   # 4c445220
dd if=target/xxx.img bs=1 skip=8388608 count=4 status=none | xxd -p   # d00dfeed
unsquashfs -ll target/xxx.system | grep -c 'libretro.*\.so$'          # 93
```

刷写：SD 卡用 `SD_Firmware_Tool` 选「SD启动」，eMMC 用 `RKDevTool`「升级固件」。刷完拔电 10 秒再上电——这条 vendor 链的首次上电偶发卡在 eMMC 初始化，断电重启即恢复，别当镜像问题查。

---

