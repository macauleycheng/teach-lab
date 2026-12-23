# 为 SONiC 添加新平台

（英文原版：[NEW_PLATFORM_GUIDE.md](NEW_PLATFORM_GUIDE.md)）

以 Accton ECS5550-30X 为实例

阅读指引：

- **第一部分 – 基础知识**：什么是 SONiC 平台、镜像如何启动，以及会遇到的术语。
- **第二部分 – 流程**：为一块全新的板子做移植的通用步骤。
- **第三部分 – 向厂商索取的资料**：一份检查清单。
- **第四部分 – 实例**：ECS5550-30X（Aldrin2，有厂商镜像可参考）和
  ECS4655-30T/30P/54T/54P（AC5X，依据规格书和参考板开发），基于
  `MarvellEmbeddedProcessors/marvell-sonic-buildimage`，逐步对应到第二部分，并记录遇到的问题。
- **附录**：引用的文件。

---

# 第一部分 – 基础知识

## 1. SONiC 中的"平台"是什么

SONiC 镜像由一个通用的、基于 Debian 的操作系统，加上各平台专属的部分组成。添加一个平台，
就是要提供下表中的每一层：

| 层 | 作用 | 在 sonic-buildimage 中的位置 |
|---|---|---|
| 引导程序 / 启动镜像 | 让内核在这块板子上运行起来 | `platform/<asic>/platform_<arch>.conf`、`sonic_fit.its`（arm）、`installer/` |
| 设备树（仅 arm） | 告诉内核有哪些硬件 | `.dtb` 文件，打包进 FIT |
| 内核与驱动 | SoC 支持、CPLD、i2c 多路复用器、风扇、电源、光模块、LED、看门狗、ASIC 内核模块 | `src/sonic-linux-kernel`、`platform/<asic>/sonic-platform-<vendor>/` |
| 平台 API | pmon 和 CLI 使用的 Python `sonic_platform` 包 | 平台软件包，或设备目录中的 `.whl` |
| 设备 / HWSKU 数据 | 端口列表、SAI 配置、ASIC 配置、缓存与 QoS | `device/<vendor>/<onie_platform>/` |
| SAI + SDK | 驱动交换芯片的库 | `platform/<asic>/sai.mk`（及内核模块） |

把所有部分关联起来的名字是 **ONIE 平台字符串**，格式为
`<arch>-<vendor>_<model>-r<rev>`（例如 `arm64-accton_ecs5550_30x-r0`）。
- SONiC 运行时查找 `/usr/share/sonic/device/<onie_platform>/`。
- 安装程序只接受其支持列表中的平台。
- 平台软件包只安装在对应的平台上。

在 ONIE 中用 `onie-sysinfo -p` 查看；在已安装的系统上查看 `/host/machine.conf` 中的 `onie_platform=`。

## 2. SONiC 镜像如何装到设备上并运行

```
build host                         switch
──────────                         ──────
make target/sonic-<asic>.bin  ──►  ONIE (or sonic-installer) runs the .bin
                                     │  installer reads onie_platform, checks platforms_asic,
                                     │  runs platform_<arch>.conf: picks disk, writes boot config
                                     ▼
                                   Bootloader: U-Boot (arm) / GRUB (x86)
                                     │  arm: loads sonic_<arch>.fit, bootm <addr>#<conf>
                                     ▼
                                   Linux kernel (+ dtb on arm) + initrd
                                     │  mounts fs.squashfs as root
                                     ▼
                                   SONiC host OS
                                     │  /usr/share/sonic/device/<onie_platform>/  ← device folder
                                     │  first boot: installs lazy platform package (drivers, sonic_platform)
                                     ▼
                                   containers: database, swss, syncd (loads libsai → ASIC),
                                               pmon (sonic_platform → drivers), bgp, lldp, …
```

每个箭头都是新平台可能失败的地方，所以调试（第二部分 §8）要一层一层进行。

## 3. 术语

**ONIE**（Open Network Install Environment，开放网络安装环境）
交换机自带的一个小型 Linux，用来安装网络操作系统。它通过 `/etc/machine.conf` 中的
`onie_platform` / `onie_machine` 识别设备。SONiC 的 `.bin` 是一个自解压安装程序，
由 ONIE（或 `sonic-installer`）执行。

**U-Boot / GRUB**
引导程序。大多数 arm 交换机使用 U-Boot，x86 交换机使用 GRUB。U-Boot 执行保存在其环境变量中的命令。

**U-Boot 环境变量（"env"）**
保存在 flash（一个 MTD 分区）中的键值对，Linux 下可用 `fw_printenv` 读取、用 `fw_setenv` 写入。
`/etc/fw_env.config` 告诉这些工具环境变量的位置：设备、偏移、大小、擦除块大小（例如
`/dev/mtd1 0x0 0x10000 0x10000`）。SONiC 安装程序会写入 `fit_addr`、`fit_name`、
`fit_conf_name`、`sonic_image_1`、`sonic_image_2`、`bootcmd` 等变量。环境变量错误，
板子就无法启动 SONiC。

**DTS / DTB（设备树源文件 / 二进制）**
arm 上没有 BIOS/ACPI 描述硬件，因此要给内核一棵*设备树*：由节点组成，例如
"地址 X 处的 eMMC 控制器"、"一条在 0x54 有 EEPROM 的 i2c 总线"、"一个 CPLD"，
每个节点带有一个 `compatible` 字符串，用来选择内核驱动。
- `.dts` 是可读的源文件，`.dtb` 是编译后的二进制（`dtc -I dts -O dtb`）。
- dtb 是**板级专属**的。即使 CPU 相同，外设不同的两块板子也需要不同的 dtb。
- 如果某节点的 `compatible` 在内核中没有对应驱动，该设备就不会出现，也不会有明显报错。

