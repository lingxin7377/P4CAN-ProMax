# P4-3can-Lx-promax · 更新说明 · Release Notes
## v3.35.57 Release Notes

### UI 预览 / Preview

| 启动页 | 车辆首页（深色） | 车辆首页（浅色） | 功能 / 实验 | 系统设置 |
| :---: | :---: | :---: | :---: | :---: |
| <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO1.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO2.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO3.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO4.jpg" width="180" /> | <img src="https://raw.githubusercontent.com/lingxin7377/P4CAN-ProMax/main/DEMO/DEMO5.jpg" width="180" /> |

---

### 简体中文
- **全新车辆数字化座舱 UI**：新增全屏超跑启动欢迎页（「进入载具」），重构车辆状态首页为数字座舱风格，实时展示档位、车速、SOC 电量与充放电功率、电池温度、车辆锁止、车门/车灯联动及四轮胎压区域（支持 `bar / PSI` 切换，无真实数据时诚实占位），并完美适配手机竖屏与特斯拉车机宽屏双栏视图。
- **外观跟随系统 & 双色车模**：修复「跟随手机」外观切换逻辑，白天浅色模式自动呈现珍珠白俯视车模，夜间深色模式自动切换金属蓝车模；功能页、实验页与系统页全面统一为默认折叠卡片布局，总线诊断信息归拢至系统页。
- **快捷指令转向灯修复**：修复打方向盘自动触发转向灯及回正自动关灯的兼容性问题，同时稳定兼容物理拨杆车型与方向盘按键车型，并基于车身真实灯态精准判重与关灯。
- **召唤稳定性修复**：修复开启「关闭驾驶员监控」后锁车召唤易中止的问题，召唤与驻车期间自动静默驾驶员监控压制与红绿灯辅助注入，不影响无限召唤距离与正常行车辅助。
- **多硬件平台与区域支持**：同步发布 **P4-CAN（C5 / C6）**、**Waveshare ESP32-S3-CAN-2CH** 与 **T2CAN** 全系列简体中文 / 繁體中文 / English 固件；新增德国区域与地图支持，OTA 升级与日志导出期间自动暂停首页轮询以保持系统稳定。

---

### 繁體中文
- **全新車輛數位化座艙 UI**：新增全螢幕超跑啟動歡迎頁（「進入載具」），重構車輛狀態首頁為數位座艙風格，即時顯示檔位、車速、SOC 電量與充放電功率、電池溫度、車輛鎖定、車門/車燈聯動及四輪胎壓區域（支援 `bar / PSI` 切換，無真實數據時誠實佔位），完整適配手機直屏與特斯拉車機寬屏雙欄視圖。
- **外觀跟隨系統 & 雙色車模**：修復「跟隨手機」外觀切換邏輯，日間淺色模式自動呈現珍珠白俯視車模，夜間深色模式自動切換金屬藍車模；功能頁、實驗頁與系統頁全面統一為預設折疊卡片佈局，匯流排診斷資訊集中至系統頁。
- **快捷指令轉向燈修復**：修復打方向盤自動觸發轉向燈及回正自動關燈的相容性問題，完整支援實體撥桿車型與方向盤按鍵車型，並依據車身真實燈態精準判斷開關。
- **召喚穩定性修復**：修復開啟「關閉駕駛員監控」後鎖車召喚易中止的問題，召喚與駐車期間自動靜默駕駛員監控壓制與紅綠燈輔助注入，不影響無限召喚距離與正常行車輔助。
- **多硬體平台與區域支援**：同步發布 **P4-CAN（C5 / C6）**、**Waveshare ESP32-S3-CAN-2CH** 與 **T2CAN** 全系列簡體中文 / 繁體中文 / English 韌體；新增德國區域與地圖支援，OTA 升級與日誌匯出期間自動暫停首頁輪詢以保持系統穩定。

---

