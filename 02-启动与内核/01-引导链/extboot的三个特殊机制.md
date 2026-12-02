---
title: extboot的三个特殊机制
summary: extboot如何实现设备树的选择，扩容，以及deb包更新内核
board: [鲁班猫]
soc: RK3588
tags: [U-Boot,  启动]
updated: 2026-11-17
formats: [md]
---


# extboot 镜像里三条特殊机制：设备树、扩容、内核包

前面梳理过 extboot 的启动流程：boot 分区是 ext2，走 distro boot，boot.scr 优先。真拿它干活时还有三个问题：

- 一份镜像要覆盖全系板卡，设备树到底怎么定？
- 分区表写着 rootfs 多大就是多大，刷到 64G 卡上，怎么扩容？
- 内核是 deb 包，装完重启就生效，中间谁做了什么？



---

## 一、全貌

```mermaid
flowchart TD
    A["编译期"] --> B["mk-kernel.sh<br/>do_build_extboot"]
    B --> C["extboot.img<br/>Image-版本 / dtb / uEnv / extlinux / boot.scr / kerneldeb"]
    C --> D["烧写工具写 GPT<br/>rootfs 分区 grow 到卡尾"]

    D --> E["第一次启动"]
    E --> F["boot_init.sh<br/>挂 /boot、装 kerneldeb、建软链"]
    F --> G["重启后：rk-kernel.dtb → dtb/具体板卡.dtb"]

    G --> H["U-Boot: EARLY_DISTRO_DTB<br/>读 /rk-kernel.dtb"]
    H --> I["boot.scr<br/>env import uEnv.txt"]
    I --> J["dtfile<br/>按 dtoverlay 行叠 dtbo"]
    J --> K["booti 交给内核"]

    K --> L["resize-disk.sh<br/>首次启动扩容一次"]
    K --> M["apt/dpkg 装 linux-image<br/>改 uname_r 换内核"]
```

下面开始分析。

---

## 二、设备树：一个软链接决定用哪棵树

### 2.1 三个路径的关系

野火的镜像在 boot 分区里安排了三层：

```
/boot/rk-kernel.dtb          ← 软链接，指向下面 dtb/ 里的某一个
/boot/dtb/                   ← 全系板卡的 dtb 都在这
    rk3566-lubancat-1.dtb
    rk3568-lubancat-2-v1.dtb
    rk3588s-lubancat-4-v1.dtb
    ...
/boot/dtb/overlay/           ← 设备树插件（dtbo）
```

`boot.cmd` 里只有一句加载：

```
load ${devtype} ${devnum}:${distro_bootpart} ${fdt_addr_r} /rk-kernel.dtb
```

U-Boot 不关心你是哪块板子，它只读 `rk-kernel.dtb` 这一个路径。换板卡等于换软链接指向，这是整套机制的关键。

官方文档给的切换命令：

```bash
cd /boot
ln -sf dtb/rk3566-lubancat-1.dtb rk-kernel.dtb
```

这里有个坑：必须用相对路径 `dtb/xxx.dtb`，不能写 `/boot/dtb/xxx.dtb`。`/boot` 在挂载前和挂载后是两个不同的目录树，绝对路径的软链一旦 boot 分区没挂上就会失效，甚至指回 rootfs 里的同名路径。

### 2.2 第一次启动时发生了什么

出厂镜像里，`rk-kernel.dtb` 其实是个普通文件，内容是编译时 `mk-kernel.sh` 复制进去的通用 dtb：

```sh
cp $EXTBOOT_DTB_DIR/${RK_KERNEL_DTS_NAME}.dtb $EXTBOOT_DIR/rk-kernel.dtb
```

rk3588 的 extboot defconfig 里 `RK_KERNEL_DTS_NAME="rk3588-lubancat-generic"`，所以第一次启动用的是 `rk3588-lubancat-generic.dtb`。官方文档的说法是"通用板卡的配置文件，用于第一次启动配置系统"——它存在的意义就是保证一块没配置过的新板子能起来，起来之后才有机会做板卡识别。