**FIT（Flattened Image Tree）**
U-Boot 的启动容器格式。一个 `.fit` 文件包含多个镜像（内核、initrd、dtb），
以及若干命名的*配置*，每个配置选定一个内核、一个 initrd 和一个 dtb。
- `.its` 是文本描述（本身也是设备树语法），用 `data = /incbin/("file")` 列出每个镜像，
  以及加载地址、入口地址和哈希。
- `mkimage -f sonic_fit.its sonic_arm64.fit` 生成 FIT；`dumpimage -l file.fit` 列出其内容。
- U-Boot 用 `bootm <fit_addr>#<conf_name>` 启动某个配置。
- SONiC 在编译时于镜像内部生成 FIT（`build_debian.sh`，约第 773 行）。新的 arm 板子需要在
  `sonic_fit.its` 中添加自己的条目和配置。

**加载地址 / 入口地址**
U-Boot 在跳转前把镜像复制到内存中的位置。这些地址之间、以及与 FIT 本身（`fit_addr`）
都不能重叠，并且必须在有效内存范围内。它们是板级专属的，应向厂商索取或从可用的镜像中获取。

**initrd / initramfs**
内核在启动早期使用的小型根文件系统，用来挂载真正的（squashfs）SONiC 根文件系统。

**SAI**（Switch Abstraction Interface，交换机抽象接口）
SONiC 与 ASIC 厂商库之间的标准 C API（`sai*.h`）。厂商提供 `libsai.so`
（Marvell 的软件包为 `mrvllibsai`）。SAI 有版本（1.14、1.15、1.17 …）；
SONiC 的 sairedis/syncd 是针对特定 SAI 头文件版本编译的，因此厂商库的版本必须与之接近。

**SDK / CPSS / mvcpss.ko**
SAI 之下的 ASIC 厂商底层驱动。Marvell Prestera 上是 CPSS，`mvcpss.ko` 是它的内核模块。
与所有内核模块一样，它必须与运行中的内核匹配（见 *vermagic*）。

**vermagic**
每个 `.ko` 中的一个字符串，例如 `6.1.0-22-2-arm64 SMP mod_unload modversions aarch64`。
vermagic 不匹配的模块会被内核拒绝。预编译模块只能用于编译它的那个内核，所以需要驱动**源码**。

**syncd / swss / orchagent**
SONiC 容器。swss 把配置转换为 ASIC_DB 条目；syncd 调用 SAI 配置硬件。
如果 SAI 无法初始化 ASIC，syncd 失败，所有前面板端口都无法工作。

**pmon / sonic_platform / 平台 API**
pmon 容器运行各守护进程（xcvrd、psud、thermalctld、ledd、syseepromd、pcied）。
它们调用 Python `sonic_platform` 包，该包通过 sysfs 读取平台内核驱动。
`pmon_daemon_control.json` 按平台开关这些守护进程。

**PDDF**（Platform Driver Development Framework，平台驱动开发框架）
一套通用驱动和平台 API，由描述板上 i2c/CPLD 设备的 JSON（`pddf-device.json`）驱动。
可以代替为每块板子手写驱动和 `sonic_platform`。

**HWSKU**
设备目录下的子目录，描述一种端口/速率配置。由 `default_sku`（`<HWSKU> <preset>`，
preset 如 `t1`、`l2`）选择。

**platform_asic**
设备目录中只有一行的文件，必须等于镜像的 `TARGET_MACHINE`（例如 `marvell-prestera`、
`broadcom`）。否则 `build_image.sh` 不会把该平台加入支持列表，安装程序会拒绝安装。

**sai.profile / 厂商 ASIC 配置**
`sai.profile` 保存传给厂商 SAI 的 key=value 设置。ASIC 配置的格式因厂商而异：
- Marvell：`hwId`，以及 `SAI-*.xml`、`ASK-Board/L1/PP-*.xml` 和 `profile.ini`。
- Broadcom：`*.config.bcm`。

这些文件与生成它们的 SAI 版本绑定。Marvell 的 libsai 会用每个 XML 旁边的 `.md5` 文件校验该 XML。
其值为 `md5( md5hex(xml) + "PresteraSaiMd5Secret" )`，写成正好 32 个十六进制字符，
**末尾不能有换行**。`.md5` 错误或带换行时，syncd 会报 `XML_PARSER_RET_CODE_INTEGRITY_FAILED`。

**port_config.ini**
把 SONiC 端口名（`Ethernet0`…）映射到 ASIC lane、别名、速率、FEC 和前面板编号。

**platform.json / hwsku.json**
机箱清单（风扇、电源、温度传感器、光模块）以及较新 SONiC 功能（动态端口拆分、CLI）
使用的接口/拆分定义。

**延迟安装（Lazy install）**
列在 `_LAZY_INSTALLS` 中的平台软件包包含在镜像中，但只在首次启动时、且只在对应平台上安装。

**QEMU 多架构编译**
在 amd64 主机上编译 arm64 时，arm64 程序在 QEMU 用户态模拟下运行，基本是单线程，
速度慢 5–20 倍。无论 CPU 有多少核，`make configure` 和编译都要几个小时。使用 arm64 编译主机可以避免。

---

# 第二部分 – 新平台的移植流程

以下步骤按通常的调试顺序排列。每一步说明需要产出什么，第四部分展示了 ECS5550-30X 的实际情况。

## 4. 开始前先确定

- **ASIC + SAI 是否可用是硬性前提。** 没有该 ASIC 的厂商 `libsai`，或没有与其 SAI 头文件
  匹配的 SONiC 分支，系统可以启动，但前面板端口永远无法工作。要首先确认这一点。
