# P4-3can-Lx-promax · 更新说明 · Release Notes

### UI 预览 / Preview

| 启动页 | 车辆首页（深色） | 车辆首页（浅色） | 功能 / 实验 | 系统设置 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO1.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO2.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO3.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO4.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO5.jpg" width="180" /> |

---

## v3.35.60 Release Notes（最新 · Latest）

### 🇨🇳 简体中文
- **驻车稳定性与免重启底座重构（强烈建议升级）**：全面优化冷启动配置保持机制，调整补发节拍为 **10 Hz / 60 秒 / 600 帧**，原厂报文上线稳定后立即自动让位；移除 CAN 接收热路径中的同步 Flash 写入改为后台异步落盘（每轮上电最多写入一次），静默重开窗恢复为 15 秒，彻底解决此前版本在 **P 挡坐车内偶发频繁重启** 的问题。
- **冷启动加速与全车型自适应**：新增 **RTC 内存快速缓存**（软复位零延迟命中）、**开机错峰启动**（免重启就绪时优先保障 CAN 初始化窗口，恢复模式不延迟）、**行车跳过主动铺底** 机制，并全平台统一支持 **6 字节 / 8 字节** 报文长度自适应（同步修复 T2CAN 6 字节缓存断电丢失问题）。
- **车辆遥测全面修正（P4 / S3）**：新增新款车型四轮胎压读取支持（兼容新老款协议）；剩余续航改为直读原厂表显续航报文，与中控屏 1:1 对齐；同步补齐累计总里程、车内外温度读取，修复电量显示误差及未充电时误报「充电中」的问题。
- **快捷指令新增「挂 P 挡」与安全门控重构（P4 / S3）**：
  - 新增 **「挂 P 挡（静止 / 踩刹车）」** 快捷动作，支持在 D / R / N 挡停稳（车速 ≤ 1.5 km/h 且踩刹车，或自动驻车完全静止）时通过滚轮等快捷方式直接挂入 P 挡；
  - 分层优化安全门控：**锁车**解除 P 挡硬限制（随时可落锁），**四门弹开 / 电子强驻车**放宽至静止（≤ 1.5 km/h）可执行，**前备箱 / 尾门 / 充电口 / 空调干燥**继续严格维持仅限 P 挡；
  - 优化方向盘回正防误触算法（方向锁定 + 200 ms 居中去抖 + 大角度回正 1.5 s 过冲屏蔽），修复回正过大误触发对侧转向灯的问题。
- **全平台同步发布（共 12 个变体）**：同步打包 **P4-CAN（C6 / C5）**、**Waveshare ESP32-S3-CAN-2CH**、**T2CAN** 全系列 `zh-CN` / `zh-TW` / `en` 的 **OTA 升级包** 与 **FULLFLASH 整片烧录包**。

---

### 🇹🇼 繁體中文
- **駐車穩定性與免重啟底座重構（強烈建議升級）**：全面優化冷啟動設定保持機制，調整補發節拍為 **10 Hz / 60 秒 / 600 幀**，原廠報文上線穩定後立即自動讓位；移除 CAN 接收熱路徑中的同步 Flash 寫入改為背景非同步寫入（每輪上電最多寫入一次），靜默重開窗恢復為 15 秒，徹底解決先前版本於 **P 檔坐車內偶發頻繁重啟** 的問題。
- **冷啟動加速與全車型自適應**：新增 **RTC 記憶體快速快取**（軟重啟零延遲命中）、**開機錯峰啟動**（免重啟就緒時優先保障 CAN 初始化視窗，恢復模式不延遲）、**行車跳過主動補發** 機制，並全平台統一支援 **6 位元組 / 8 位元組** 報文長度自適應（同步修復 T2CAN 6 位元組快取斷電遺失問題）。
- **車輛遙測全面修正（P4 / S3）**：新增新款車型四輪胎壓讀取支援（相容新舊款協議）；剩餘續航改為直讀原廠表顯續航報文，與中控螢幕 1:1 對齊；同步補齊累計總里程、車內外溫度讀取，修復電量顯示誤差及未充電時誤報「充電中」的問題。
- **快捷指令新增「切入 P 檔」與安全門控重構（P4 / S3）**：
  - 新增 **「切入 P 檔（靜止 / 踩煞車）」** 快捷動作，支援於 D / R / N 檔停穩（車速 ≤ 1.5 km/h 且踩煞車，或自動駐車完全靜止）時透過滾輪等快捷方式直接切入 P 檔；
  - 分層優化安全門控：**上鎖**解除 P 檔硬性限制（隨時可上鎖），**四門彈開 / 電子強駐車**放寬至靜止（≤ 1.5 km/h）可執行，**前行李廂 / 尾門 / 充電埠 / 空調乾燥**持續嚴格維持僅限 P 檔；
  - 優化方向盤回正防誤觸演算法（方向鎖定 + 200 ms 居中去抖 + 大角度回正 1.5 s 過衝抑制），修復回正過大誤觸發對側方向燈的問題。