识别逻辑在 `debian12/overlay/etc/init.d/boot_init.sh`，这段是真正干活的：

```sh
board_id                      # 读 ADC 两个通道，拼出两位板卡编号
board_info ${BOARD_ID} ${SOC_type}

until [ -e "/dev/disk/by-partlabel/boot" ]; do
    echo "wait /dev/disk/by-partlabel/boot"
    sleep 0.1
done

if [ ! -e "/boot/boot_init" ] ; then
    if [ ! -e "/dev/disk/by-partlabel/userdata" ] ; then
        if [ ! -L "/boot/rk-kernel.dtb" ] ; then
            for x in $(cat /proc/cmdline); do
                case $x in
                root=*)      Root_Part=${x#root=} ;;
                boot_part=*) Boot_Part_Num=${x#boot_part=} ;;
                esac
            done
            Boot_Part="${Root_Part::-1}${Boot_Part_Num}"
            mount "$Boot_Part" /boot
            echo "$Boot_Part  /boot  auto  defaults  0 2" >> /etc/fstab
        fi

        service lightdm stop || echo "skip error"
        apt install -fy --allow-downgrades /boot/kerneldeb/* || true
        apt-mark hold linux-headers-$(uname -r) linux-image-$(uname -r) || true

        ln -sf dtb/$BOARD_DTB /boot/rk-kernel.dtb
        ln -sf $BOARD_uEnv /boot/uEnv/uEnv.txt

        touch /boot/boot_init
        rm -f /boot/kerneldeb/*
        cp -f /boot/logo_kernel.bmp /boot/logo.bmp
        reboot
    else
        # 有 userdata 分区（rkboot 布局），只补 fstab
        echo "PARTLABEL=oem  /oem  ext2  defaults  0 2" >> /etc/fstab
        echo "PARTLABEL=userdata  /userdata  ext2  defaults  0 2" >> /etc/fstab
        touch /boot/boot_init
    fi
fi
```

几个细节值得记。

**`/boot` 是自己挂上去的。** 它从 `/proc/cmdline` 读 `root=` 和 `boot_part=`，把 rootfs 的分区号末位换成 boot 分区号，推出设备节点，挂到 `/boot`，再写进 `/etc/fstab`。这就解释了为什么 rootfs 里那份 fstab 一开始没有 `/boot` 条目——它是第一次启动时才补的。我之前在 overlay 的 fstab 里翻不到，就是找错地方了。

**首次启动会自己装内核包。** `apt install /boot/kerneldeb/*` 把 boot 分区里带的内核 deb 装进系统，然后 `apt-mark hold` 钉住版本。装完清空 `kerneldeb/`，删了就没法重装，所以这一步只跑一次，靠 `/boot/boot_init` 这个标志文件控制。

**判断是不是 extboot 布局**：看有没有 `userdata` 分区。extboot 的分区表只有 uboot、boot、rootfs 三段，没有 userdata，于是走整套配置流程；rkboot 布局有 userdata，就只补 fstab。

**改完必须重启。** 这次软链改动只影响下一次 U-Boot 启动，当前跑的内核还是旧树。

### 2.3 板卡编号从哪来

`board_id()` 读 ADC：

```sh
get_index(){
    ADC_RAW=$(cat /sys/bus/iio/devices/iio:device0/in_voltage${1}_raw)
    declare -a ADC_INDEX=(916 1376 1840 2380 2928 3432 3900 4096)
    for i in 00 01 02 03 04 05 06 07; do
        if [ $ADC_RAW -lt ${ADC_INDEX[$i]} ]; then INDEX=$i; break; fi
    done
}
```

硬件上用 ADC 通道 2、3 分别编码高位和低位，拼成 `00` 到 `77` 的两位编号。`board_info` 里一张大表把它映射到型号：

