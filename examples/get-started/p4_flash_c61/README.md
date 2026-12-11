| Supported Targets | WT9932P4C61-TINY |
| ----------------- | ---------------- |

# 用 P4 烧录板载 C61

这个示例让 ESP32-P4 充当 USB 转串口烧录器。首次通过 **FUSB** 给 P4 写入桥固件，然后把同一根 USB 数据线换到 **HUSB**。此后编译、烧录和查看日志都针对板载 ESP32-C61。示例中的 C61 应用每秒通过 UART0 打印一行 `Hello World`。

| 接口 | 电脑识别的设备 | 作用 |
| --- | --- | --- |
| FUSB（全速 USB） | P4 内置 USB Serial/JTAG | 安装桥固件，或恢复 P4 的应用。 |
| HUSB（高速 USB） | P4 桥固件提供的 TinyUSB CDC 串口 | 通过板内 UART 烧录 C61 并查看 C61 日志。 |

桥将电脑发送的串口数据从 P4 的 GPIO54（TX）送往 C61 UART0，并通过 GPIO53（RX）接收 C61 的输出。电脑上的烧录工具通过 CDC 的 DTR/RTS 控制 P4 的 GPIO52（C61 EN）和 GPIO2（C61 IO9/BOOT），使 C61 自动进入下载模式，烧录结束后启动应用。

## 1. 通过 FUSB 安装 P4 桥固件

准备 WT9932P4C61-TINY、一根 USB 数据线和已激活的 ESP-IDF 终端。先将线接到 **FUSB**。这一步会覆盖 P4 上的应用。后续只要 P4 仍运行桥固件，就可以直接从第 2 步开始。

