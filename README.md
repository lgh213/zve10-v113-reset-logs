# ZVE10-Plugin v1.1.3 录像硬复位日志

对应 Issue：https://github.com/nolan2628/ZVE10-Plugin/issues/175

- 机型：Sony ZV-E10（ILCE-ZV-E10，一代），固件 2.02
- 插件：v1.1.3 full-zh（1,975,436 B，SHA256 `67479fdf328eb9686c3ece5507d5d279d447640969255f723977019c53c6bb4c`）
- 现象：RAW14 + HD 10bit 422 150M（hires=17）+ OpenGate 3:2 24p（opengate=4）下按录制 → 相机硬复位 2 次；boot 11 熔断降级 hires/opengate 为 OFF。
- 文件：
  - `zve10plugin.log`：完整日志（558,617 B / 7,367 行 / 11 次启动）
  - `REPORT.md`：详细分析（时间线、日志行号、当前设置、FTP/唤醒/双曝结论）
  - `dmesg3.txt`：当前启动 dmesg
  - `zvp_w0.log`、`zvp_mtf.log`、`zvm_mod.log`：辅助日志
  - `zvp_prefs.bin`：抓取时 prefs（188 B；RAW14 重新开启、hires/opengate 被熔断写成 OFF）