```sh
elif [[ "$2" == "rk3588s" ]]; then
    case $1 in
        ...
        *)  BOARD_NAME='LubanCat-4-V1'
            BOARD_DTB='rk3588s-lubancat-4-v1.dtb'
            BOARD_uEnv='uEnvLubanCat4-V1.txt'
            ;;
    esac
```

用分压电阻而不是 EEPROM，成本几乎为零，缺点是精度差。`ADC_INDEX` 里相邻两档隔了四百多个 LSB，就是留给误差的余量。电阻虚焊或者电容漏电，编号会跑到隔壁档，表现成"系统认为自己是另一块板"，然后屏幕不亮、网口不通。这种故障从软件侧很难看出来。

### 2.4 硬指定：不想要软链的时候

软链的坏处是跟着板卡走，好处也是。调试时有时想固定用某一棵树，不管 ADC 读成什么。官方文档给了两条路。

在板子上改 `boot.cmd`，把 `/uEnv/uEnv.txt` 和 `/rk-kernel.dtb` 换成实际文件，重新生成脚本：

```bash
sudo vi /boot/boot.cmd     # 改成 uEnvLubanCat2-V3.txt、dtb/rk3568-lubancat-2-v3.dtb
mkimage -C none -A arm -T script -d /boot/boot.cmd /boot/boot.scr
```

或者在 SDK 里改 `kernel/arch/arm64/boot/dts/rockchip/uEnv/boot.cmd`，编译镜像时就带进去。

验证：

```bash
cat /proc/device-tree/compatible
# embedfire,lubancat-2-v3rockchip,rk3568
```

注意 `boot.cmd` 是明文脚本，`boot.scr` 是编译产物。改了 cmd 不重新 mkimage，等于没改。这个坑我踩过一次，改完重启发现毫无变化，回头才想起 scr 还是旧的。

### 2.5 U-Boot 自己也要一份，而且读得比内核早

`CONFIG_ROCKCHIP_EARLY_DISTRO_DTB=y`，路径就是 `rk-kernel.dtb`，实现在 `arch/arm/mach-rockchip/boot_rkimg.c:435`：

```c
static int rockchip_read_distro_dtb(void *fdt_addr)
{
    const char *cmd = "part list ${devtype} ${devnum} -bootable devplist";
    ...
    fs_argv[4] = CONFIG_ROCKCHIP_EARLY_DISTRO_DTB_PATH;   /* "rk-kernel.dtb" */
    do_load(NULL, 0, 5, fs_argv, FS_TYPE_ANY);
    ...
    printf("DTB(Distro): %s\n", ...);
}
```

它比 distro boot 的扫描还早。U-Boot 要拿这份 dtb 去 probe 显示控制器、PMIC，才能点 logo、才能把电供对。配套的 `CONFIG_USING_KERNEL_DTB=y` 意味着 U-Boot 运行时大部分外设节点也取自这份内核 dtb，自己编译的 u-boot dts 只保证串口和 eMMC。所以改 U-Boot 的 dts 经常"没反应"，原因在这里。

### 2.6 设备树插件：不改主树，只打补丁

`/boot/dtb/overlay/` 里是一堆 dtbo，覆盖 40pin 复用、屏幕、相机、CAN、mSATA 这些差异。开关在 `/boot/uEnv/` 的板卡配置文件里：

```
uname_r=6.1.99-rt36-rk3576
initrd=initrd-6.1
cmdline="earlyprintk console=ttyFIQ0 ... rootwait rw rootfstype=ext4"

enable_uboot_overlays=1
#overlay_start

#40pin
#dtoverlay=/dtb/overlay/rk3576-lubancat-can0-m2-overlay.dtbo
#dtoverlay=/dtb/overlay/rk3576-lubancat-i2c0-m1-overlay.dtbo
#msata
#dtoverlay=/dtb/overlay/rk3576-lubancat-sata0-overlay.dtbo
...
#overlay_end
```