- **根据 SAI 选择 SONiC 分支**，而不是反过来。
- **CPU 架构**：x86_64（GRUB，无设备树）或 arm64/armhf（U-Boot + dtb + FIT）。§7 因架构而异。
- **是否有 ONIE？** 如果没有，需要先把 ONIE 移植到板子上，或使用厂商专用的安装方式。
- **是否有可用的厂商 SONiC 镜像？** 如果有，大部分输入可以从中提取（见第四部分）；
  如果没有，下面所有内容都要由厂商或你自己提供。
- **ONIE 平台字符串**：设备目录、平台软件包和安装程序 case 使用同一个字符串。
- **编译主机**：针对 arm 目标，尽量使用 arm64 编译主机（见上面的 QEMU）。

## 5. 设备目录：`device/<vendor>/<onie_platform>/`

括号中的数字表示本仓库中有多少个设备目录包含该文件，可作为参考：

| 文件 | 必要性 | 用途 |
|---|---|---|
| `default_sku` | 必需（250） | `<HWSKU> <preset>` |
| `platform_asic` | 必需（244） | 必须等于 `TARGET_MACHINE` |
| `installer.conf` | 常用（199） | 串口速率、额外的内核命令行参数 |
| `platform.json` | 强烈建议（148） | 硬件清单和接口/拆分定义 |
| `pmon_daemon_control.json` | 常用（139） | 运行哪些 pmon 守护进程 |
| `sensors.conf` | 常见（118） | lm-sensors 标签和阈值 |
| `pcie.yaml` | 常见（106） | pcied 期望的 PCIe 设备（`pcieutil generate`） |
| `system_health_monitoring_config.json` | 常见（104） | system-health 忽略的项目 |
| `platform_components.json` | 常见（97） | `fwutil` 使用的固件组件 |
| `platform_env.conf` | 视 ASIC 而定（69） | ASIC 驱动环境变量（主要是 Broadcom） |
| `media_settings.json` | 常见（49） | 按光模块类型设置 SerDes 预加重（xcvrd） |
| `fancontrol`、`thermal_policy.json` | SONiC 负责风扇控制时 | |
| `platform_reboot` | 重启需要通过 CPLD/断电时 | |
| `pddf_support` | 使用 PDDF 时 | |

每个 HWSKU 目录 `device/<vendor>/<onie_platform>/<HWSKU>/`：

| 文件 | 必要性 | 用途 |
|---|---|---|
| `port_config.ini` | 必需（365） | 名称、lane、别名、速率、编号、（fec、autoneg） |
| `sai.profile` | 必需（362） | 传给厂商 SAI 的参数 |
| 厂商 ASIC 配置 | 必需 | Marvell XML 文件组 / Broadcom `.config.bcm` / … |
| `hwsku.json` | 建议（178） | 每个端口的默认拆分模式 |
| `buffers.json.j2`、`buffers_defaults_t0/t1.j2`、`pg_profile_lookup.ini`、`qos.json.j2` | 正式使用的配置（约 130–190） | MMU 缓存、PFC、QoS，数值由 ASIC 厂商提供 |

来自**硬件设计**（原理图或厂商）的数据：
- 前面板端口 → ASIC lane 的映射、lane 极性/交换、每个端口的速率。
- 每个端口、每种介质类型的 SerDes 调校参数。
- i2c 拓扑：哪条总线/多路复用通道连接到每个光模块 EEPROM、电源、风扇控制器、温度传感器
  以及系统 EEPROM（基础 MAC 地址在这里，SONiC 通过 `decode-syseeprom` 读取）。
- CPLD 寄存器表：光模块在位/复位/低功耗模式、LED、风扇 PWM、电源状态、复位原因、看门狗。
  要**每个型号**都确认：同一系列的不同型号可能使用不同的 CPLD 寄存器表（ECS4655 的 30 口与 54 口不同）。
- 哪些部件根本不存在：风扇是固定的还是可热插拔、有没有电源监控。不存在的硬件要关闭对应的
  pmon 守护进程（`skip_psud` 等）。

没有厂商 ASIC 配置？以同一芯片的 ASIC 厂商参考板为起点（例如 AC5X 用
`arm64-marvell_rd98DX35xx-r0`）：按你的板子修改 MAC→PHY 映射、PHY 地址、SMI/XSMI 总线、
MPP 引脚和 LED 流，删除不存在的端口（SAI 端口列表中也要删除），再重新签名 XML
（见第一部分 `sai.profile`）。如果有同系列其他板子的可用镜像，逐段对比其 XML。

整个 `device/` 目录由 `sonic-device-data` 打包到镜像的 `/usr/share/sonic/device/`，
不需要修改任何 `.mk` 文件。

## 6. 平台软件包：驱动 + `sonic_platform`

以现有的 Marvell 目录结构为模板：

```
platform/marvell-prestera/sonic-platform-marvell/
├── <board>/
│   ├── modules/ or utils/   # kernel drivers (CPLD, i2c mux, fan, PSU, SFP, LED, wdt)
│   ├── sonic_platform/      # Python platform API (chassis, sfp, psu, fan, thermal, eeprom, watchdog, component)
│   ├── service/             # systemd unit(s) for platform init (load modules, instantiate i2c devices)
│   ├── scripts/
│   └── setup.py             # builds sonic_platform-*.whl
└── debian/
    ├── control              # add a binary package sonic-platform-<board>
    ├── rules                # build modules against $(KVERSION), build the wheel
    ├── sonic-platform-<board>.install
    └── sonic-platform-<board>.postinst
```