### English
- **New Vehicle Digital Cockpit UI**: Added a full-bleed Roadster launch screen ("ENTER VEHICLE") and redesigned the home view into a modern automotive digital cockpit showing live gear, speed, battery SOC & charging power, pack temperature, lock/door/lamp status, and 4-wheel TPMS layout (`bar / PSI` toggle, honest placeholders when unavailable), with responsive single-column mobile and dual-column Tesla in-car widescreen layouts.
- **Auto System Theme & Dual-Tone Top-Down Model**: Fixed "Follow System" theme detection so light mode displays the pearl-white vehicle model and dark mode switches to metallic blue; unified Features, Lab, and System pages into clean collapsed-by-default cards with bus diagnostics moved under System.
- **Steering-Triggered Turn Signal Fix**: Fixed shortcut auto turn-signal trigger and auto-cancel on steering return, ensuring full compatibility across both physical stalk and stalkless button vehicles using live vehicle lamp feedback.
- **Summon Stability Fix**: Fixed Summon aborts when Driver Monitoring suppression is enabled by muting DMS suppression and traffic-light assist injection during Summon and Park, while preserving unlimited summon distance and normal driving assist.
- **Multi-Hardware & Region Support**: Published **P4-CAN (C5 / C6)**, **Waveshare ESP32-S3-CAN-2CH**, and **T2CAN** firmware packages in Simplified Chinese, Traditional Chinese, and English; added Germany region/map support and automatic home polling pause during OTA updates and log exports.
# v3.35.56 Release Notes

---

## 🇨🇳 简体中文

### ✨ 新增功能
- **快捷指令自动化引擎**：全新推出可视化规则编排功能，支持最多 **48 条**自定义「触发条件 → 执行动作」联动规则，同一条件支持多动作顺序执行并支持掉电保存与一键试运行。
  - **68 种触发条件（9 大分类）**：覆盖方向盘转角与回正、换挡事件、方向盘滚轮手势、方向盘按键、四门与前后备箱/充电盖板状态、安全带与座椅占座、灯光与转向灯状态、AP 智驾与刹车踏板事件、多档位车速阈值。
  - **59 种执行动作（9 大分类）**：覆盖四门/后排/全车门及前备箱/后备箱/手套箱控制、充电盖板与充电枪解锁、锁车/解锁/后视镜折叠/儿童锁、转向灯与回正全关、双闪与远光爆闪、后雾灯连闪、单次雨刮、礼貌脉冲鸣笛、多媒体播放/切歌/音量/语音、AP 车速与跟车距离微调、驾驶加速模式切换、电子强驻车、空调干燥、电池预热及副驾座椅记忆召回。
  - **内置一键推荐方案**：支持一键添加「转弯自动转向灯 / 回正关灯」「挂 D 挡切运动 / 挂 P 挡回原厂」「左滚轮双击切换爆闪」等常用组合。
- **国家 / 地图区域新增德国预设**：国家与地图区域设置均新增 **德国（欧洲）** 选项，简/繁/英三语界面同步支持。

### 🔧 重点修复与优化
- **AP 远光常驻彻底稳定**：重构辅助驾驶期间远光保持机制，自动大灯与手动近光模式下均可稳定保持远光常驻，不再闪烁回落，也不干扰方向盘按键与改装实体拨杆。
- **方向盘转向联动打灯优化**：优化方向盘转角识别与转向灯指令稳定性，并限定仅在 D 挡生效，避免 P 挡原地打方向及 R 挡倒车入库时误闪。
- **双层安全防护门控**：新增配置层与运行时双重安全保护，自动拦截「行车条件下绑定开门、前/后备箱、充电口、锁车、强驻车或空调干燥」等高风险组合，保障行车安全的同时不影响正常驻车使用体验。
- **固件安全加固**：全面增强固件二进制保护与嵌入式管理页面安全防护（不锁硬件、不影响自由刷机与升降级）。

### 📦 发布版本（共 9 个变体）
- 硬件平台：`C6` / `C5` / `T2`
- 语言版本：`zh-CN`（简体中文）/ `zh-TW`（繁體中文）/ `en`（English）
- 均提供 **OTA 升级包** 与 **FULLFLASH 整片烧录包**。

---

## 🇹🇼 繁體中文

### ✨ 新增功能
- **快捷指令自動化引擎**：全新推出視覺化規則編排功能，支援最多 **48 條**自訂「觸發條件 → 執行動作」聯動規則，同一條件可依序觸發多項動作，支援斷電記憶與一鍵試運行。
  - **68 種觸發條件（9 大分類）**：涵蓋方向盤轉角與回正、換檔事件、方向盤滾輪手勢、方向盤按鍵、四門與前後行李廂/充電蓋板狀態、安全帶與座椅偵測、燈光與方向燈狀態、AP 輔助駕駛與煞車踏板事件、多段車速門檻。
  - **59 種執行動作（9 大分類）**：涵蓋四門/後排/全車門及前行李廂/後行李廂/手套箱控制、充電蓋板與充電槍解鎖、鎖車/解鎖/後視鏡摺疊/兒童鎖、方向燈與回正全關、雙閃與遠光爆閃、後霧燈連閃、單次雨刷、禮貌脈衝鳴笛、多媒體播放/切歌/音量/語音、AP 車速與跟車距離微調、加速模式切換、電子強駐車、空調乾燥、電池預熱及副駕座椅記憶召回。
  - **內建一鍵推薦方案**：支援一鍵套用「轉彎自動方向燈 / 回正關燈」「掛 D 檔切運動 / 掛 P 檔回原廠」「左滾輪雙擊切換爆閃」等常用組合。
