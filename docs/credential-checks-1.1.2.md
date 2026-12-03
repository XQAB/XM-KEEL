# issue #1 真机四条验收（1.1.2）

镜像：`skyward-v1.1.2-bixi-OS4.0.0.11.XOHCNXM.img`（候选 `6c69766d…` 刷入 A 槽；发布版 `6e844005…` 内容相同）
时间：2026-12-04 00:07–00:52（Asia/Shanghai）
测试机：`507d820c`（bixi / 2505APX7BC），A 槽，PIN `031108`
`/metadata` 是 `ro` 挂载，但 `mount -o rw,remount /metadata` 与 `keel_vab::metadata_writable(true)` 都通。

## 1. 开关开 → 存一次 → 重启不再问 ✅

- 把 `settings.json` 的 `"remember_credential"` 改 `true` → 重启进 recovery → 外屏数字键盘输 PIN → 点「解密」。
- 日志：
  ```
  [132.452178] the users whose own files are still closed: [999]
  [132.452239] the files of user 999 stay closed: … gatekeeper … the other side is gone
  [132.459019] the password that opened the data partition is kept, sealed
  ```
- `/metadata/keel/credential` 落地，**58 字节**，`-rw-------`。
- 重启后日志：
  ```
  [10.837477] trying the password kept from the last time data was opened
  [10.837530] the data partition is open, so the WLAN comes on
  ```
  屏幕上没有解锁页，直接进首页；`turned` 等设置全部保留。

## 2. 开关关而文件还在 → 第一次解开后文件消失 ✅

- 把开关改回 `false`，保留 `credential` 文件 → 重启。
- 日志（新一次启动，`sed -n '38,60p'` 区间）：
  ```
  [10.392413] the WLAN comes on once the data partition is open
  [10.763060] the kept credential was taken away
  [10.763074] the data partition is open, so the WLAN comes on
  ```
- `ls -la /metadata/keel/` 只剩 `settings.json`（654 字节）。
- 这一行落在 `decrypt::Ended::Opened(Ok(..))` 分支里、`show_closed()` 之后，所以只要分区开了就能判，不必等用户真输密码。

## 3. 开关开但文件不存在 → 重启仍需手输 ✅

- 把开关改回 `true`，此时没有 `credential` 文件 → 重启。
- `recovery.log` **没有任何** `kept credential` / `trying the password` 行（没有东西可读）。
- 外屏停在「输入锁屏密码」页（OCR：`暂不解密` / `输入密码` / `解密后可查看本机文件` / `删除` / `解密`）。

## 4. 开关关且无文件 → 必须手输，未解密时首页显示「未解密」✅

- 点「暂不解密」→ 首页：`XM KEEL` / `bixi · OS4.0.4.0.XOHCNXM · 槽位 A` / `槽位 A 0` / `可用空间 90.7GB` / `解密状态 未解密` / `电量 90%`。

## 结论

四条全过。文件只在这一个前提下存在：开关打开 **且** 用户成功用锁屏密码解开过一次 `/data`。
默认值 `remember_credential = false`（`crates/keel-ui/src/app.rs` 的 `impl Default for State`），
`Settings` 带 `#[serde(default)]`，所以新装机不落盘；1.0.0–1.1.1 里开过开关的机器会在升级后第一次解开时被清掉。

## 复现用脚本

| 脚本 | 用途 |
|---|---|
| `C:\adb\pin.sh` | 外屏输 PIN `031108`（`tapc.sh` 逐键） |
| `C:\adb\tapc.sh <x> <y>` | 外屏单点，坐标按 `(1208-x, 1392-y)` 反算 |
| `C:\adb\dragc.sh <x1> <y1> <x2> <y2> <steps> <ms>` | 外屏慢拖滚动（每步 12–25ms，缺中间 Move 帧不滚） |
| `C:\adb\chord.sh` | 电源键+音量下截外屏图，落 `/keel/run/screenshots/*_KEEL.png` |
| `C:\adb\onrem.sh` / `offrem.sh` / `setrem.sh` | 改 `/metadata/keel/settings.json` 的 `remember_credential` |
| `C:\adb\ocr2.ps1 -Path <png>` | Windows OCR（PS 5.1 + `-ExecutionPolicy Bypass`） |
