# v1.1.3 错误日志抓取与分析（2026-12-26 18:38）

> 只读抓取：`/log/zve10plugin.log`（558,617 B / 7,367 行 / 11 次启动）、`/log/zvp_w0.log`、`/log/zvp_mtf.log`、`/tmp/dmesg3.txt`、`/tmp/zvp_prefs.bin`、`/tmp/kikilog.dat`；未改相机设置。  
> 相机：v1.1.3 full-zh（1,975,436 B，SHA256 `67479fdf…6bb4c`），当前启动 uptime 1377s，USB 正常；当前在回放 DSC02924。

## 结论（先看这个）

1. **新问题：v1.1.3 下“RAW14 开启 + HD 10bit 422 150M + OpenGate 3:2 24p”开始录像时，相机硬复位 2 次。**
   - 第 1 次：boot 9（v1.1.3 首次启动）RAW14 于 419.8s 被重新开启，570.9s `REC_START` 后立即复位（boot 9 已过 10s 试运行窗口，熔断未捕获）。
   - 第 2 次：boot 10 启动后 19.0s 按录制（`REC_START`），约 20s 时再次硬复位；boot 11 启动时熔断生效：`[hires] trial guard tripped: previous reset under hires=17 og=4 -> downgraded to OFF`，把 **hires 与 OpenGate 自动降为 OFF**。
   - 降级后：boot 11 内 RAW14 仍开，**录像 6 次 REC_START / 4 次 REC_STOP_SETTLED 均未再复位**（27.2s/40.6s/50.4s/1264.8s/1325.8s 等）；RAW14 单独开 + (hires/og OFF) 时录像正常。
   - 旧 v1.1.1（boot 8，同 raw14 + hires17 + 旧“合并采样 24p”）运行 5,022s 未见录像硬复位 → 说明问题与新 **OpenGate 3:2 路线** 及 RAW14/hires 组合相关，不是旧版就有的现象。
   - 目前 **RAW14 仍为 ON**（prefs 182=1），hires/OpenGate 已由熔断写成 OFF（prefs 108=0 / 109=0）；**建议保持 RAW14 关闭、hires/OpenGate 保持 OFF，直到作者修复**。
2. **FTP 边拍边推失败不是插件崩溃**：相机目标写的是 `192.168.0.105:8080`，而本机 WLAN IP 是 **`192.168.0.106`**，且 PC 未监听 8080；boot 11 共 20 条 `ftp upload fail ... rc=7 (Couldn't connect to server)`，boot 8 是 rc=28 超时。把目标改成 `192.168.0.106:8080` 并在 PC 起 FTP 服务即可。
3. **唤醒仍有“先失败后自愈”**：boot 11 两次 `power_key` 唤醒（1261.6s、1322.7s）都是 `WB 读取失败` + `lut restore end rc=-1` + 预览重试 1–2 次后 `rc=0`，约 4–6 秒恢复；无挂死。v1.1.3 比 v1.1.1 少了挂死风险，但仍非“零失败”。
4. **双重曝光 Standard（q=0）工作正常**：boot 11 在 822.9s 武装，`mem(arm) free=24636kB`，02923/02924 两张，4577ms 合成 `DE_2923_2924.JPG`，无重启；**HD（q=1）在 v1.1.3 下尚未复测**（#165 主要修 HD 内存路径）。
5. 无 SD/文件系统写入失败、无 OOM/panic、dmesg 无错误（仅 UDIF suspend/resume wdt 正常日志）；FBRK 的 `arm refused: in playback`、`exposure timeout 1529ms -> cancel` 是回放中操作被拒/超时，非严重问题。

## 系统状态

- 当前 boot：uptime 8.3 → 1377s（约 23 分钟），插件 v1.1.3，无新自动重启（boot 11 起）。
- 本日志 11 次启动：boot 1–8 为 v1.1.1 时代（含 4 次重曝自动重启）；boot 9 起为 v1.1.3。
- prefs（188 B）对比更新后基线：
  - `108: 17→0`（hires → OFF，熔断写入）
  - `109: 4→0`（OpenGate → OFF，熔断写入）
  - `173: 10→11`（pose_sel_idx，切换姿势包）
  - `182: 0→1`（RAW14 重新开启）
  - 其余不变；RAW14 magic `0x5A` 保留。
- 相机当前有效设置：LUT Leica M9 Color、安全快门 1/125s、AWB 优化、temp overlay、5GHz 等保留；hires/OpenGate OFF；RAW14 ON；pose 已切换。

## 时间线（关键行号）

| 启动 | 行号 | uptime | 事件 |
|---|---|---|---|
| boot 9 | 4561–5295 | 8→571s | v1.1.3 首次启动；`raw14patch` 0 条 → 419.8s（5127/5128）用户重新开启 RAW14；570.9s（5295）`REC_START` → 复位 |
| boot 10 | 5296–5482 | 8→20s | 启动即 `raw14patch applied`（5433）、`hires=17`（5428）、`OpenGate 3:2 24p`（5429）；19.0s（5481）`REC_START` → 复位 |
| boot 11 | 5483–7367 | 8→1377s | 11.7s（5615）`trial guard tripped ... hires=17 og=4 -> downgraded to OFF`；11.8s raw14 仍应用；27–50s 三次录像正常；822–870s 重曝 q=0 成功；896–901s FTP 失败；1187s dexp 取消；1261/1322s 唤醒 + 录像（hires/og OFF）均未复位 |