在编译系统中注册（参照 `platform-marvell.mk` 的写法）：
```make
MYBOARD_PLATFORM = sonic-platform-myboard_1.0_$(CONFIGURED_ARCH).deb
$(MYBOARD_PLATFORM)_PLATFORM = arm64-vendor_myboard-r0       # = ONIE platform string
$(eval $(call add_extra_package,$(AC5X_RD98DX35xx_PLATFORM),$(MYBOARD_PLATFORM)))
```
然后加入 `one-image.mk`：`$(SONIC_ONE_IMAGE)_LAZY_INSTALLS += $(MYBOARD_PLATFORM)`。

减少工作量的方法：
- **PDDF**：在 `pddf-device.json` 中描述设备，添加 `pddf_support`，复用通用驱动和 API，
  前提是硬件符合它的模型。
- 先**只实现 `eeprom` 和 `sfp`**，关闭其他 pmon 守护进程，之后再补电源/风扇/温度/LED。

## 7. 内核、引导与 SAI 集成

内核（`src/sonic-linux-kernel`）：
- 通过 `patch/kconfig-inclusions`（以及 `config.local/<arch>/config.sonic`）启用缺少的
  SoC / eMMC / 以太网 / i2c / SPI / GPIO 选项。
- 检查 SoC 的 DMA 限制。厂商内核常带有 SONiC 内核没有的补丁（bounce pool、保留内存），
  此时 dtb 中对应的属性会被默默忽略。AC5X 上的症状：`mmcblk0: ... 0 B`、没有分区、
  "Gave up waiting for root file system device"。用 `mem=2G` 测试确认，
  再用内核命令行参数或内核补丁修复。
- 板子需要的厂商内核补丁放在 `patches-sonic/` 下。
- 树外驱动放在平台软件包中（§6），用 SONiC 内核头文件编译。

arm（U-Boot）：
1. 获取或编写板子的 `.dts`。编译出 `.dtb`，并确保它在 `mkimage` 运行前已在 rootfs 中。
   放在设备目录或平台软件包中都可以。
2. 在 `platform/<asic>/sonic_fit.its` 中添加 kernel/initrd/fdt 镜像和一个 `conf_<board>`，
   使用安全的加载地址。
3. 在 `platform/<asic>/platform_<arch>.conf` 中为 ONIE 平台字符串添加 `case` 条目：启动盘
   （`mmc_bus` / `scsi_bus`）、`fit_conf_name`、`fit_addr`、`fdt_addr`、`initrd_addr`、
   `FW_ENV_DEFAULT`。没有该条目时，安装程序会退回默认值（其他板子的 dtb 和地址），板子无法启动。
4. 在安装程序写入之前确认 U-Boot 环境变量的位置（`/proc/mtd`、厂商文档）。错误的
   `fw_env.config` 可能破坏环境变量。dtb 中的 SPI 分区表要与 ONIE 一致，这样 `/dev/mtdN`
   在 ONIE 和 SONiC 中指向同一个分区。安装程序把所有 `fw_setenv` 输出都丢到 `/dev/null`；
   在安装结束时打印结果（`fw_printenv sonic_version_1 fit_name`），写入失败才看得到。
5. 磁盘布局：为该板子设置 `demo_part` 和分区逻辑。没有时安装程序会退回 `default_platform.conf`，
   它会追加一个固定大小的 msdos 分区，可能报 "location … outside of the device"。
   保留 ONIE 自己的分区（如 `ONIE-BOOT`、`ONIE-TIP-CA-CERT`），并为新机器创建它还没有的分区。
6. 必须在 Linux 之前执行的板级 U-Boot 步骤（例如关闭 CPLD 看门狗，`plat_init`），
   由安装程序写入 `bootcmd`。

x86（GRUB）：
- 没有 dtb/FIT。`installer.conf` 设置 `CONSOLE_SPEED`，可选 `CONSOLE_PORT` / `CONSOLE_DEV`，
  以及 `ONIE_PLATFORM_EXTRA_CMDLINE_LINUX`。
- 默认的 x86 安装程序通常可以直接使用。平台的特殊处理放在 `installer.conf` 或平台软件包中。

SAI（`platform/<asic>/sai.mk`）：
- 把 SAI 版本 / URL 指向厂商软件包（或本地镜像），并确保 syncd 容器依赖它。
- 如果 SAI 需要内核模块（例如 mvcpss），在平台软件包中用源码为 SONiC 内核编译。

编译：
- 在 `rules/config.user`（不纳入 git）中提高软件包并行数，例如 `SONIC_CONFIG_BUILD_JOBS = 8`。
- `make configure PLATFORM=<asic> PLATFORM_ARCH=<arch>`，然后
  `make target/sonic-<asic>-<arch>.bin`。
- 提交本地对编译系统的修改。未提交的补丁和 `config.user` 不会随仓库到另一台编译服务器，
  而且任何被修改的已跟踪文件都会让镜像版本带上 `-dirty-<时间戳>`。
- `make` 不会重新编译它认为已是最新的目标：
  - 其他板子留下的旧 `target/sonic-<asic>-<arch>.bin` 被视为"最新"；
  - rootfs（`target/*__rfs.squashfs`）不依赖 `device/` 中的文件。
  修改设备目录或换板子后，把这些目标移走。
- 在同一目录开始新的编译前，完全停止上一次编译（所有 `make`、slave 容器、QEMU binfmt 辅助进程）。
  延迟执行的 `binfmt --uninstall` 会破坏新编译的 arm64 模拟（`Exec format error`）。

## 8. 调试顺序与检查项

一次一层，并接上串口。设备上已有 SONiC 镜像时用 `sonic-installer` 安装（会保留旧镜像作为备用）。
通过 ONIE 安装会清除旧镜像。