删掉行首的 `#` 就是开启，加上就是关闭。这种"注释即开关"的写法很朴素，好处是不用记语法，坏处是没法表达"两个插件互斥"这类约束——两个都开会发生什么，取决于 overlay 自己的实现，运气不好就是启动到一半卡住。

`boot.cmd` 消费这些行：

```
if test "${enable_uboot_overlays}" = "1"; then
    echo [boot.cmd] dtoverlay from /uEnv/uEnv.txt
    dtfile ${fdt_addr_r} ${fdt_over_addr} /uEnv/uEnv.txt ${env_addr_r}
fi
```

`dtfile` 是 SDK 加进 U-Boot 的命令（`u-boot/cmd/dtfile.c`，注册在 179 行）：

```c
U_BOOT_CMD(
    dtfile, 255, 0, do_dtfile,
    "dtoverlay utility commands", dtfile_help_text
);
```

它按 `dtoverlay=` 行把 dtbo 读到 `fdt_over_addr`，再 `fdt apply` 叠到主树上。

同一段脚本里还有个不用配置的机制，用来适配屏幕：

```
i2c md "${eeprom_addr}" 0 1
if test $? -eq 0; then
    setenv plugin_file "${gsdt_plugin0}"
    load ... ${fdt_over_addr} ${plugin_file}
    fdt apply ${fdt_over_addr}
fi
```

上电读屏幕背板 EEPROM，读到什么 ID 就叠对应的 dtbo。插上就亮，不用改配置。变量名里的 gsdt 一般理解为通用屏设备树，这套逻辑只在 `enable_gsdt_auto_load=1` 时启用。

### 2.7 只在 rkboot 下成立的 HWID 选 dtb

U-Boot 里还有一套更硬的机制，`CONFIG_ROCKCHIP_HWID_DTB=y`，实现在 `arch/arm/mach-rockchip/resource_hwid.c`。思路是把多个 dtb 打成一个 resource.img，文件名里编码匹配条件：

```
/*
 * 1. Pack dtbs into resource.img, dtb file name:
 *    - Pattern: ...#_[controller]_ch[channel]=[value]...dtb
 *    - Eg: ...#_saradc_ch1=223#_saradc_ch2=650....dtb
 */
static int hwid_adc_find_dtb(const char *file_name)
```

`resource_read_hwid_dtb()` 遍历 resource.img 里的 dtb 条目，解析文件名中的 ADC/GPIO 条件，读实际值比对（容差 30），命中就返回那个 dtb。

听着和 2.3 节很像，区别在于它需要 resource 分区。extboot 的分区表里没有 resource，这条路走不通。所以 extboot 改用"软链 + overlay"，把选树这件事从 U-Boot 提前到首次启动的用户态脚本里。同一个问题两种解法，代价不同：rkboot 选得准但依赖 resource.img，extboot 灵活但第一次启动要重启一次。

### 2.8 顺带澄清 extlinux.conf 的 devicetreedir

`extlinux.conf` 里写着 `devicetreedir /`，看着像"U-Boot 会按板卡自动挑 dtb"。看 `cmd/pxe.c` 的实现：

```c
} else if (label->fdtdir) {
    f1 = env_get("fdtfile");
    if (f1) { f2 = ""; f3 = ""; f4 = ""; }
    else {
        f1 = env_get("soc");
        f2 = "-";
        f3 = env_get("board");
        f4 = ".dtb";
    }
    snprintf(fdtfilefree, len, "%s%s%s%s%s%s",
             label->fdtdir, slash, f1, f2, f3, f4);
```

优先用环境变量 `fdtfile`，没有就用 `${soc}-${board}.dtb`。Rockchip 的 U-Boot 里这两个变量都不设（`arch/arm/mach-rockchip/` 下搜不到），拼出来是 `-.dtb`，加载失败，这个 label 直接被跳过。

所以实际生效的是 boot.scr 那条路径——distro boot 扫描时 scripts 本来就在 extlinux 之前。`extlinux.conf` 更像是留给不看文档的人一份"看起来能改"的配置，改了不生效，别费劲。