- **國家 / 地圖區域新增德國預設**：國家與地圖區域設定同步新增 **德國（歐洲）** 選項，支援簡/繁/英三語介面。

### 🔧 重點修復與優化
- **AP 遠光常駐徹底穩定**：重構輔助駕駛期間遠光維持邏輯，自動頭燈與手動近光模式下皆可穩定常駐，不再閃爍熄滅，亦不干擾方向盤按鍵與改裝實體撥桿。
- **方向盤轉向聯動方向燈優化**：優化方向盤轉角判定與方向燈指令可靠性，並限定僅於 D 檔生效，避免 P 檔原地轉向及 R 檔倒車入庫時誤閃。
- **雙層安全防護門控**：新增設定層與運行時雙重安全保護，自動攔截「行車條件下綁定開門、前後行李廂、充電口、鎖車、強駐車或空調乾燥」等高風險組合，兼顧行車安全與日常操作便利性。
- **韌體安全加固**：全面強化韌體防逆向保護與內嵌管理介面安全防護（不鎖硬體，仍可自由刷機與升級）。

### 📦 發布版本（共 9 個變體）
- 硬體平台：`C6` / `C5` / `T2`
- 語言版本：`zh-CN`（简体中文）/ `zh-TW`（繁體中文）/ `en`（English）
- 皆提供 **OTA 升級包** 與 **FULLFLASH 完整燒錄包**。

---

## 🇺🇸 English

### ✨ New Features
- **Shortcut Automation Engine**: Introduced a visual rule planner supporting up to **48 custom** *"Trigger → Action"* rules with multi-action chaining, persistent storage, and one-tap live testing.
  - **68 Triggers (9 Categories)**: Steering wheel angle & centering, gear shifts, steering scroll wheel gestures, steering buttons, doors/frunk/trunk/charge port states, seatbelts & occupancy, lighting & turn signals, Autopilot & brake pedal events, and speed thresholds.
  - **59 Actions (9 Categories)**: Door/frunk/trunk/glovebox controls, charge port & charge cable unlock, lock/unlock/mirror fold/child lock, turn signals & auto-cancel, hazard & high-beam strobe, rear fog burst, single wipe, polite pulse horn, media & voice controls, Autopilot speed & follow-distance adjustments, acceleration modes, strong park brake, AC auto-dry, battery preheat, and passenger seat memory recall.
  - **Built-in One-Tap Presets**: Includes ready-to-use templates such as *Auto Turn Signal on Steering >45° / Auto-Cancel on Center*, *Sport Mode on Drive / Stock on Park*, and *Left Scroll Double-Click Strobe Toggle*.
- **Germany (EU) Country & Map Preset**: Added **Germany / EU** support to both Country Preset and Map Region settings across all three UI languages.

### 🔧 Fixes & Improvements
- **Stable AP Persistent High Beam**: Reworked high-beam hold logic during Autopilot so high beams remain steady in both Auto Headlight and Manual Low-Beam modes without dropping out or conflicting with steering buttons and aftermarket stalks.
- **Steering-Linked Turn Signal Reliability**: Improved steering angle tracking and turn signal command delivery, restricted to Drive gear to prevent accidental blinking while parking or reversing.
- **Dual-Layer Safety Guardrails**: Added configuration-time and runtime safety interlocks that block hazardous combinations (such as binding door/frunk/trunk/charge-port/lock/strong-park/AC-dry actions to driving triggers) without affecting normal parked usage.
- **Firmware Hardening**: Enhanced binary protection and embedded web asset security while keeping the device completely unlocked for free flashing and OTA updates.

### 📦 Release Matrix (9 Variants)
- Hardware: `C6` / `C5` / `T2`
- Languages: `zh-CN` / `zh-TW` / `en`
- Both **OTA** and **FULLFLASH** packages are included for every variant.

---

## 核心功能 · Key Features

### 驾驶辅助与免重启 · Driving Assist & No-Reboot
- TLSSC 免重启增强（上电即补发，避免车机重启）· TLSSC no-reboot boost.
- Nag Killer 多种接管模式 · Multiple Nag-Killer takeover modes.
- 自动转向灯 / 连续 AP / 非高速自动变道 · Auto turn signal / Continuous AP / Off-highway auto lane change.
- 智能自动换挡（含障碍物保护）· Smart auto-shift (with obstacle protection).