在临时目录中下载板卡对应的已发布镜像，校验通过后再烧录。以下下载和校验命令适用于 macOS 或 Linux。 [桥固件和发布校验值](https://github.com/Wireless-TAG-Maker/WT_BSP/tree/5c73859e9d1bb1261d033ffbd2cfba93a66b98fd/components/wt_bsp/tools/p4_flash/firmware)

```sh
curl -fL -o p4_bridge.bin https://raw.githubusercontent.com/Wireless-TAG-Maker/WT_BSP/5c73859e9d1bb1261d033ffbd2cfba93a66b98fd/components/wt_bsp/tools/p4_flash/firmware/P4FlashC61_usb2uart_esp32p4_merged.bin
echo 'e16f5afa26a27ec9c513cefb68082737bf24fbff809b2ae4b557a4ad867dd179  p4_bridge.bin' | shasum -a 256 -c -
```

看到 `p4_bridge.bin: OK` 后，将 `FUSB_PORT` 换为这个接口的实际串口。下面的 `2MB` 是 P4 桥镜像使用的参数，本示例的 C61 应用使用 4 MB Flash。

```sh
python -m esptool --chip esp32p4 -p FUSB_PORT write-flash \
    --flash-mode dio --flash-freq 80m --flash-size 2MB 0x0 p4_bridge.bin
```

## 2. 换接 HUSB，烧录并监视 C61

拔掉 FUSB，把线接到 **HUSB**。确认系统新枚举出的串口，并用它替换下面的 `HUSB_PORT`。如果需要保留 C61 上现有的 ESP-Hosted 固件和配置，在首次写入前先读取整片 Flash，在本机保存这份板卡备份。

```sh
python -m esptool --chip esp32c61 -p HUSB_PORT read-flash 0 ALL c61-backup.bin
```

从仓库根目录进入示例，在当前终端设置一次 `ESPBAUD`，让 `idf.py` 默认以 **2.25 Mbaud（2250000）** 通过 HUSB 烧录 C61。工程已指定 `esp32c61` 目标，连接成功时终端应识别到 **ESP32-C61**。

```sh
cd examples/get-started/p4_flash_c61
export ESPBAUD=2250000
idf.py -p HUSB_PORT flash monitor
```

监视器以 115200 波特率读取 C61 的 UART0。以下是 WT9932P4C61-TINY 实测的连续三行，时间戳由监视器的 `--timestamps` 选项添加。

```log
20:19:51 Hello World
20:19:52 Hello World
20:19:53 Hello World
```

按 `Ctrl+]` 退出监视器。修改 `main/hello_world.c` 后，保持 HUSB 连接，再运行同一条 `idf.py` 命令即可。在新终端中重新执行 `export ESPBAUD=2250000` 即可使用相同速率。切换到其他示例前，可用 `unset ESPBAUD` 恢复工具默认值。若烧录工具识别到 ESP32-P4，检查线是否接在 HUSB，并重新选择该接口枚举出的串口。

### 为什么选 2.25 Mbaud

在同一块 WT9932P4C61-TINY（P4 v3.2、C61HF4 v1.0）上，用 ESP-IDF v6.1 通过 HUSB 烧录同一份 Hello World。10 档波特率交错测试，每档 5 次。每次都实际重写引导程序、分区表和应用，50 次均通过三段哈希校验。表中是各档的耗时中位数。完整耗时从启动 `esptool` 到烧录命令退出，包含连接、写入、校验和复位。应用镜像写入是其中一段。

| 烧录波特率（baud） | 完整烧录（秒） | 应用镜像写入（秒） |
| ---: | ---: | ---: |
| 460800 | 4.069 | 1.731 |
| 921600 | 3.153 | 1.022 |
| 1250000 | 2.998 | 0.878 |
| 1500000 | 2.887 | 0.810 |
| 1750000 | 2.838 | 0.788 |
| 2000000 | 2.822 | 0.749 |
| **2250000** | **2.761** | **0.720** |
| 2500000 | 2.760 | 0.721 |
| 3000000 | 2.726 | 0.707 |
| 5000000 | 2.656 | 0.652 |

约从 1.5 Mbaud 开始，继续提速能省下的时间明显减少。每次从启动工具到连接 C61、加载烧录程序并完成切速约需 1.04 秒，三段哈希校验合计约需 0.26 秒，这两部分在各档变化很小。

本示例选取**完整耗时距最快档不超过 5% 的最低实测档位**。2 Mbaud 比最快的 5 Mbaud 慢 6.3%，2.25 Mbaud 只慢 4.0%（约 0.106 秒）。从 2.25 Mbaud 再升到 2.5 Mbaud，中位数只缩短约 1 毫秒，因此选用 2.25 Mbaud 作为这份固件的默认烧录速率。

## 恢复 ESP-Hosted

P4C61 的五个 Hosted 示例共用同一份 C61 固件。当前 BSP 的 P4 主机固定使用 ESP-Hosted 3.1.0。恢复前核对备份的版本：写回 2.12.8 备份也会恢复启动时的 `major version mismatch`。 [主机依赖](../../../components/wt_bsp/features/wt_bsp_esp_hosted/idf_component.yml)

1. **构建匹配的 C61 固件。** 在已激活 ESP-IDF v6.1 的终端中，进入一个空的工作目录，下载乐鑫的 AP+STA 协处理器示例。下载命令指定示例的版本，生成工程里的 Hosted 依赖默认为 `*`。在 `cp/main/idf_component.yml` 中把 `espressif/esp_hosted` 的 `version` 改为 `'3.1.0'` 后再选目标，以便后续构建也使用相同版本。 [乐鑫 3.1.0 协处理器工程](https://components.espressif.com/components/espressif/esp_hosted/versions/3.1.0/examples/wifi/apsta/cp)

   ```sh
   idf.py create-project-from-example 'espressif/esp_hosted=3.1.0:wifi/apsta/cp'
   cd cp
   # 编辑 main/idf_component.yml，固定 Hosted 版本后执行
   idf.py set-target esp32c61
   idf.py build
   ```

   核对构建输出中的 `espressif/esp_hosted (3.1.0)`，以及 `sdkconfig` 中的 `CONFIG_EH_TRANSPORT_CP_SDIO=y`、`CONFIG_ESP_HOSTED_CP_FEAT_WIFI=y` 和 `CONFIG_ESPTOOLPY_FLASHSIZE_4MB=y`。

2. **通过 HUSB 更新 C61。** P4 需运行第 1 节的桥固件。按第 2 节备份 C61 后，在刚才的 `cp` 目录执行 `idf.py -p HUSB_PORT -b 2250000 flash`，写入引导程序、分区表及配套镜像。已有本板 3.1.0 整片备份时，也可用 `python -m esptool --chip esp32c61 -p HUSB_PORT write-flash 0x0 c61-backup.bin` 恢复。

3. **通过 FUSB 恢复 P4 主机并核对握手。** 换回 FUSB，在 [Hosted STA 示例](../../network/esp_hosted_sta/README.md)中运行 `idf.py set-board`，选择 WT9932P4C61-TINY，再运行 `idf.py -p FUSB_PORT flash monitor`。确认主机查询到 `ESP32-C61 firmware version: 3.1.0`，并检查本次启动日志没有 `major version mismatch`。随后可在同一份 C61 固件上依次验证 STA 获取地址、AP 分配地址、网页配网、CSI 网页播放及 iPerf 收发。

## 验证范围

实板使用 ESP32-P4 v3.2 和 ESP32-C61HF4 v1.0（4 MB）。使用 ESP-IDF v6.1 经 HUSB 以 2.25 Mbaud 烧录，C61 的引导程序、分区表和应用均通过写入后的哈希校验。复位后观察 35 秒，`app_main()` 进入一次，UART0 输出 35 行 `Hello World`，相邻两行的平均间隔为 1.001 秒。期间没有错误日志或自行重启。

**暂时通过。** 烧录和 UART0 输出均已通过实板验证。保留 ESP-IDF v6.1 的两条 C61 启动警告，升级 SDK 后复查。

```log
W (133) pmu_init: blk_version is less than 2, pvt function not supported in efuse.
W (143) clk: esp_perip_clk_init() has not been implemented yet
```

- **`pmu_init`**。在同一次启动日志中查看 `boot: efuse block revision`。实测芯片修订版为 v1.0，eFuse 块版本为 v0.1。ESP-IDF v6.1 按 eFuse 块版本判断能否启用 PVT 自动调压，要求至少 v0.2；在这块板上会跳过 PVT 初始化并打印警告。示例沿用 `CONFIG_ESP_ENABLE_PVT=y`，让具备相应校准数据的芯片按 SDK 默认策略调压。 [v6.1 PVT 初始化](https://github.com/espressif/esp-idf/blob/v6.1/components/esp_hw_support/port/esp32c61/pmu_init.c#L229-L242) · [PVT 配置说明](https://github.com/espressif/esp-idf/blob/v6.1/components/esp_hw_support/Kconfig#L390-L398)
- **`clk`**。ESP-IDF v6.1 的 C61 外设时钟初始化函数在末尾无条件打印这条警告；启用 Wi-Fi 时，同一函数还会选择调制解调器低功耗时钟源。复测后续正式版 SDK 时，应保留默认启动日志，分别核对两条警告及后续的 `Hello World` 输出。 [v6.1 时钟初始化](https://github.com/espressif/esp-idf/blob/v6.1/components/esp_system/port/soc/esp32c61/clk.c#L198-L218)

正式补丁版 v6.1.1 的 C61 源码仍保留上述 eFuse 门槛和时钟警告。 [v6.1.1 PVT 初始化](https://github.com/espressif/esp-idf/blob/v6.1.1/components/esp_hw_support/port/esp32c61/pmu_init.c#L229-L242) · [v6.1.1 时钟初始化](https://github.com/espressif/esp-idf/blob/v6.1.1/components/esp_system/port/soc/esp32c61/clk.c#L198-L218)

本地使用 esp-emu v1.2.0 在 P4 v3.1 配置下运行桥固件，USB 主机成功枚举 CDC 串口，连续观察 15 秒，期间没有错误、警告或重启。该版本的模拟器尚未提供 ESP32-C61 目标。 [模拟器支持的目标](https://github.com/espressif/esp-emulator/blob/v1.2.0/docs/guides/CLI.md)
