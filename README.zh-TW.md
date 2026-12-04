# RH850 CAN FD Custom Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

非破壞性 R7F701684 測試，500K nominal／2M data／BRS。各啟用 bus 具有獨立 protocol state、statistics 與 duplicate cache。CAN IRQ adapter 與建置工具包含在本工程。

## 板級與協定

- EVM connector CAN0 使用 MCU CAN1，connector CAN1 使用 MCU CAN4。
- X1=16 MHz、CPU 120 MHz、CAN communication clock 40 MHz。
- 各 port RX FIFOs 共用 EIINT23，送入各自 16-slot queues（15 usable）。OSTM0／EIINT84 每 1 ms tick。Main loop 沒有 hardware RX polling fallback。
- UART0 TX P0_2／115200 為選用且有界的 main-loop diagnostics，ISR 不執行 UART 工作或 protocol parsing。

| 功能 | Wire 格式 |
| --- | --- |
| Discovery／control | Standard 710／711、八-byte FD＋BRS frames、Custom Transfer v1 |
| ECHO_FD64 | Command 07、DLC15／64 bytes、59 echo bytes，bytes 0..62 的 CRC8-ATM |
| Target | 8501、short label R7F70168，完整料號 R7F701684 |
| Stats | 0 requests、1 TX success、2 lost／drop events、3 TX failures、4 protocol／invalid、5 CRC errors、6 duplicates、7 warning、8 passive、9 bus-off entries、10 initialization／TX result、11 ERFL low 16 |

- Counters 採 saturation。CLEAR_STATS 影響 software statistics，不清除 peripheral error flags，也不 reset CAN。Main-loop error-state observations 可能漏掉短於一次 loop 的 transitions。
- 不執行 Flash erase／write，不使用 App BIN。所選 EVM transceiver 與完整 2 Mbit/s 實體鏈路須驗證規格、終端電阻及 waveform。

## EVM ports 與 buffer 配置

- EVM target 為 R7F701684（100 pins、1 MiB Code Flash），X1=16 MHz。預設啟用 MCU CAN1 與 CAN4。
- 在 `can_port_config.h` 將各 ENABLE_PORT_CAN0..5 flag 設為 0 或 1，至少一個須為 1。每個工程擁有本地 `can_port_config.h`。
- 同時安裝的 Boot／App 須使用相容 port 與 communication settings。

| MCU port | TX／RX routing | EVM connector |
| --- | --- | --- |
| CAN1 | P10_7 Alt4／P10_6 Alt4 | Board CAN0、CN6 |
| CAN4 | P0_10 Alt5／P0_9 Alt5 | Board CAN1、CN8 |

- Board connector 標籤不等於 MCU channel 編號。
- BLDC V2：S7_6／5 ON，S7_4／2 ON，S7_3／1 OFF。
- ASK V3：J20 1-2／3-4 對應 CAN1，5-6／7-8 對應 CAN4。
- 終端電阻依 board manual 的 S4 設定。獨立 buses 維持 S4_3／4 OFF。
- 一次只將受測 bus 接到 host，再對另一 bus 重複測試。Tool bridge-port selector 選的是 Host port，不是 Device port。

- 每個啟用 MCU channel 擁有 RX FIFO[channel] 與 16-slot RAM queue（15 usable），counter 獨立，reply 送回來源 channel。
- TX 使用各 channel 的 buffer0，status index 為 channel*32。不使用 RX Message Buffers 或 common TX／RX FIFOs。
- FD RX allocation 含硬體 message headers，每 port 1216 bytes。預設兩 ports 為 2432 bytes，全部六 ports 為 7296 bytes，未超過 21504-byte 共用 RX／FIFO budget（hardware manual 24.10.1.5）。Classical 每 port 使用 320 bytes。
- CPU RAM queues 與 CAN message RAM 分開。停用 ports 不配置 queues 或 active filters。
- CAN0／2／3／5 需要板級 routing 及相容的外部 transceivers。

