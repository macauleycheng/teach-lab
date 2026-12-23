# 为 SONiC 添加新平台（简体中文精简版）

完整英文版：[NEW_PLATFORM_GUIDE.md](NEW_PLATFORM_GUIDE.md)。本文只保留要点，
示例为 Accton ECS5550-30X（Marvell Aldrin2）和 ECS4655-30T/30P/54T/54P（Marvell AC5X）。

## 1. 什么是"平台"

SONiC 镜像 = 通用的 Debian 系统 + 各平台专属部分：

| 层 | 作用 | 位置 |
|---|---|---|
| 引导 | 在板子上启动内核 | `platform/<asic>/platform_<arch>.conf`、`sonic_fit.its`（arm） |
| 设备树（仅 arm） | 告诉内核有哪些硬件 | `.dtb`，打包进 FIT |
| 内核与驱动 | SoC、CPLD、i2c、风扇、电源、光模块、ASIC 内核模块 | `src/sonic-linux-kernel`、平台软件包 |
| 平台 API | pmon 和 CLI 使用的 Python `sonic_platform` | 平台软件包或 `.whl` |
| 设备 / HWSKU 数据 | 端口表、SAI 配置、缓存与 QoS | `device/<vendor>/<onie_platform>/` |
| SAI + SDK | 驱动交换芯片的库 | `platform/<asic>/sai.mk` |

所有部分都靠 **ONIE 平台字符串** 关联，格式 `<arch>-<vendor>_<model>-r<rev>`，
例如 `arm64-accton_ecs4655_30p-r0`。在 ONIE 中用 `onie-sysinfo -p` 查看。

## 2. 常用术语

- **ONIE**：交换机出厂自带的安装环境，用来安装网络操作系统。
- **U-Boot 环境变量**：存放在 flash（MTD 分区）中，Linux 下用 `fw_printenv` / `fw_setenv`
  读写，位置由 `/etc/fw_env.config` 指定。
- **DTB / FIT**：arm 板子没有 BIOS，用设备树描述硬件；FIT 把内核、initrd、dtb 打包在一起，
  U-Boot 用 `bootm <地址>#<配置名>` 启动。
- **SAI**：SONiC 与交换芯片厂商库之间的标准接口。Marvell 的库是 `mrvllibsai`。
- **Marvell XML 签名**：每个 SAI/ASK XML 旁边有 `.md5` 文件，
  值为 `md5( md5hex(xml) + "PresteraSaiMd5Secret" )`，必须正好 32 个字符、**不能有换行**，
  否则 syncd 报 `XML_PARSER_RET_CODE_INTEGRITY_FAILED`。
- **vermagic**：内核模块与内核版本绑定，预编译模块不能换内核使用，所以要向厂商要**源码**。
- **platform_asic**：必须等于镜像的 `TARGET_MACHINE`（如 `marvell-prestera`），否则安装程序拒绝安装。

## 3. 步骤

### 3.1 开始前确认
- 先确认有可用的厂商 SAI，并选与之匹配的 SONiC 版本。
- 确认 CPU 架构（x86 用 GRUB，arm 用 U-Boot + dtb + FIT）、是否有 ONIE、是否有可参考的厂商 SONiC 镜像。

### 3.2 设备目录
- 必需：`default_sku`、`platform_asic`、每个 HWSKU 的 `port_config.ini`、`sai.profile`、厂商 ASIC 配置。
- 常用：`installer.conf`、`platform.json`、`pmon_daemon_control.json`、`system_health_monitoring_config.json`。
- 没有的硬件要关掉对应的 pmon 守护进程（例如没有电源监控就设 `skip_psud`）。
- 没有厂商 ASIC 配置时，以同一芯片的参考板（AC5X 用 `arm64-marvell_rd98DX35xx-r0`）为起点，
  修改 PHY 映射、SMI/XSMI、MPP、LED，删掉不存在的端口，再重新签名。

### 3.3 平台软件包
- 参考 `platform/marvell-prestera/sonic-platform-marvell/` 的结构：驱动、`sonic_platform`、systemd 服务、`setup.py`、`debian/`。
- 在 `platform-marvell.mk` 和 `one-image.mk` 中注册。
- 可以先只做 EEPROM 和光模块，其他功能后补。
- CPLD 寄存器表要**每个型号**都确认，同系列不同型号可能不同。