### 2.9 一条限制

官方文档开头有句提醒：切换主设备树和插件的操作，只对 extboot 分区的 Ubuntu 镜像有效，其他镜像不行。原因不难推：这套东西依赖 `/boot` 是独立分区、`boot.scr` 里写了 `dtfile`、rootfs 里有 `boot_init.sh`。rkboot 镜像的 boot 分区是裸 FIT，连文件系统都没有，谈不上软链和 overlay。


---

## 三、扩容：两级，各管各的

### 3.1 分区层归烧写工具

`parameter-extboot.txt` 最后一段是 `-@0x00048000(rootfs:grow)`。这个 `grow` 在 SDK 里的处理（`scripts/partition-helper`）：

```sh
rk_partition_size_readable_to_sector()
{
    case "${SIZE:-grow}" in
        - | 0 | grow)
            echo '-'          # 长度写成 "-"，表示不限
            return 0 ;;
```

`-` 交给烧写工具（upgrade_tool、RKDevTool）解释：写 GPT 时把这块拉到设备末尾。分区表在烧写那一刻定型，跟系统起没起来没关系。

`check-grow-align.sh` 会做构建期检查——开了 DM-verity 又不让改分区大小时，这里会拦下来。

### 3.2 文件系统层归 init 脚本

分区变大，ext4 还是原来那么大，要扩。rootfs 的 overlay 里三个脚本接力：

触发（`debian12/overlay/etc/init.d/resize-disk.sh`）：

```sh
case "$1" in
    start)
        if [ ! -e /var/lib/misc/firstrun ]; then
            /usr/bin/resize-helper
            mkdir -p /var/lib/misc
            touch /var/lib/misc/firstrun
        fi
        ;;
```

分发（`resize-helper`）遍历挂载点交给 `disk-helper`，执行靠这一段：

```sh
resize_part()
{
    [ -f $MOUNT_POINT/.fixed -o -f $MOUNT_POINT/.resized ] && return
    if [ -z "$FSRESIZE" ]; then
        echo "No resize for $FSTYPE"; return
    fi
    remount_part rw
    if eval $FSRESIZE; then
        touch $MOUNT_POINT/.resized
        return
    fi
}

resize_ext2()
{
    check_tool resize2fs BR2_PACKAGE_E2FSPROGS_RESIZE2FS || return 1
    resize2fs $DEV
}
```

三个标记文件别混：`/var/lib/misc/firstrun` 管整个流程只跑一次，`$MOUNT_POINT/.resized` 管这个分区扩过了，`$MOUNT_POINT/.fixed` 表示固定大小不要动。

### 3.3 手动检查与手动扩

```bash
lsblk /dev/mmcblk0
df -h /

# 分区到卡尾了、文件系统没跟上
sudo resize2fs /dev/mmcblk0p3

# 分区本身也没扩（比如 dd 写的整盘镜像）
sudo sgdisk -e /dev/mmcblk0                 # 先把备份 GPT 挪到卡尾
sudo sgdisk -d 3 -n 3:0:0 /dev/mmcblk0      # 删掉重建第 3 分区，用满剩余空间
sudo partprobe /dev/mmcblk0
sudo resize2fs /dev/mmcblk0p3
```

`sgdisk -e` 那步容易忘。GPT 有头尾两份表，卡变大后备份还留在老位置，不挪过去，空间用不上。

### 3.4 buildroot 没有这套东西

`resize-disk.sh / resize-helper / disk-helper` 是 Debian/Ubuntu overlay 里带的。buildroot 的 rootfs 做出来多大就是多大，得手动 `resize2fs`，或者自己往 overlay 里塞一个：

```sh
#!/bin/sh
# /etc/init.d/S00resize
[ -e /var/lib/misc/firstrun ] && exit 0
mkdir -p /var/lib/misc
resize2fs /dev/mmcblk0p3 2>/dev/null
touch /var/lib/misc/firstrun
```

`chmod +x`，编号排在挂载其他分区之前。