- **全平台同步發布（共 12 個變體）**：同步打包 **P4-CAN（C6 / C5）**、**Waveshare ESP32-S3-CAN-2CH**、**T2CAN** 全系列 `zh-CN` / `zh-TW` / `en` 之 **OTA 升級包** 與 **FULLFLASH 完整燒錄包**。

---

### 🇺🇸 English
- **Parked Stability & Cold-Boot Retention Overhaul (Recommended Update)**: Refined cold-boot replay pacing to **10 Hz / 60 s / 600 frames**, yielding immediately once stock traffic is live and stable; removed synchronous Flash/NVS writes from the CAN-B RX hot path in favor of asynchronous background persistence (at most once per power cycle), and restored the silence re-arm window to 15 s—eliminating frequent unexpected reboots while sitting in Park.
- **Faster Cold Boot & Multi-Model Payload Adaptation**: Added **RTC RAM fast cache** (zero-latency hit across soft resets), **boot staggering** (1.2 s Wi-Fi/Web delay when cold-boot cache is armed, disabled in recovery mode), **driving-state replay skip**, and unified **6-byte / 8-byte** dynamic payload length support across all platforms (fixing T2CAN 6-byte cache loss across power cycles).
- **Vehicle Telemetry Fixes (P4 / S3)**: Added 4-wheel TPMS decoding for newer BLE-TPMS vehicles alongside legacy TPMS; switched remaining range to read native dashboard range 1:1 with the center screen; added odometer and cabin/ambient temperature decoding, improved usable SOC accuracy, and fixed false "Charging" status while parked idle.
- **New "Shift to Park" Shortcut & Tiered Safety Gates (P4 / S3)**:
  - Added **Shift to Park (Stationary / Brake)** shortcut action, enabling shifting into P from D / R / N when stationary (speed ≤ 1.5 km/h with brake pressed, or completely stopped at ≤ 0.2 km/h);
  - Tiered safety gating: **Lock Vehicle** works anytime (Park-only removed), **Door Unlatch / Strong Park** work when stationary (≤ 1.5 km/h), while **Frunk / Trunk / Charge Port / A/C Dry** remain strictly Park-only;
  - Added steering return overshoot protection (direction lock + 200 ms center-dwell debounce + 1.5 s opposite-side suppression after ≥ 45° turns) to prevent false opposite turn-signal triggers.
- **Full Platform Release (12 Variants)**: Published **P4-CAN (C6 / C5)**, **Waveshare ESP32-S3-CAN-2CH**, and **T2CAN** packages in `zh-CN`, `zh-TW`, and `en` (both **OTA** and **FULLFLASH** images).

---

## v3.35.57 Release Notes