### 车门、座椅与车身 · Doors, Seats & Body
- 车门快捷开启（滚轮 / 蓝牙按键联动，多重安全门控）· One-tap door open (scroll-wheel / Bluetooth button, multi-layer safety gate).
- 副驾座椅记忆（无人/有人位置、上车自动后调、物理开关让行）· Passenger seat memory.
- 自动雨刮抑制 / 开门双闪 · Auto wiper suppression / door-ajar hazard lights.
- 自动 & 单按强驻车 · Auto & single-press strong parking brake.
- 灯光与领航模式（AP 远光 / 爆闪 / 喇叭闪光 / 后雾灯领航）· Lighting & pilot modes.

### 舒适与进阶 · Comfort & Advanced
- 安全带提醒抑制 · Seatbelt reminder suppression.
- 锁车空调自动干燥 · Cabin-AC auto-dry after lock.
- 门把手开前备箱 · Door-handle frunk release.
- 自动运动模式 · Auto Sport mode.
- 礼貌脉冲喇叭（轻按短鸣、长按放行）· Polite pulse horn.

### 电池与热管理 · Battery & Thermal
- 动力电池 / 电芯 / DCDC 实时看板 · Live battery / cell / DCDC dashboard.
- 电池预热 + 热管理回路可视化 · Battery preheat + thermal-loop visualization.

### 网络与诊断 · Network & Diagnostics
- Wi-Fi 中继（AP+STA）与域名过滤 · Wi-Fi relay (AP+STA) and DNS filtering.
- C5 双频 / C6 单频无线支持 · C5 dual-band / C6 single-band wireless.
- CAN 抓包与 CSV 导出 · CAN capture & CSV export.
- 兼容 S3XY 蓝牙按键 · S3XY Bluetooth button support.

### 🆕 召唤距离（无限距离召唤）· Summon Distance (Unlimited)
- 突破原厂召唤半径限制 · Breaks through the OEM summon radius limit.
- 开关持久化，默认关闭 · Persisted toggle, off by default.
- 实时显示到目标点距离 · Real-time distance-to-target display.

> ⚠️ 请务必在空旷安全场地测试，并保持默认关闭。· Test only in an open, safe area and keep it off by default.

---

## 致谢 / Acknowledgments

本项目基于以下开源项目与开发者的贡献，特此感谢！
This project builds on the contributions of the following open-source projects and developers. Thank you!

- **P4can-universal-unlock**（上游源头 / upstream origin）— 06066060606060/P4can-universal-unlock
- **P4can-No-Reboot** — baicyber/P4can-No-Reboot
- **P4can-universal-noreboot-plus** — VictorHall6055/P4can-universal-noreboot-plus



## 本次修复 · Recent Fixes

- 🔧 **灯光爆闪稳定性**：修复偶发「几秒自动退出」，长时间连续爆闪不再中断。· Fixed occasional strobe auto-stop; long continuous strobing no longer drops.
- 🔧 **AP 强制远光**：修复按键切换失效的回归问题。· Fixed a regression where the AP forced high-beam button stopped working.
- 🎨 **界面重设计**：配色更清爽（告别死黑），菜单分类更合理。· Cleaner palette (no more pitch black) and better menu grouping.
- ✅ **代码质量**：多轮审查修复并发、门控、竞态与前端细节。· Multiple review rounds fixed concurrency, gating, races, and frontend details.

## 赞助 / Sponsor

如果本项目对你有帮助，欢迎请我喝杯咖啡 ☕，感谢支持！
If this project helps you, buy me a coffee ☕. Thank you for your support!

| 支付宝 Alipay | 微信 WeChat |
| :---: | :---: |
| <img src="sponsor/alipay.jpg" width="200"> | <img src="sponsor/wechat.jpg" width="200"> |

## 车型支持 · Supported Models

Model 3 Highland（焕新版）· Model Y Juniper（焕新版）· Model 3 / Y 旧款（含拨杆）· Model Y L

---

## 安全声明 · Safety Notice

本项目仅供学习、研究与个人车辆合法辅助功能测试。行车时请遵守交规、保持完全接管。任何改装导致的风险由使用者自行承担。
This project is for learning, research, and personal legal assisted-driving testing only. Always obey traffic laws and keep full control. Any risk from modification is the user's own responsibility.