| 步骤 | 目标 | 检查 |
|---|---|---|
| 1 | 镜像安装成功、内核启动 | 串口出现登录提示；`uname -r`；`dmesg` 无 panic |
| 2 | 管理网口 | `ip -br addr`，SSH 登录 |
| 3 | 存储 / 分区正常 | `df -h /host`、`sonic-installer list` |
| 4 | 平台驱动加载 | `lsmod`、`i2cdetect -l`、`/sys/bus/i2c/devices/` |
| 5 | 系统 EEPROM | `show platform syseeprom`、`decode-syseeprom -m`（基础 MAC） |
| 6 | 平台 API | `python3 -c "import sonic_platform.platform as p; c=p.Platform().get_chassis(); print(c.get_name())"` |
| 7 | pmon 守护进程，逐个检查 | `docker exec pmon supervisorctl status`；`show platform psustatus/fan/temperature` |
| 8 | 光模块 | `sfputil show presence`、`show interfaces transceiver eeprom` |
| 9 | SAI / syncd 启动 | `docker ps`（syncd 为 Up）、在 `/var/log/syslog` 中查找 `create_switch` 错误 |
| 10 | 端口与链路 | `show interfaces status`，插线，检查 oper up 以及速率/FEC |
| 11 | 流量 / 二层 / 三层 | 跨端口 ping、VLAN、按需测试 BGP |
| 12 | 回归测试 | 如有条件，运行 `sonic-mgmt` 平台测试（`tests/platform_tests/`） |

技巧：
- 如果完整初始化失败，用**精简的 `port_config.ini`**（少数几个端口）启动 syncd，
  以区分 lane 映射错误与 SAI 或驱动错误。
- 在步骤 1–3 通过之前保留备用镜像。在 U-Boot 提示符下输入 `run sonic_image_2` 可启动上一个镜像。
- 记录从厂商获取的每个值（地址、i2c 总线、lane 映射）及其来源。
- ONIE 的 `/tmp` 在内存中。把 1 GB 的镜像复制到那里再安装，可能导致 ONIE 内存不足；
  请改用 HTTP 地址安装。
- 在 U-Boot 提示符下手动调试启动：`run sonic_boot_load`，自己设置 `bootargs`，
  `bootm ${fit_addr}#<conf>`。`setenv` 要分短行输入，在串口上粘贴长行会丢字。
  调试时去掉 `panic=`：只要有 `panic=` 参数，Debian 的 initramfs 就会重启或停机，
  而不会进入 `(initramfs)` shell。
- 确认系统 EEPROM 中确实是 ONIE TLV 数据（在 ONIE 中运行 `onie-syseeprom`）。
  否则 `syseepromd` 会失败，基础 MAC 会退回使用 U-Boot 中的值。

## 9. 提交到上游（可选）

要把平台合入 `sonic-net/sonic-buildimage`：
- 设备目录、平台软件包和 `.mk` 修改放在一个 PR 中；ASIC/SAI 版本升级单独一个 PR。
- 闭源的厂商二进制（SAI、SDK）通过 URL 下载，不提交到仓库。
- 评审者通常会要求提供 `platform.json`、`hwsku.json`、可用的平台 API 以及通过的平台测试。

---

# 第三部分 – 向平台厂商索取的资料

要索取**源码**，而不只是二进制。二进制与某个内核、某个 SONiC 分支绑定，一旦升级就无法使用。

## 10. 检查清单

### 10.1 标识与基线
- [ ] ONIE 平台字符串和机器名（`onie_platform`、`onie_machine`）。
- [ ] 厂商镜像所基于的 SONiC 分支、提交和内核版本。
- [ ] 一个可用的参考镜像（用于对比、提取和备用）。
- [ ] 如果没有 ONIE：ONIE 移植或其他安装方式。

### 10.2 硬件设计
- [ ] 原理图，或至少：端口→lane 映射、lane 极性/交换、i2c 拓扑、**每个型号**的 CPLD 寄存器表、
      EEPROM 地址与格式（TLV）。
- [ ] 风扇是固定的还是可热插拔、是否有电源监控。
- [ ] 硬件规格书 / 框图（CPU、内存、ASIC、管理口 PHY）。

### 10.3 引导
- [ ] 板子的设备树**源码**（`.dts`），以及它需要的内核补丁。
- [ ] U-Boot 环境变量布局：`fw_env.config` 内容和 MTD 分区表。
- [ ] 内存大小，以及 FIT、内核、dtb、initrd 的安全加载地址。
- [ ] 启动存储（eMMC / SATA / USB）、设备路径、ONIE 期望的分区布局
      （哪些分区属于 ONIE、必须保留）。
- [ ] SoC 的 DMA 限制及相关的厂商内核补丁。
- [ ] 看门狗：启动过程中如何、何时关闭。
- [ ] 串口与波特率、如何进入 U-Boot 提示符、如何恢复。
- [ ] 必需的内核命令行参数（例如 hugepages、`pci=pcie_bus_safe`）。
- [ ] 必需的内核配置选项（SoC、eMMC、以太网、i2c、SPI、GPIO）。

### 10.4 ASIC（SAI / SDK）
- [ ] 为**你的** SONiC 分支编译的 `libsai`（说明你需要的 SAI 版本），附发布说明。
- [ ] SDK 内核模块**源码**（Marvell：mvcpss / CPSS 驱动），或针对你所用内核编译的版本。
- [ ] SAI 加载的固件文件（SerDes、service CPU、PHY）。
- [ ] 每种端口配置的 HWSKU 文件，需为该 SAI 版本生成。
- [ ] 每个端口、每种介质的 SerDes 调校参数（`media_settings.json`），以及各速率的 FEC。
- [ ] 该 ASIC 与端口配置的缓存 / QoS / PFC 参数。
- [ ] SAI/SDK 二进制的再分发许可。