### 🇨🇳 简体中文
- **全新车辆数字化座舱 UI**：新增全屏超跑启动欢迎页（「进入载具」），重构车辆状态首页为数字座舱风格，实时展示档位、车速、SOC 电量与充放电功率、电池温度、车辆锁止、车门/车灯联动及四轮胎压区域（支持 `bar / PSI` 切换，无真实数据时诚实占位），并完美适配手机竖屏与特斯拉车机宽屏双栏视图。
- **外观跟随系统 & 双色车模**：修复「跟随手机」外观切换逻辑，白天浅色模式自动呈现珍珠白俯视车模，夜间深色模式自动切换金属蓝车模；功能页、实验页与系统页全面统一为默认折叠卡片布局，总线诊断信息归拢至系统页。
- **快捷指令转向灯修复**：修复打方向盘自动触发转向灯及回正自动关灯的兼容性问题，同时稳定兼容物理拨杆车型与方向盘按键车型，并基于车身真实灯态精准判重与关灯。
- **召唤稳定性修复**：修复开启「关闭驾驶员监控」后锁车召唤易中止的问题，召唤与驻车期间自动静默驾驶员监控压制与红绿灯辅助注入，不影响无限召唤距离与正常行车辅助。
- **多硬件平台与区域支持**：同步发布 **P4-CAN（C5 / C6）**、**Waveshare ESP32-S3-CAN-2CH** 与 **T2CAN** 全系列简体中文 / 繁體中文 / English 固件；新增德国区域与地图支持，OTA 升级与日志导出期间自动暂停首页轮询以保持系统稳定。

### 🇹🇼 繁體中文
- **全新車輛數位化座艙 UI**：新增全螢幕超跑啟動歡迎頁（「進入載具」），重構車輛狀態首頁為數位座艙風格，即時顯示檔位、車速、SOC 電量與充放電功率、電池溫度、車輛鎖定、車門/車燈聯動及四輪胎壓區域（支援 `bar / PSI` 切換，無真實數據時誠實佔位），完整適配手機直屏與特斯拉車機寬屏雙欄視圖。
- **外觀跟隨系統 & 雙色車模**：修復「跟隨手機」外觀切換邏輯，日間淺色模式自動呈現珍珠白俯視車模，夜間深色模式自動切換金屬藍車模；功能頁、實驗頁與系統頁全面統一為預設折疊卡片佈局，匯流排診斷資訊集中至系統頁。
- **快捷指令轉向燈修復**：修復打方向盤自動觸發轉向燈及回正自動關燈的相容性問題，完整支援實體撥桿車型與方向盤按鍵車型，並依據車身真實燈態精準判斷開關。
- **召喚穩定性修復**：修復開啟「關閉駕駛員監控」後鎖車召喚易中止的問題，召喚與駐車期間自動靜默駕駛員監控壓制與紅綠燈輔助注入，不影響無限召喚距離與正常行車輔助。
- **多硬體平台與區域支援**：同步發布 **P4-CAN（C5 / C6）**、**Waveshare ESP32-S3-CAN-2CH** 與 **T2CAN** 全系列簡體中文 / 繁體中文 / English 韌體；新增德國區域與地圖支援，OTA 升級與日誌匯出期間自動暫停首頁輪詢以保持系統穩定。

### 🇺🇸 English
- **New Vehicle Digital Cockpit UI**: Added a full-bleed Roadster launch screen ("ENTER VEHICLE") and redesigned the home view into a modern automotive digital cockpit showing live gear, speed, battery SOC & charging power, pack temperature, lock/door/lamp status, and 4-wheel TPMS layout (`bar / PSI` toggle, honest placeholders when unavailable), with responsive single-column mobile and dual-column Tesla in-car widescreen layouts.
- **Auto System Theme & Dual-Tone Top-Down Model**: Fixed "Follow System" theme detection so light mode displays the pearl-white vehicle model and dark mode switches to metallic blue; unified Features, Lab, and System pages into clean collapsed-by-default cards with bus diagnostics moved under System.
- **Steering-Triggered Turn Signal Fix**: Fixed shortcut auto turn-signal trigger and auto-cancel on steering return, ensuring full compatibility across both physical stalk and stalkless button vehicles using live vehicle lamp feedback.
- **Summon Stability Fix**: Fixed Summon aborts when Driver Monitoring suppression is enabled by muting DMS suppression and traffic-light assist injection during Summon and Park, while preserving unlimited summon distance and normal driving assist.
- **Multi-Hardware & Region Support**: Published **P4-CAN (C5 / C6)**, **Waveshare ESP32-S3-CAN-2CH**, and **T2CAN** firmware packages in Simplified Chinese, Traditional Chinese, and English; added Germany region/map support and automatic home polling pause during OTA updates and log exports.