### 录像复位证据

```
boot 9:  [zvp 407594] [reclock] REC_START ...            (未开 RAW14 时，未见复位)
         [zvp 419779] [raw14patch] applied ...           (重新开启 RAW14)
         [zvp 570910] [reclock] REC_START mode=AWB+AE ... → 随后新启动 boot 10
boot 10: [zvp 11879] [hires] restore prefs -> mode=17 ...
         [zvp 11882] [opengate] restore prefs -> mode=4 ... OpenGate 3:2 24p ...
         [zvp 11894] [raw14patch] applied ...
         [zvp 19020] [reclock] REC_START ... → 随后新启动 boot 11
boot 11: [zvp 11748] [hires] trial guard tripped: previous reset under hires=17 og=4 -> downgraded to OFF
         [zvp 11763] [raw14patch] applied ...
         [zvp 27248/31488/33038 ...] REC_START / REC_STOP_SETTLED → 正常
```

> 第 1 次复位发生在试运行 10s 窗口之后（24.9s 已 clear），所以熔断未捕获；第 2 次复位发生在启动后 20s 内，被熔断捕获并自动降级。

## 其他日志项

### FTP 失败（目标 IP 错误）

- boot 11：`ftp upload fail ... rc=7 (Couldn't connect to server) ... 192.168.0.105:8080` ×20（02915–02924 等，每文件重试 2 次）。
- boot 8：`rc=28 (Timeout was reached) ... 192.168.0.105:8080` 与 `192.168.0.1`。
- 本机 IP：WLAN `192.168.0.106`；`192.168.0.105:8080` 无监听（Test-NetConnection False）。→ 目标应改为 `192.168.0.106:8080`，并在 PC 起 FTP 服务；相机的 `[share] wlan0 (direct STA) ready` 正常。

### 唤醒（v1.1.3 仍先失败后自愈）

- boot 11：`resume` 9 次（2 次 `power_key`、其余 boottime/ui_gap）；`preview retry end rc=0` 2、`rc=-1` 2；`lut restore end rc=-1` 2、`rc=0` 3；`原厂 WB 读取失败` 2。
- 1261.6s / 1322.7s 两次唤醒都是先 `wb rc=-1` + `lut restore rc=-1`，1–2 次重试后 `preview submit rc=0` → `retry end rc=0`，约 4–6 秒恢复；伴随 `[cal] 休眠/息屏唤醒检测到重置，已重刷源模板`。无挂死。

### 双重曝光（q=0 成功；HD 待测）

- boot 11：822.9s `armed blend=1 alpha=1 q=0 seq=4`，`mem(arm) free=24636kB cached=37612kB`；02923、02924 两拍 → `DE_2923_2924.JPG`（4577ms）；无重启。
- boot 8（v1.1.1）：Standard q=0 也成功：02904/02905（重拍 1 次）、02906→02907、02912→02913。
- 旧版 HD q=1 的 4 次复位（02891/94/97/2903）是 #165 的对象；v1.1.3 尚未在 HD q=1 下复测。

### 其他

- FBRK：boot 11 有 12 次 `arm refused: in playback` + 1 次 `exposure timeout 1529ms -> cancel`（回放中按包围、超时取消），非严重。
- `[vmeta] no new clip found after 15 tries, skip write` 仍偶发（预期）。
- `[share] scan_media` 299 items；`[pose]` 正常；`[cbut]`/温度正常（箱温 19–24°C，电池 36.7°C）。
- dmesg：仅 `UDIF: suspend/resume wdt`；无 MMC/USB fops 报错。

## 建议

1. **先稳定**：保持 hires / OpenGate OFF（已由熔断降级）；**把 RAW14 关掉**（当前仍 ON；#161 未修，且本次两次复位都伴随 RAW14 开启）。等作者修复后再开。
2. **验证 #165**：在 RAW14 OFF、hires/OpenGate OFF 下测一次 HD（q=1）双曝，确认不再自动重启；可把结果补到 #165。
3. **FTP**：把相机 FTP 目标改为 `192.168.0.106:8080` 并在 PC 起 FTP 服务（需要的话我来起。
4. **新 bug 反馈**：建议把“录像硬复位 + 熔断”另开 issue（或评论 #161/#47），附本次完整日志；草稿已备好 `ISSUE-v1.1.3-RESET-DRAFT.md`。

## 本次抓取文件

`work/issues/after113/`：
- `zve10plugin.log`（558,617 B，完整）
- `zvp_w0.log`、`zvp_mtf.log`、`zvm_mod.log`、`dmesg3.txt`、`zvp_prefs.bin`、`kikilog.dat`
- 分析脚本：`scan.py`、`scan_after.py`、`scan_boots.py`、`scan_detail.py`、`scan_detail2.py`、`scan_wake_rec.py`、`scan_rec.py`、`stats.py`