### 10.5 平台外设
- [ ] 内核驱动**源码**：CPLD/FPGA、i2c 多路复用器、风扇、电源、温度传感器、
      SFP/QSFP（optoe）、LED、看门狗、系统 EEPROM。
- [ ] `sonic_platform` Python **源码**，或 PDDF 的 `pddf-device.json`。
- [ ] `platform.json` / `hwsku.json`（硬件清单与拆分能力）。
- [ ] 支持的 pmon 守护进程（`pmon_daemon_control.json`）。
- [ ] 模块加载顺序以及平台初始化服务。
- [ ] 期望的 PCIe 设备（`pcie.yaml`）、传感器阈值（`sensors.conf`）。
- [ ] `platform_components.json` 所需的固件组件（CPLD/FPGA/BIOS/U-Boot）。
- [ ] 重启 / 断电方式以及复位原因寄存器。
- [ ] Debian 打包 / `.mk` 集成（如果厂商有的话）。

### 10.6 支持
- [ ] 厂商镜像的已知问题和测试结果。
- [ ] 系统 EEPROM 的烧写方法（TLV 字段、写保护控制）。
- [ ] SAI 问题的联系人（`hwId`、不同版本之间配置格式的变化）。

---

# 第四部分 – 实例：Accton ECS5550-30X 与 ECS4655

## 11. 基本情况

| 项目 | 值 |
|---|---|
| 板子 | Accton ECS5550-30X，24x10G + 6x100G |
| ONIE 平台字符串 | `arm64-accton_ecs5550_30x-r0` |
| CPU | Marvell CN9130（ap807），arm64，4 核，4 GB 内存 |
| ASIC | Marvell Aldrin2（`hwId=ALDRIN2`） |
| 设备上的厂商镜像 | SONiC `Lite-1.10.0-rc1_202405_arm64_ols`（202405，Debian 12，内核 6.1.0-22-2），syncd/swss 为 Up |
| 厂商 SAI | `mrvllibsai 1.15.1-1`（SAI 1.15.1，Release P5.0.0） |
| 目标代码树 | `marvell-sonic-buildimage`：Debian 13，内核 6.12.41，Marvell SAI 1.17.1-21，sairedis 头文件 SAI 1.17.5 |

这是 §4 中的**简单情况**：设备上有可用的厂商 SONiC 镜像，大部分输入可以直接从中复制，
无需向厂商索取。

状态：已完成设备目录、FIT 条目和安装程序 case，镜像可以编译。

## 12. 第二部分各步骤的实际做法

| 第二部分步骤 | ECS5550-30X |
|---|---|
| §4 确定 | 有厂商 SAI，但版本是 1.15.1，比代码树的 1.17.x 旧（未解决的风险）。arm64 + U-Boot。有 ONIE。有参考镜像 → 提取。 |
| §5 设备目录 | 从厂商镜像复制；修改了 2 个文件（§13.4） |
| §6 平台软件包 | **跳过。** 厂商模块是为 6.1 内核编译的，且没有源码 → 暂无风扇/电源/光模块/LED |
| §7 内核 | 未修改；尚未检查该 SoC 的 `.config` |
| §7 引导 | 厂商 dtb + 新的 FIT 条目 + 新的安装程序 case（§13.4） |
| §7 SAI | 直接使用代码树自带的 Marvell SAI 1.17.1-21，是否支持 Aldrin2 未知 |
| §7 编译 | `rules/config.user` 中 `SONIC_CONFIG_BUILD_JOBS = 8`；configure 在 QEMU 下运行（很慢） |
| §8 调试 | 待进行 |

## 13. 详细步骤

### 13.1 识别设备（不要假设）
在运行中的厂商镜像上：
```
cat /host/machine.conf          # onie_platform=arm64-accton_ecs5550_30x-r0
cat /etc/sonic/sonic_version.yml
docker ps -a                    # syncd/swss Up → the vendor SAI works on this box
ls /usr/share/sonic/device
```
教训：第一次提取的 SAI（笔记在 `ecs5550-54x-202405/`）来自一台 **ECS5550-54X**（48x10G），
而目标是 **30X**。两者的 HWSKU XML 和端口映射都不同。

### 13.2 提取 SAI 和板级数据（只读）
输出：一个本地工作目录（`~/sai-extract-30x/`，已删除；仍需要的文件在本仓库中，见附录）。
方法：[SAI_EXTRACT_GUIDE.md](SAI_EXTRACT_GUIDE.md)。
- SAI 在 syncd 的**容器镜像**中，不在主机上。运行
  `docker run --rm --network none --entrypoint sh <syncd image>`，然后用
  `dpkg -L` + `dpkg -s` + `dpkg-deb --root-owner-group -b` 重新打包。
- 结果：`mrvllibsai_1.15.1-1_arm64.deb`；`libsai.so` 的 sha256 与容器中的一致。
- 陷阱：用 `dpkg -s` 重建 `DEBIAN/control` 时，要删除整个 `Conffiles:` 段，包括缩进的续行，
  否则 `dpkg-deb` 会失败。
- 另外保存了：设备目录（tgz）、`mvcpss.ko`、平台软件包文件列表、`sonic_platform` Python 源码和版本信息。

### 13.3 提取引导信息
```
cat /etc/fw_env.config; cat /proc/mtd
ls -l /sys/block/                     # eMMC = mmc0:0001 → /dev/mmcblk0
sudo fw_printenv                      # contains passwords/keys: don't publish
ls /host/image-*/boot/                # vendor dtbs, sonic_fit.its, sonic_arm64.fit
```