---

<details>
<summary><strong>历史版本 · v3.35.56 Release Notes（点击展开 / Click to expand）</strong></summary>

### 🇨🇳 简体中文
- **快捷指令自动化引擎**：全新推出可视化规则编排功能，支持最多 **48 条**自定义「触发条件 → 执行动作」联动规则（68 种触发条件 × 59 种执行动作），支持多动作顺序执行、掉电保存、一键试运行及内置常用推荐方案。
- **国家 / 地图区域新增德国预设**：国家与地图区域设置均新增 **德国（欧洲）** 选项，简/繁/英三语界面同步支持。
- **AP 远光常驻稳定优化**：重构辅助驾驶期间远光保持机制，自动大灯与手动近光模式下均可稳定保持远光常驻，不干扰方向盘按键与改装实体拨杆。
- **双层安全防护与固件加固**：新增配置层与运行时双重安全保护，并增强固件与嵌入式管理页面安全防护（不锁硬件、不影响自由刷机与升降级）。

### 🇹🇼 繁體中文
- **快捷指令自動化引擎**：全新推出視覺化規則編排功能，支援最多 **48 條**自訂「觸發條件 → 執行動作」聯動規則（68 種觸發條件 × 59 種執行動作），支援多動作依序執行、斷電記憶、一鍵試運行及內建常用推薦方案。
- **國家 / 地圖區域新增德國預設**：國家與地圖區域設定同步新增 **德國（歐洲）** 選項，支援簡/繁/英三語介面。
- **AP 遠光常駐穩定優化**：重構輔助駕駛期間遠光維持邏輯，自動頭燈與手動近光模式下皆可穩定常駐，不干擾方向盤按鍵與改裝實體撥桿。
- **雙層安全防護與韌體加固**：新增設定層與運行時雙重安全保護，並強化韌體與內嵌管理介面安全防護（不鎖硬體，仍可自由刷機與升級）。

### 🇺🇸 English
- **Shortcut Automation Engine**: Introduced a visual rule planner supporting up to **48 custom** *"Trigger → Action"* rules (68 triggers × 59 actions) with multi-action chaining, persistent storage, one-tap live testing, and built-in presets.
- **Germany (EU) Country & Map Preset**: Added **Germany / EU** support to both Country Preset and Map Region settings across all three UI languages.
- **Stable AP Persistent High Beam**: Reworked high-beam hold logic during Autopilot so high beams remain steady in both Auto Headlight and Manual Low-Beam modes without conflicting with steering buttons or aftermarket stalks.
- **Dual-Layer Safety Guardrails & Firmware Hardening**: Added configuration-time and runtime safety interlocks and enhanced binary/web asset protection while keeping devices completely unlocked for free flashing and OTA updates.

</details>

---

## 核心功能 · Key Features

### 驾驶辅助与免重启 · Driving Assist & No-Reboot
- 冷启动配置保持 / 免重启增强（上电即补发，避免车机重启）· Cold-boot state retention / No-reboot boost.
- 多种方向盘接管抑制模式 · Multiple steering takeover suppression modes.
- 自动转向灯 / 连续 AP / 非高速自动变道 · Auto turn signal / Continuous AP / Off-highway auto lane change.
- 智能自动换挡（含障碍物保护）· Smart auto-shift (with obstacle protection).