### 3.4 内核、引导、SAI
- arm 引导：dtb、`sonic_fit.its` 中的配置、`platform_<arch>.conf` 中该平台的 case
  （启动盘、`fit_conf_name`、加载地址、`FW_ENV_DEFAULT`、`demo_part`）。
- dtb 中 SPI 分区表要与 ONIE 一致，`/dev/mtdN` 在 ONIE 和 SONiC 中才指向同一分区。
- 分区：保留 ONIE 自己的分区（如 `ONIE-BOOT`、`ONIE-TIP-CA-CERT`），新机器缺少时要创建。
- 需要在 Linux 之前执行的步骤（例如关闭 CPLD 看门狗）放进 `bootcmd`。
- 注意 SoC 的 DMA 限制：厂商内核常有 SONiC 内核没有的补丁。

### 3.5 编译
- `rules/config.user` 中设 `SONIC_CONFIG_BUILD_JOBS = 8`。
- 本地修改要提交，否则换服务器会丢失，并且镜像版本会带 `-dirty-<时间>`。
- 修改设备目录或换板子后，把旧的 `target/*.bin` 和 `target/*__rfs.squashfs` 移走，`make` 不会自动重建。
- 在同一目录重新编译前，先完全停止上一次编译（make、容器、QEMU binfmt），否则会出现 `Exec format error`。

### 3.6 调试顺序
1. 安装并启动内核 → 2. 管理网口 → 3. 存储与分区 → 4. 驱动 → 5. 系统 EEPROM →
6. 平台 API → 7. pmon 守护进程 → 8. 光模块 → 9. syncd/SAI → 10. 端口链路 → 11. 流量。

技巧：
- ONIE 的 `/tmp` 在内存中，大镜像请用 HTTP 地址安装。
- 在 U-Boot 中手动启动：`run sonic_boot_load`、自己设置 `bootargs`、`bootm`。
  `setenv` 分短行输入，串口粘贴长行会丢字。调试时去掉 `panic=`，否则 initramfs 不会进入 shell。
- 安装结束前用 `fw_printenv` 检查 U-Boot 环境变量是否真的写入。
- 在 ONIE 用 `onie-syseeprom` 确认系统 EEPROM 是 ONIE TLV 格式。

## 4. 向厂商索取的资料

- ONIE 平台字符串、厂商 SONiC 版本与内核版本、可用的参考镜像。
- 原理图或至少：端口与 lane 映射、i2c 拓扑、**每个型号**的 CPLD 寄存器表、EEPROM 地址与格式。
- 风扇是否可插拔、是否有电源监控。
- 设备树源码、U-Boot 环境变量位置与 MTD 分区表、加载地址、启动盘与 ONIE 分区布局。
- SoC DMA 限制与相关内核补丁、看门狗关闭方法、必要的内核参数。
- 匹配你 SONiC 版本的 `libsai`、SDK 内核模块源码、各端口配置的 HWSKU 文件、SerDes 参数。
- 平台驱动与 `sonic_platform` 源码、EEPROM 烧写方法（TLV 字段、写保护）。

## 5. ECS4655 遇到的问题

| 问题 | 原因 | 解决 |
|---|---|---|
| ONIE 安装时内存不足 | 镜像放在 ONIE `/tmp`（内存） | 用 HTTP 地址安装 |
| "location … outside of the device" | 没有该板的分区逻辑，走了通用 msdos 分区 | 平台 case 设 `demo_part=3`，用 sgdisk，保留 ONIE 分区 |
| 安装后 U-Boot 仍启动旧镜像 | 环境变量写入失败但输出被丢弃 | 安装结束时打印环境变量并检查 |
| `mmcblk0: 0 B`，找不到根文件系统 | 内存大于 2 GB 时 6.12 eMMC 驱动改用 SDMA，AC5X 上失败 | 内核参数 `sdhci.debug_quirks=0x06000800 sdhci.debug_quirks2=0x8` |
| syncd 报 XML 完整性错误 | `.md5` 文件末尾有换行 | 写入正好 32 字节 |
| 风扇显示 Not Present | 30 口 CPLD 与 54 口规格不同；风扇是固定的 | 固定风扇直接报在位，只读故障与转速寄存器 |
| `syseepromd` FATAL | EEPROM 中是 U-Boot HW-info 数据，不是 ONIE TLV | 用 `onie-syseeprom -s` 烧写 TLV，并保持写保护 |
| 新编译沿用了旧镜像 | `make` 认为旧的 `.bin` 和 rootfs 是最新的 | 编译前把它们移走 |