- [BLDC V2 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-bldc-starter-kit-v2-users-manual)
- [ASK V3 手冊](https://www.renesas.com/en/document/mat/rh850f1km-s1-starter-kit-v3-user-manual-hardware)

## 建置與操作

以 CS+ 與 CC-RH 開啟此工程的 `.mtpj`，執行 **Build / Rebuild**。既有工程建置 hooks 會自動執行。

<details><summary>選用命令列建置</summary>

使用 CS+ CC／CC-RH 建置，既有 hooks 使用 Windows PowerShell，不需要 Python 韌體 runtime。工程目錄也提供下列選用入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

1. Prepare 後，CS+ Rebuild 執行相同 pre／post guards。
2. 以燒錄器安裝 `DefaultBuild/Sample_Project_RH850_S1_CAN_FD_Transfer.mot`。此 standalone 映像從零開始。
3. Tool：Open＋Probe Host → CAN FD／500K／2M／Custom Transfer → Discover Test Target → Transfer Test。
4. 不需要 update BIN。

- `can_transfer_protocol.c/.h` 負責 CRC／commands／replay 與全部 64 echo bytes。
- `custom_func.c` 在 ISR 外負責 trace／statistics／TX。
- 本地 `hal/can/device_can.c` 負責 IRQ queue adapter。
- 獨立完整 512-entry table 在 `generated_projection` 產生。

- 本工程自帶 `hal/can`，service／driver 與 standalone MultiCHv4 相同。此工程系列保留 EVM 684／16 MHz、CAN1＋CAN4、exact protocol filters 與 FD＋BRS checks。
- 完整 frames 從 IRQ 產生的 RAM queues 讀取，foreground 傳送 reply 並消費相符 TX completion event。Queue admission 不代表 TX success。
- Timeout 只要求一次 abort，結果未確認時鎖住該 bus fault，不自動 restart 或 replay。
- 明確 channel stop／recover 與 tag cancellation 為 C APIs，不是額外 Tool commands。使用前先結束 transaction 並保存 diagnostics。
- 不影響其他 buses 或 protocol 的 per-port state，error flags 仍保留。

## 硬體要求與指南

- Linked-image guards 檢查產生的 MOT 與 vector layout。
- 實體 CAN、IRQ 與 timing 行為取決於實際 transceiver、終端電阻與板級設定。Software models 不代表電氣 acceptance。

- [Custom Transfer 操作](https://released.github.io/slide_simple_renesas_isp_tool/#rh850-classical-transfer)
- [RH850 工程指南](https://released.github.io/slide_boot_loader_for_RL78/#rh850-can-device)
- [Hardware manual](https://www.renesas.com/en/document/mah/rh850f1km-rh850f1kh-users-manual-hardware)

## 工程入口

- `custom_func.c` 提供 `hardware_init()` 初始化與 `loop()` 前景服務。應用程式的初始化與前景工作放在這些 callback，保留既有通訊 service 呼叫。
- 所選的 main／startup adapter 管理入口與交接。
- 產生的周邊原始檔留在 `src/`。使用 Code Generator 或 Smart Configurator 後，保留 MTPJ 的來源檔選擇，再重建檢查映像與向量。

## 專案配置與獨立建置

此專案包含自己的來源碼、設定 header 與建置工具，不需要相鄰的 Boot、App 或 Transfer checkout 才能編譯。資料夾名稱須與 `.mtpj` 檔名相符，必要時移除 ZIP 下載附加的尾碼。可在 CS+ 執行 Rebuild，或使用以下本地 PowerShell 入口：

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| 位置 | 責任 |
| --- | --- |
| `custom_func.c` | `hardware_init()` 初始化、`loop()` 週期工作與 runtime orchestration |
| `hal/can` | 此專案使用的 CAN service、controller driver 與 adapter |
| `hal/device` | Device、clock、peripheral 與 CPU handoff APIs |
| `hal/image` | Metadata parser／profile、映像驗證與軟體 CRC |
| `hal/flash` | 所選映像需要的 Flash 存取與 geometry APIs |
| `hal/isp` | Update／Transfer protocol 與 transport APIs |
| 根目錄設定 header | 本地 MCU／Flash、handoff 與通訊契約 |
| `tools` 與根目錄 PowerShell helpers | 本地 metadata／IRQ 產生與已連結映像檢查 |
| `src` | Code Generator 或 Smart Configurator 周邊原始碼 |

- 只有目前 CS+ 專案設定註冊的原始檔會參與連結。
- 產生的 main／vector 實作不得成為第二個有效入口。
- 程式碼產生後，保留 `custom_func.c` callbacks 與所選 startup adapter。

- Boot 與 App 各自持有本地契約。安裝配對映像時，MCU、Flash layout、image format、IRQ ABI、handoff 與通訊設定須相容。
- App release 在 App 專案的 `app_image_config.h` 與 `app_irq_handlers.h` 編輯。重建所選 App 後，重新產生 metadata、vectors、update BIN 與 timing BINs。
- App-only 建置不需要 Boot sources，也不改寫 Boot。選用的合併映像封裝可在 validated Boot artifacts 存在時讀取它們。

## 診斷文字輸出

工程本地 `retarget_config.h` 在編譯時選擇 formatter：

```c
#define TINY_PRINTF_FULL 1 /* 1: Full C99-format mode; 0: Current mode. */
```

- Mode 變更後須 Rebuild。Full 為預設，支援 C99 integer、string／character、pointer、`f/F/e/E/g/G/a/A`、`n`、`hh/h/l/ll/j/z/t/L`、flags、numeric／dynamic width 與 precision。
- Current 保留既有 format subset、finite rounding 與 attempted-character counts。
- 兩者均保留 streamed precision 與工程有界的 UART0 等待，ISP data 使用獨立介面。

```c
#include "retarget.h"
/* Foreground, after UART0 initialization. Use types matching each format. */
tiny_printf("counter=%lu status=0x%08lX\r\n", counter, status);
tiny_printf("voltage=%*.*f size=%zu\r\n", 12, 3, voltage, size);
```

- Full 使用固定 C locale 與 nearest／ties-to-even rounding。精確十進位轉換不呼叫 vendor `printf`。
- Double／long-double precision 依所選 CC-RH `-Xdbl_size` 設定，兩種類型須相同。多印小數位不會增加 floating-point precision。
- `%lc`／`%ls` 接受 C-locale ASCII wide characters，無法表示的字元回傳負值。一般 `%s` 複製 encoded bytes。
- `%p` 使用 hexadecimal `0x...`，null 為 `0x0`。C standard 將 pointer notation 定義為 implementation-defined。

- Full 回傳 UART 接受的字元數，format／count／encoding error 或 UART timeout 則回傳負值。這不代表 receiver／wire acknowledgement。
- `SendChar()` 在既有等待上限內回傳接受的 unsigned byte 或 -1。Current mode 忽略 hook error，保留 attempted-output count。
- Formatting 在 foreground 執行，不在 ISR 或 Flash P／E 路徑執行。

Format 範例與 mode table 見 [RH850 Log 指南](https://released.github.io/slide_boot_loader_for_RH850/app-development.html#rh850-runtime-log)。

## UART0 本機 reset

- 診斷 UART0 使用 115200、8-N-1。Terminal TX 接 Device UART0 RX，兩端共地。
- 傳送 `z` 或 `Z`，由前景迴圈要求一般 MCU reset。
- App 重啟沿用既有 Boot／App 驗證流程。Tool Enter Boot 仍為獨立的更新模式操作。

## 角色與啟動流程

- 角色：Transfer。
- [RH850／CAN FD Boot／App 流程與平台差異](https://released.github.io/slide_boot_loader_for_RH850/architecture.html#boot-flow-rh850-can-fd)。
- Transfer 使用自己的 programmer HEX，不進入 Flash 更新路徑。
- Boot 與 App 維持配對的映像及 IRQ 契約。