### 车门、座椅与车身 · Doors, Seats & Body
- 快捷指令自动化引擎（68 种触发条件 × 60 种执行动作，含静止挂 P 挡）· Visual shortcut automation engine (68 triggers × 60 actions, including Shift-to-Park).
- 车门快捷开启（滚轮 / 蓝牙按键联动，多重安全门控）· One-tap door open (scroll-wheel / Bluetooth button, multi-layer safety gate).
- 副驾座椅记忆（无人/有人位置、上车自动后调、物理开关让行）· Passenger seat memory.
- 自动雨刮抑制 / 开门双闪 / 自动与单按强驻车 · Auto wiper suppression / door-ajar hazard lights / strong parking brake.
- 灯光与领航模式（AP 远光 / 爆闪 / 喇叭闪光 / 后雾灯领航）· Lighting & pilot modes.

### 舒适与进阶 · Comfort & Advanced
- 安全带提醒抑制 · Seatbelt reminder suppression.
- 锁车空调自动干燥 · Cabin-AC auto-dry after lock.
- 门把手开前备箱 · Door-handle frunk release.
- 自动运动模式 · Auto Sport mode.
- 礼貌脉冲喇叭（轻按短鸣、长按放行）· Polite pulse horn.

### 电池、胎压与热管理 · Battery, TPMS & Thermal
- 动力电池 / 电芯 / DCDC / 四轮胎压（新老款全兼容）/ 表显续航实时看板 · Live battery / cell / DCDC / 4-wheel TPMS (legacy & BLE) / native range dashboard.
- 电池预热 + 热管理回路可视化 · Battery preheat + thermal-loop visualization.

### 网络与诊断 · Network & Diagnostics
- Wi-Fi 中继（AP+STA）与域名过滤 · Wi-Fi relay (AP+STA) and DNS filtering.
- C5 双频 / C6 单频无线支持 · C5 dual-band / C6 single-band wireless.
- CAN 抓包与 CSV 导出 · CAN capture & CSV export.
- 兼容 S3XY 蓝牙按键 · S3XY Bluetooth button support.

### 召唤距离（无限距离召唤）· Summon Distance (Unlimited)
- 突破原厂召唤半径限制，开关持久化且默认关闭，实时显示到目标点距离 · Extended summon distance with persisted default-off toggle and live target distance readout.

> ⚠️ 请务必在空旷安全场地测试，并保持默认关闭。· Test only in an open, safe area and keep it off by default.

---

## 致谢 / Acknowledgments

本项目基于以下开源项目与开发者的贡献，特此感谢！  
This project builds on the contributions of the following open-source projects and developers. Thank you!

- **P4can-universal-unlock**（上游源头 / upstream origin）— `06066060606060/P4can-universal-unlock`
- **P4can-No-Reboot** — `baicyber/P4can-No-Reboot`
- **P4can-universal-noreboot-plus** — `VictorHall6055/P4can-universal-noreboot-plus`

---

## 赞助 / Sponsor

如果本项目对你有帮助，欢迎请我喝杯咖啡 ☕，感谢支持！  
If this project helps you, buy me a coffee ☕. Thank you for your support!

| 支付宝 Alipay | 微信 WeChat |
| :---: | :---: |
| <img src="sponsor/alipay.jpg" width="200"> | <img src="sponsor/wechat.jpg" width="200"> |

---

## 车型支持 · Supported Models

Model 3 Highland（焕新版）· Model Y Juniper（焕新版）· Model 3 / Y 旧款（含拨杆）· Model Y L

---

## 安全声明 · Safety Notice

本项目仅供学习、研究与个人车辆合法辅助功能测试。行车时请遵守交规、保持完全接管。任何改装导致的风险由使用者自行承担。  
This project is for learning, research, and personal legal assisted-driving testing only. Always obey traffic laws and keep full control. Any risk from modification is the user's own responsibility.