---

## 四、deb 包怎么换内核

### 4.1 打包

```sh
do_build_kerneldeb()
{
    rm -f linux-*.buildinfo linux-*.changes
    rm -f linux-headers-*.deb linux-image-*.deb linux-libc-dev*.deb
    run_command $KMAKE bindeb-pkg
}
```

`bindeb-pkg` 用内核树里的 `debian/` 目录（Rockchip 自己维护的那份），另外 `scripts/package/postinst_patch` 会被拼进 postinst。产物三个包，前两个由 `do_build_extboot` 拷进 boot 分区：

```sh
cp ${RK_SDK_DIR}/linux-headers-"$KERNEL_VER"_*.deb $EXTBOOT_DIR/kerneldeb
cp ${RK_SDK_DIR}/linux-image-"$KERNEL_VER"_*.deb   $EXTBOOT_DIR/kerneldeb
```

板子上 `/boot/kerneldeb/` 常年躺着安装包，不用联网也不用交叉编译。第一次启动时 `boot_init.sh` 会自动装一次并清空，之后想重装就得自己 scp 过去。

### 4.2 包里是什么

`dpkg-deb -c` 看一个 image 包：

```
./boot/Image-6.1.99-rt36-rk3576
./boot/System.map-6.1.99-rt36-rk3576
./boot/config-6.1.99-rt36-rk3576
./boot/boot.cmd
./boot/boot.scr
./boot/dtb/
./boot/dtb/overlay/
./boot/uEnv/uEnv.txt
./boot/uEnv/uEnvLubanCat4-V1.txt
```

不是桌面 Linux 那套装到 `/usr/lib/modules` 再 `update-grub`，而是直接往 `/boot` 放文件。`boot.cmd`、`boot.scr` 也会被覆盖，内核包同时负责更新启动脚本本身。

前提是 `/boot` 挂的确实是 boot 分区。上板确认：

```bash
findmnt /boot
# /dev/mmcblk0p2  ext2  /boot
```

不是的话，deb 装完不影响 U-Boot 读到的内容，得先挂上并写进 fstab（第一次启动 `boot_init.sh` 会代劳）。

### 4.3 postinst 的两件事

`kernel/debian/linux-image/DEBIAN/postinst` 第 9 行：

```sh
test -d /etc/kernel/postinst.d && run-parts --arg="6.1.99-rt36-rk3576" \
    --arg="/boot/Image-6.1.99-rt36-rk3576" /etc/kernel/postinst.d
```

跑标准的 kernel 钩子（生成 initramfs 之类），然后做板卡检测：

```sh
if [ -e /boot/build-host ]; then
    echo "Install kernel package"        # 构建机上，跳过
else
    board_id
    board_info ${BOARD_ID} ${SOC_type}
    ln -sf $BOARD_uEnv /boot/uEnv/uEnv.txt
fi
```

`/boot/build-host` 那个判断挺实用：SDK 在主机上构建 rootfs 时也会装这个包，那时没有 ADC 可读，直接跳过。注意 postinst 只补 uEnv 软链，不碰 `rk-kernel.dtb`——换树是 `boot_init.sh` 的活，两者分工不同。

### 4.4 重启后靠 uname_r 生效

boot.cmd 里：

```
env import -t ${env_addr_r} 0x8000
...
load ${devtype} ${devnum}:${distro_bootpart} ${kernel_addr_r} /Image-${uname_r}
```

链路是：

```
uEnv.txt（软链）→ uEnvLubanCat4-V1.txt
   └── uname_r=6.1.99-rt36-rk3576
        └── load /Image-6.1.99-rt36-rk3576
             └── booti
```

换内核版本本质上是改一个字符串。新版 deb 装完，`/boot/uEnv/*.txt` 里的 `uname_r` 已经是新版本，重启自动加载新 Image，旧的留着没人引用。

### 4.5 多版本共存与回滚