| 项目 | 值 |
|---|---|
| 启动存储 | eMMC `mmc0:0001`，SONiC 在第 3 分区 |
| U-Boot 环境变量 | `/dev/mtd1 0x0 0x10000 0x10000` |
| `fit_addr` | `0x10000000` |
| 内核加载/入口地址 | `0x5480000` |
| dtb 加载地址 | `0x5400000` |
| `initrd_addr` | `0xa00000`（ramdisk 原地使用，未压缩） |
| FIT 配置 | `conf_ecs5550-30x` |
| dtb | `ecs5550-30x.dtb`（compatible 为 `marvell,cn9130-db-A`，另有 Accton CPLD 节点） |

### 13.4 在 `~/marvell-sonic-buildimage` 中新增/修改的文件

1. `device/accton/arm64-accton_ecs5550_30x-r0/`（新增）
   - `Accton-ECS5550-30X/`：原样复制（sai.profile、profile.ini、port_config.ini、
     SAI/ASK XML 及 md5）。`.md5` 使用 Marvell 自己的算法，而不是普通的 `md5sum`，所以不要重新生成。
   - `default_sku`（`Accton-ECS5550-30X l2`）、`installer.conf`、
     `system_health_monitoring_config.json`、`plugins/`、
     `sonic_platform-1.0-py3-none-any.whl`：原样复制。
   - `platform_asic`：**已修改** `marvell` → `marvell-prestera`（等于本代码树的 `TARGET_MACHINE`）。
   - `pmon_daemon_control.json`：**已修改**。关闭 ledd、xcvrd、psud、thermalctld 和 pcied，
     它们的驱动无法在 6.12 内核上加载。
   - `ecs5550-30x.dtb`：厂商 dtb。它在 `mkimage` 运行前已位于 rootfs 的
     `/usr/share/sonic/device/...` 中。
2. `platform/marvell-prestera/sonic_fit.its`：新增 `kernel_aldrin2`、`ramdisk_aldrin2`、
   `fdt_ecs5550-30x`、`conf_ecs5550-30x`。
3. `platform/marvell-prestera/platform_arm64.conf`：新增 `arm64-accton_ecs5550_30x-r0)` case
   （eMMC 总线、FIT 配置名）和一段地址设置（`fdt_addr`、`fit_addr`、`initrd_addr`、`FW_ENV_DEFAULT`）。
4. `rules/config.user`（不纳入 git）：`SONIC_CONFIG_BUILD_JOBS = 8`。本代码树默认为 1。

FIT 配置名特意与厂商的一致（`conf_ecs5550-30x`）。安装程序的备用项 `sonic_image_2` 会用
*当前的* `fit_conf_name` 启动旧镜像，这样厂商镜像仍然可以启动。

### 13.5 已完成的验证（仅静态）
- 对 `platform_arm64.conf` 运行 `sh -n` / `dash -n`（ONIE 用 sh 执行它）。
- 用 30X 真实的 `machine.conf` 执行 case 段，得到预期的值。
- `mkimage` 2025.01 用修改后的 `.its`（虚拟的 kernel/initrd）生成了 FIT；
  `dumpimage` 显示 `conf_ecs5550-30x` → kernel 0x05480000、dtb 0x05400000。
- `dtc` 能解析厂商 dtb。
- 模拟 `build_image.sh` 的设备列表：30X 包含在内。

### 13.6 后续步骤
```
# after configure finishes
make target/sonic-marvell-prestera-arm64.bin
# on the switch: install, keeping the vendor image as fallback
sudo sonic-installer install <image>.bin
```
保持串口连接（115200 8N1）。如果新镜像无法启动，在 U-Boot 提示符下输入 `run sonic_image_2`
启动厂商镜像，然后按 §8 进行。

## 14. 遇到的问题与教训

| 问题 | 原因 | 教训 |
|---|---|---|
| 提取的 SAI/XML 与目标不符 | 从 54X 提取，目标是 30X | 提取前先查看 `machine.conf` |
| SSH 登录失败 | 密码大小写不同 | 确认账号密码；失败 2 次就停止，避免被锁定 |
| 重新打包 syncd 时 `dpkg-deb` 报错 | control 中残留 `Conffiles:` 续行 | 删除整个段 |
| 安装程序不提供该板子 | `platform_asic` ≠ `TARGET_MACHINE` | 使用代码树的 ASIC 名，而不是厂商的 |
| `.md5` ≠ XML 的 `md5sum` | Marvell 专用的校验算法 | 原样复制，或按第一部分的算法重新签名 |
| 厂商内核模块无法使用 | 为 6.1.0-22-2 编译；代码树用 6.12.41（vermagic） | 索取驱动**源码** |
| SAI 版本差距 | 厂商 1.15.1，代码树头文件 1.17.5 | 让分支匹配 SAI，或取得更新的 SAI |
| 没有该板子的引导配置 | 安装程序 `case` 中没有条目 → dtb/地址错误 | 把板子加入 `platform_<arch>.conf` 和 `sonic_fit.its` |
| `make configure` 非常慢 | arm64 slave 镜像在 QEMU 下编译 | 使用 arm64 编译主机，或 `CROSS_BLDENV=1`（此处未测试） |
| 编译一次只跑一个软件包 | 本代码树中 `SONIC_CONFIG_BUILD_JOBS = 1` | 在 `rules/config.user` 中覆盖 |
| 本地修改在其他服务器上没有 | `Makefile.work` / Dockerfile 补丁和 `config.user` 未提交 / 不纳入 git | 提交到一个分支，或导出补丁 |

本次移植仍存在的风险：
- SAI：代码树的 Marvell SAI（1.17.1-21）可能不支持 `hwId=ALDRIN2`，1.15 的 XML 也可能与之不匹配。
  即使系统能启动，syncd 也可能失败。