boot.cmd 按 `uname_r` 拼文件名，所以 boot 分区可以同时放好几个 Image：

```bash
ls /boot/Image-*

# 回滚：改 uEnv 里的版本号，重启
sed -i 's/^uname_r=.*/uname_r=6.1.99-rt36-rk3576-old/' /boot/uEnv/uEnvLubanCat4-V1.txt
```

`extlinux.conf` 也能写多 label 菜单，但这套镜像实际走 boot.scr，改它没用。换版本改 uEnv，不改 extlinux.conf。

### 4.6 几个容易被忽略的坑

**uEnv.txt 被改成了普通文件。** postinst 里那句 `if [ ! -L ... ]` 意味着：一旦它不再是软链（比如你 `cp` 覆盖过），板卡检测就不会重做，所有板子共用一份配置。

```bash
ls -l /boot/uEnv/uEnv.txt      # 应该指向 uEnvLubanCat4-V1.txt
```

**`dpkg -r` 会删 `/boot/Image-*`。** 删到正在用的那个，重启就起不来。稳妥做法是先装新的、确认能启动，再卸旧的；或者干脆不卸。

**依赖报错。** 单独 `dpkg -i` image 包可能缺依赖，用 `apt install ./xxx.deb` 让它自己解。

**boot 分区 128MB 不经装。** 一个 Image 33MB，加 System.map 和 dtb，两三个版本就满。装之前 `df -h /boot` 看一眼。

---

## 五、一次完整流水线

改一行 dts 到板子上跑起来，实际经过这些：

```sh
# 1. 编内核与 dtb
cd ~/self_linux/kernel-6.1
make ARCH=arm64 lubancat_linux_rk3588_tftp_defconfig
make ARCH=arm64 -j$(nproc) Image dtbs

# 2. 打 deb
make ARCH=arm64 bindeb-pkg -j$(nproc)

# 3. 重建 extboot 镜像（新 Image/dtb/uEnv/kerneldeb 一起打包）
cd ~/self_linux && ./build.sh kernel

# 4a. 整包烧写，grow 在这一步定型
# 4b. 或者只换板子上的文件，调试期更常用
scp linux-image-*.deb root@board:/boot/kerneldeb/
ssh root@board 'dpkg -i /boot/kerneldeb/linux-image-*.deb && reboot'
```

第 4b 条是日常路径，不用重烧，装个包重启就行。

---

## 六、可能被追问的点

**为什么不用 HWID 选 dtb，改成软链加 overlay？**
HWID 方案靠 resource.img，extboot 为了简化布局把这个分区删了。软链方案的粒度更细，同一块板换屏不用换主树，改一行 uEnv 就行。代价是首次启动要重启一次，而且多了一层软链，链错了很难查。

**generic dtb 到底干什么用？**
只保证第一次能起来。起来之后 `boot_init.sh` 会把它换成具体板卡的 dtb，从此不再用。这个名字容易让人误会成"运行时通用树"，其实是一次性的引导树。

**为什么软链必须用相对路径？**
`/boot` 在挂载前后是两个目录树。绝对路径的软链在 boot 分区没挂上时会指向 rootfs 里的空路径，U-Boot 读不到 dtb，直接起不来。

**扩容能不能不做？**
能，rootfs 会固定在参数表里的大小，装点东西就满。`grow` 的意义是同一份镜像适配不同容量的卡。

**resize2fs 一定要首次启动做？**
ext4 支持在线扩容，任何时候跑都行。放首次启动只是省得用户手动操作，注意别在只读挂载时做。

**deb 更新和直接替换 Image 的区别？**
替换 Image 只换内核，dtb、dtb/overlay、boot.cmd/scr、uEnv 都不动。deb 会一并更新这些，还会触发板卡检测。dtb 也变了的时候，走 deb 更稳。

**装完 deb 起不来怎么救？**
串口进 U-Boot，改 `uname_r` 指向旧版本，或者手工 `load` 旧 Image。所以升级前别删旧 Image，这是最便宜的保险。