- 内核：未检查 6.12 的 `.config` 是否包含该板需要的 eMMC（Xenon）、mvpp2 和 i2c 驱动。
- dtb 是为 6.1 内核制作的，Accton CPLD 节点在 6.12 上没有驱动。
- 在用源码重新编译平台驱动之前（§6），没有风扇/电源/光模块/LED 支持。

## 15. 第二个实例：Accton ECS4655-30T/30P/54T/54P（AC5X）

### 15.1 基本情况

| 项目 | 值 |
|---|---|
| 板子 | ECS4655-30T/30P（24x2.5G + 6xSFP28）、54T/54P（32x1G + 16x2.5G + 6xSFP28）；ECS4155 硬件相同，只是二层功能集 |
| ONIE 平台字符串 | `arm64-accton_ecs4655_{30t,30p,54t,54p}-r0` |
| SoC / ASIC | Marvell AC5X（98DX35xx），交换芯片与双核 Cortex-A55 集成在一颗芯片中，4 GB 内存，16 GB eMMC |
| SAI | Marvell `mrvllibsai` 1.17.1-21，`hwId=AC5XRD` |
| 输入资料 | 硬件规格书、54 口 CPLD 规格书、厂商 ECOS 源码、Marvell AC5X 参考板，后来又拿到 30T/30P 的厂商 SONiC 安装程序 |

这是 §4 中的**困难情况**：一开始没有可用的 SONiC 镜像，因此设备目录、dtb 和平台软件包都是自己编写的，
拿到厂商安装程序后再修正。

### 15.2 实际做法

| 第二部分步骤 | ECS4655 |
|---|---|
| §5 设备目录 | 用脚本从 AC5X 参考板生成：PHY 映射、SMI/XSMI 总线、LED 流、各型号的 SAI 端口列表，重新签名 `.md5` |
| §6 平台软件包 | 一个源码目录生成四个软件包。Python `sonic_platform` 通过 SMBus 访问 CPLD（不需要内核模块）；另有风扇控制服务 |
| §7 内核 | 未修改；eMMC 通过内核命令行参数修复（见下） |
| §7 引导 | 参考板 dtb（SPI 分区与 ONIE 一致）、FIT 条目、安装程序 case（`demo_part=3`）、ONIE-TIP-CA-CERT 分区、`plat_init` 看门狗 |
| §7 SAI | 使用代码树自带的 Marvell SAI |

### 15.3 遇到的问题与教训

| 问题 | 原因 | 解决 / 教训 |
|---|---|---|
| 安装时 ONIE 内存不足 | 镜像复制到 ONIE `/tmp`（内存） | 用 HTTP 地址安装 |
| "location … outside of the device" | 没有该板子的分区逻辑 → 走了通用的 msdos 分区 | 平台 case 设 `demo_part=3`，用 sgdisk，保留 ONIE 分区 |
| 安装后 U-Boot 仍启动旧镜像 | 环境变量写入失败但没有提示（`fw_setenv … > /dev/null`） | 安装结束时打印环境变量；重启前检查 |
| `mmcblk0: 0 B`，找不到根文件系统 | 内存大于 2 GB 时 6.12 eMMC 驱动改用 SDMA，SDMA 在 AC5X 上失败 | `sdhci.debug_quirks=0x06000800 sdhci.debug_quirks2=0x8` 保持使用 ADMA |
| "Starting kernel" 之后没有任何输出 | 粘贴的 `bootargs` 丢了字（没有 `console=`） | `setenv` 分短行输入，`bootm` 前先 `printenv` |
| 进不了 `(initramfs)` shell | 只要有 `panic=` 参数就会禁用 | 调试时去掉 `panic=` |
| syncd：`XML_PARSER_RET_CODE_INTEGRITY_FAILED` | `.md5` 文件末尾有换行 | 写入正好 32 字节 |
| 风扇显示 "Not Present" | 30 口 CPLD 与 54 口规格书不同；风扇是固定的 | 固定风扇直接报告在位；只使用故障和转速寄存器 |
| `syseepromd` FATAL | EEPROM 中是 U-Boot HW-info 数据，不是 ONIE TLV | 用 `onie-syseeprom -s` 烧写 TLV，并保持写保护 |
| 新编译沿用了旧镜像/rootfs | `make` 认为旧的 `.bin` 和 rootfs 是最新的 | 编译前把它们移走 |
| 镜像版本带 `-dirty-…` | 代码树中有被修改的已跟踪文件 | 正式编译前提交或还原 |

---

# 附录 – 引用的文件

| 路径 | 内容 |
|---|---|
| `docs/ecs5550-54x-202405/` | 第一次提取的笔记（ECS5550-54X，SAI 1.14.0-1）：REPORT、COMPAT、BUILD |
| `docs/SAI_EXTRACT_GUIDE.md` | 如何从厂商镜像中提取 SAI 和板级文件 |
| `device/accton/arm64-accton_ecs5550_30x-r0/` | 来自 30X 的厂商 `ecs5550-30x.dtb`、`sonic_platform` whl、SAI/ASK XML |
| 本地 `~/sai-extract-30x/`（已删除） | 30X 原始提取内容：SAI 1.15.1-1 deb、mvcpss.ko、软件包列表、厂商 `sonic_fit.its`、`ecs5550-54x.dtb` |
| `~/marvell-sonic-buildimage/device/accton/arm64-accton_ecs5550_30x-r0/` | 新的设备目录 |
| `~/marvell-sonic-buildimage/platform/marvell-prestera/sonic_fit.its` | FIT 描述（已修改） |
| `~/marvell-sonic-buildimage/platform/marvell-prestera/platform_arm64.conf` | 安装程序引导配置（已修改） |
| `~/marvell-sonic-buildimage/rules/config.user` | 本地编译并行设置（不纳入 git） |
