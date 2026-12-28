# LE270 版本发布记录

源码仓:`/opt/disk/LE270`(master)。每个包的 `release.txt` 记有 git_head 与 `db_version_uniq_id`;各包 git_dirty 多为 true(构建快照含少量在途改动),以 git_head 为界归组。

> 下表包名即下载链接,点击直接下载对应固件文件(绝对地址指向 master 分支,重命名/换分支时需同步更新)。

## 一览

| 版本 | 日期 | git_head | 角色 | 包(点击下载) |
|---|---|---|---|---|
| V261129 | 2026-11-29 | 1761153f | — | [LE270-V261129.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/LE270-V261129.7z) |
| V261202 | 2026-12-02 | 3a73026d | BMS | [ST82_BMS_V261202.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261202.7z) |
| V261203 | 2026-12-03 | f634f3d9 | BMS / PILE | [ST82_BMS_V261203.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261203.7z) / [ST82_PILE_V261203.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261203.7z) |
| V261205 | 2026-12-05 | 41fb772c | BMS / PILE | 全包:[ST82_BMS_V261205.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261205.7z) / [ST82_PILE_V261205.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261205.7z)<br>差分:[BMS_OTA_V261203-V261205.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/BMS_OTA_V261203-V261205.bin) / [PILE_OTA_V261203-V261205.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/PILE_OTA_V261203-V261205.bin) |
| V261208 | 2026-12-08 | BMS 4ec8b7b6 / PILE d78ecdb2 | BMS / PILE | 全包:[ST82_BMS_V261208.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261208.7z) / [ST82_PILE_V261208.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261208.7z)<br>差分:[ST82_BMS_OTA_V261205-V261208.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261205-V261208.bin) / [ST82_PILE_OTA_V261205-V261208.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261205-V261208.bin) |
| V261211 | 2026-12-11 | 9ecf5e58 | BMS / PILE | 全包:[ST82_BMS_V261211.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261211.7z) / [ST82_PILE_V261211.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261211.7z)<br>差分:[ST82_BMS_OTA_V261208-V261211.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261208-V261211.bin) / [ST82_PILE_OTA_V261208-V261211.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261208-V261211.bin) |
| V261212 | 2026-12-12 | 9ecf5e58 | BMS / PILE | OTA 测试版。全包:[ST82_BMS_V261212.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261212.7z) / [ST82_PILE_V261212.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261212.7z)<br>差分:[ST82_BMS_OTA_V261211-V261212.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261211-V261212.bin) / [ST82_PILE_OTA_V261211-V261212.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261211-V261212.bin) |
| V261213 | 2026-12-13 | 55f14235 | BMS / PILE | 全包:[ST82_BMS_V261213.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261213.7z) / [ST82_PILE_V261213.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261213.7z)<br>差分:[ST82_BMS_OTA_V261212-V261213.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261212-V261213.bin) / [ST82_PILE_OTA_V261212-V261213.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261212-V261213.bin) |
| V261217 | 2026-12-17 | 2240995d | BMS / PILE | 全包:[ST82_BMS_V261217.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261217.7z) / [ST82_PILE_V261217.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261217.7z)<br>差分:[ST82_BMS_OTA_V261213-V261217.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261213-V261217.bin) / [ST82_PILE_OTA_V261213-V261217.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261213-V261217.bin) |
| V261218 | 2026-12-18 | 63da3c0e | BMS / PILE | 全包:[ST82_BMS_V261218.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261218.7z) / [ST82_PILE_V261218.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261218.7z)<br>差分:[ST82_BMS_OTA_V261217-V261218.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261217-V261218.bin) / [ST82_PILE_OTA_V261217-V261218.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261217-V261218.bin) |
| V261219 | 2026-12-19 | 1c7c7146 | BMS / PILE | 全包:[ST82_BMS_V261219.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261219.7z) / [ST82_PILE_V261219.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261219.7z)<br>差分:[ST82_BMS_OTA_V261218-V261219.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261218-V261219.bin) / [ST82_PILE_OTA_V261218-V261219.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261218-V261219.bin) |
| V261224 | 2026-12-24 | 1ec1566d | BMS / PILE | 全包:[ST82_BMS_V261224.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261224.7z) / [ST82_PILE_V261224.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261224.7z)<br>差分:[ST82_BMS_OTA_V261219-V261224.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261219-V261224.bin) / [ST82_PILE_OTA_V261219-V261224.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261219-V261224.bin) |
| V261225 | 2026-12-25 | f8f4fd71 | BMS / PILE | 全包:[ST82_BMS_V261225.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261225.7z) / [ST82_PILE_V261225.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261225.7z)<br>差分:[ST82_BMS_OTA_V261224-V261225.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261224-V261225.bin) / [ST82_PILE_OTA_V261224-V261225.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261224-V261225.bin) |
| V261226 | 2026-12-25 | f1be8605 | BMS / PILE | 全包:[ST82_BMS_V261226.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261226.7z) / [ST82_PILE_V261226.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261226.7z)<br>差分:[ST82_BMS_OTA_V261225-V261226.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261225-V261226.bin) / [ST82_PILE_OTA_V261225-V261226.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261225-V261226.bin) |
| V261227 | 2026-12-25 | 3213e239 | BMS / PILE | 全包:[ST82_BMS_V261227.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261227.7z) / [ST82_PILE_V261227.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261227.7z)<br>差分:[ST82_BMS_OTA_V261226-V261227.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261226-V261227.bin) / [ST82_PILE_OTA_V261226-V261227.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261226-V261227.bin) |
| V261228 | 2026-12-25 | 142e916b | BMS / PILE | 全包:[ST82_BMS_V261228.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261228.7z) / [ST82_PILE_V261228.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261228.7z)<br>差分:[ST82_BMS_OTA_V261227-V261228.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261227-V261228.bin) / [ST82_PILE_OTA_V261227-V261228.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261227-V261228.bin) |
| V261229 | 2026-12-29 | baabd29c | BMS / PILE | 全包:[ST82_BMS_V261229.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261229.7z) / [ST82_PILE_V261229.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261229.7z)<br>差分:[ST82_BMS_OTA_V261228-V261229.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261228-V261229.bin) / [ST82_PILE_OTA_V261228-V261229.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261228-V261229.bin) |

## V261129 — 首个全功能版(2026-11-29,uniq 0xffb435a8)

包:[LE270-V261129.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/LE270-V261129.7z)

- 通信基线成型:JT808(2013/2019 消息头可切换)+ NT/BMS TLV + 铁塔协议三平台打通,一次采集双平台上报。
- 主机测试门禁入库:测试框架、行为基线、check-trace 与 printf 格式符静态拦截并入 run_tests.sh。
- OTA 全链路落地:0x8300 触发 → ota_fetch 分块落盘 → BMS IAP 升级 → 0x0300 结果上报,4G 差分包真机升级验证成功。
- AT+OTA= 定稿为设备主动申请:BMS 卡 BOOT 时上报一次,取代旧的 REQ 文本方案。
- 功耗起步:新增 app_lpm 开机自动睡眠(AT S24=5 s),DA213 震动改定时唤醒 + burst 采样 + 滑窗判定。
- 修掉一批真机问题:ICCID 假卡号(A/D 填充)、终端 SN 改取 IMEI 后 12 位、0x0201 应答体错位、里程单位、BMS 总电压溢出等。
- 工程化:仓库根 build.sh 一键编对板级项目(LE270-CN-1S3W6-10-OPEN),只认 build successfully。

## V261202 — 版本串真实化 + 角色区分定案(2026-12-02,uniq 0x7fdfd63a)

包:[ST82_BMS_V261202.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261202.7z)

- 0x0102 鉴权与铁塔 softVersion 改用固件真实版本串,不再硬编码 LE270-BMS-V1.0。
- 角色区分定案在 JT808 透传类型字节:BMS=0xE3、充电桩=0xF6(`-DJT_ROLE_PILE=1` 出桩版),作废 SRC=4 方案。
- 版本串带角色前缀(ST82_BMS_/ST82_PILE_),BMS 机型/硬件版改从 0xB7 的 SN 段按位解析。
- build.sh 支持 `--ver` 手动指定版本串;开机判定引入 target 维度,刷失败回旧版报 FAIL 并保留重试。
- 睡眠收口:显式锁死 SLEEP2/HIBERNATE,app_acc 改"进 S1 才采样"双态,并作废上一轮"AP 没睡"的误判结论。
- 0x0107 终端信息进入 ONLINE 时主动上报,失败转补报缓存。
- ota_release 发布工具链:内嵌版本按整条 token 对账,归档后自动压 <角色>-<版本>.7z。

## V261203 — 双角色正式发版(2026-12-03,BMS uniq 0x61f24e8b / PILE uniq 0xef1ace2b)

包:[ST82_BMS_V261203.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261203.7z) / [ST82_PILE_V261203.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261203.7z)

- BMS 与充电桩(PILE)两个角色首次并行正式发版。
- AT+OTA= 上报改六字段(新增"升级模块"栏),HIL 按末栏区分两条 AT+OTA=BMS 申请。
- 发 AT+OTA= 前先补读一次 0xB7,别把"还没采到"当成"读不到"。
- LED 定案:pin16=net 灯、pin25=GPS 灯,真机两轮确认均为高有效,休眠默认不灭灯(宏 LED_SLEEP_OFF 可切回)。

## V261205 — 治断电、定上报节奏(2026-12-05,BMS uniq 0xd4d55ad0 / PILE uniq 0x4dffef1b)

包:全包 [ST82_BMS_V261205.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261205.7z) / [ST82_PILE_V261205.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261205.7z);差分 [BMS_OTA_V261203-V261205.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/BMS_OTA_V261203-V261205.bin) / [PILE_OTA_V261203-V261205.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/PILE_OTA_V261203-V261205.bin)

- 治"每 8 分钟被 BMS 断电":新增 0x55 心跳、采集与泵解耦并改用真实 tick 时基、睡后重配。
- 上报节奏定稿:唤醒锁 1 h 且锁定期不读传感器,空闲档 BMS 数据 1 h 一条,铁塔空闲档同步对齐 1 h。
- 里程改为按 GPS 速度逐秒积分,与上报周期彻底脱钩。
- LED 不健康态改 1Hz 闪烁(亮 1 s 灭 1 s),闪烁定时器只在不健康时跑。
- 留痕加固:上行加成功与平台应答留痕、震动 kick 加留痕,cust_app 15 条含中文 log 串全改 ASCII。
- OTA URL 上限 128→256,并把"超长"与"格式不符"两种拒绝分开报错。
- 差分包改名带角色前缀 ST82_BMS_OTA_/ST82_PILE_OTA_,随全包发 V261203→V261205 差分。

## V261208 — 三档节拍 + 桩版永不休眠(2026-12-08,BMS uniq 0x9ff8873e / PILE uniq 0x7ffb9aa8)

包:[ST82_BMS_V261208.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261208.7z) / [ST82_PILE_V261208.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261208.7z) + 差分 [ST82_BMS_OTA_V261205-V261208.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261205-V261208.bin) / [ST82_PILE_OTA_V261205-V261208.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261205-V261208.bin)

- BMS 数据上报改三档节拍:充放电 30 s、唤醒 3 min、空闲 1 h(2026-12-07 需求)。
- 平台 0x8900 下发参数后立即回报一条,不再等下一拍。
- 新增 ±100 mA 睡眠电流门:电流超阈不休眠,休眠期心跳放宽到 5 min。
- 桩版(PILE)永不休眠:整镜像关掉 auto-sleep,BMS 版功耗策略不变。
- build.sh 睡眠校验按角色分岔,桩版期望「PILE role -> auto-sleep DISABLED」,不再拿 BMS 侧串假红;b/bb 自动归档选项入库。

## V261211 — 治断电循环 + 链路自愈(2026-12-11,BMS uniq 0xff3d9bf5 / PILE uniq 0x73ffb5b0)

包:全包 [ST82_BMS_V261211.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261211.7z) / [ST82_PILE_V261211.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261211.7z);差分 [ST82_BMS_OTA_V261208-V261211.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261208-V261211.bin) / [ST82_PILE_OTA_V261208-V261211.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261208-V261211.bin)

- 断电循环与 JT 离线根因一批修复:e.net 注册即报、BMS 读写整笔持 VDD_EXT 锁、connect 不交脏 fd、DNS 解析器绑 cid1、应答窗 300→1500 ms。
- 链路自愈三件套:震动唤醒分档、PDP 掉线重拨、半死链路看门狗(两路独立审查的问题一并修掉)。
- AT+OTA= 包类型字段改 0=全量包、1=差分包(2026-12-11 平台新口径),两角色断言与行为基线同步。
- BMS 采集日志降噪 35 行/帧 → 2 行/帧:配置应答不打、汇总带压差、明细按变化触发。
- 随发 V261208→V261211 双角色差分包(76.8 KB / 72.8 KB)。

## V261212 — OTA 测试版(2026-12-12,BMS uniq 0xee91f32f / PILE uniq 0xf3dd3546)

包:全包 [ST82_BMS_V261212.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261212.7z) / [ST82_PILE_V261212.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261212.7z);差分 [ST82_BMS_OTA_V261211-V261212.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261211-V261212.bin) / [ST82_PILE_OTA_V261211-V261212.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261211-V261212.bin)

- 与 V261211 同一份源码(git_head 9ecf5e58),仅版本串与构建指纹不同,专用于真机走一遍 V261211→V261212 差分升级链路。
- 同代码差分天然只有几 KB(PILE 包 3.6 KB,低于脚本 20 KB 的"空转包"提示线,属预期,非制包错误)。
- 本版为测试版,不携带任何功能改动;双角色差分包齐发(BMS 3.7 KB / PILE 3.6 KB)。

## V261213 — AT+OTA= 口径收口 + 升级可靠性(2026-12-13,BMS uniq 0x7fff15ed / PILE uniq 0xfe6b4134)

包:全包 [ST82_BMS_V261213.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261213.7z) / [ST82_PILE_V261213.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261213.7z);差分 [ST82_BMS_OTA_V261212-V261213.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261212-V261213.bin) / [ST82_PILE_OTA_V261212-V261213.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261212-V261213.bin)

- AT+OTA= 硬件栏改裸数字:申请条变 `AT+OTA=BMS,604,3,D1P805,0,0`,平台按数字解析,写 "V03" 对不上栏。
- BMS 升级下载段新增独立防休眠票 bmsdl:下载是全流程最长一段,睡/醒抖会漏 JT 心跳应答触发半死链路看门狗拆链,整轮 FAIL phase=dl 白跑。
- BMS 终态文本落盘 WAL(bms_rpt.d):先落盘再发、tmp+rename 转正、送达即停、同结论只写一次,判决后断电不再永久丢终态上报。
- 门禁新增锁名长度检查(≤8 字符):超长票在 slpman 表里是静默建不上而非报错,20261210 的 "lock_table FULL" 曾因此白查一轮。
- 随发 V261212→V261213 双角色差分包(60.2 KB / 64.3 KB,真实改动量级)。

## V261217 — 上报口径收口 + 链路加固(2026-12-17,BMS uniq 0xefd98403 / PILE uniq 0xf5d23481)

包:全包 [ST82_BMS_V261217.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261217.7z) / [ST82_PILE_V261217.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261217.7z);差分 [ST82_BMS_OTA_V261213-V261217.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261213-V261217.bin) / [ST82_PILE_OTA_V261213-V261217.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261213-V261217.bin)

- BMS 升级上报口径按平台 12-15/16 新定案收口:终态前移到 0x25 校验通过当刻,DL 只报首尾,取消 VERIFY=OK/JUMP。
- BMS 主动帧(TYPE=0x02)改 kick 立即上报,拍内夹掉等待,端到端 ≤2.05 s(2% 命中率边界写进规格)。
- NT 下行加帧间闸门,消灭 60 s 处 0x55+0x06 粘包丢帧;闸门醒来复检 IAP 红线,放弃发送时自置的等待态与唤醒票。
- 文档与门禁:4G→BMS 下行指令清单(NT 三条 + Modbus IAP 六条)入库,host_test 闸门把 asan 退出码真正传出。
- 随发 V261213→V261217 双角色差分包(69.4 KB / 66.3 KB)。

## V261218 — 治"后台改参数慢一拍"(2026-12-18,BMS uniq 0x3fef4fa1 / PILE uniq 0x7f4bf097)

包:全包 [ST82_BMS_V261218.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261218.7z) / [ST82_PILE_V261218.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261218.7z);差分 [ST82_BMS_OTA_V261217-V261218.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261217-V261218.bin) / [ST82_PILE_OTA_V261217-V261218.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261217-V261218.bin)

- 现场三条投诉(改一次不动、改第二次显示第一次的值、有时不及时上报)同源修复:回读判据改为触发读之前取 seq 快照、在飞读先结掉,补报给平台的不再是下发前的旧帧。
- 0x8103 改服务器地址:先回 0x0001 回执再拆链(原来平台永远等不到回执);回执 result 不再写死 0,逐项计数(全未落地=1、空体=2)。
- 0x8202 临时跟踪永不到期的缺陷修复:s_up_s 累加恒为 0 导致 report_ms 被永久钉住、盖掉平台后续改的 0x0029,改用真实 tick;此后每开机联网满 5 s 发一条 0x0F01 校时。
- 主机测试补齐:mock_bms 加应答延迟旋钮(旧 mock "发请求⇒立刻有新帧"恒真,这一族缺陷测不出来),新增 6 节 52 条断言,牙齿检查失败值与现场投诉逐字对上。
- 发布工具:新增 release_dual.sh,两支固件一条命令发完、每支只出最新差分包。
- 随发 V261217→V261218 双角色差分包(62.7 KB / 63.2 KB)。

## V261219 — 改参数三段必达(2026-12-19,BMS uniq 0x7fbf24ac / PILE uniq 0x6d9edabc)

包:全包 [ST82_BMS_V261219.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261219.7z) / [ST82_PILE_V261219.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261219.7z);差分 [ST82_BMS_OTA_V261218-V261219.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261218-V261219.bin) / [ST82_PILE_OTA_V261218-V261219.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261218-V261219.bin)

- 后台改参数做成三段必达:写按从机 0x02 回显重发(≤10 遍,始终不回显则 0x0001 如实回 result=1)、读先等在飞与回显再每 400 ms 重问、报要"新帧+交给 socket+平台按流水号 ack"三段齐全才销账,现场"改了半小时才生效"的尾巴就此闭合。
- NT 帧间闸门 BMS_TX_GAP_MS 20→50 ms:旧值是拿"交给驱动的时刻+估算线时间"算的,出脚受调度与 FIFO 影响这段差值从没进账。
- 新增 `JT set echo` 回读比对日志:设置被 ack 后记 (标识,期望值),下一拍真新帧逐字节比,打 match/ABSENT/MISMATCH——"参数不生效"工单当场分清是设备没应用还是单位取整/读写不同变量。
- host_test:mock_bms 加丢回显/丢读应答两档故障注入,新增 4 节 101 条 + 16 条断言,核心那条"补报的 0x0900 必须带新值"两次牙齿检查都红回旧签名。
- 随发 V261218→V261219 双角色差分包(64.6 KB / 65.1 KB)。

## V261224 — BMS 升级改走 55AA 链路 + 机柜地址(2026-12-24,BMS uniq 0xd78fcdd1 / PILE uniq 0xff5f1dfc)

包:全包 [ST82_BMS_V261224.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261224.7z) / [ST82_PILE_V261224.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261224.7z);差分 [ST82_BMS_OTA_V261219-V261224.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261219-V261224.bin) / [ST82_PILE_OTA_V261219-V261224.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261219-V261224.bin)

- BMS 固件升级引擎改走 55AA 链路(bms_upg):A0 复位进升级→A2 包信息→A3 严格一问一答→A4 跳转,marker 断点续刷;旧 Modbus IAP 宏隔离、默认停用,两引擎 marker 与包文件各自独立。
- 55AA 引擎一波修复:帧长口径对齐从机 512 B/帧与整包 AppSize、首帧 0x82、分片 4 字节对齐、读写/续刷/终态收口,进度事件补齐 BMS OTA 前缀对齐平台口径。
- 铁塔角色门禁:充电桩版(JT_ROLE_PILE=1)不启铁塔后端;机柜地址新增 app_cabinet(host:port 校验、cabinet.d 原子落盘、RAM 缓存、每日上报判据纯函数),经 0x8300 `AT+DSERVER=` 下发、0x0300 回 `AT+USERVER=` 上报。
- 修复质变:BMS 升级引起的 4G 重启不再误发 4G 申请条;E_PROBE 支回填 marker 给"在途让路"留自愈出口;app_cabinet 下溢保护与 clear 返回值修复。
- 测试:test_upg 46 条 + test_upg_session 74 条(mock_upg 回放整轮会话)+ 机柜 4 节 + 铁塔门禁 1 节,3416 断言 0 失败。
- 随发 V261219→V261224 双角色差分包(77.3 KB / 72.7 KB)。

## V261225 — 55AA 对齐上位机 + 防档案倒退(2026-12-25,BMS uniq 0xce9b0135 / PILE uniq 0xe7bad1b9)

包:全包 [ST82_BMS_V261225.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261225.7z) / [ST82_PILE_V261225.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261225.7z);差分 [ST82_BMS_OTA_V261224-V261225.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261224-V261225.bin) / [ST82_PILE_OTA_V261224-V261225.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261224-V261225.bin)

- 4G BMS 55AA 升级逻辑全量对齐上位机 Gps_BootStart:包信息/A3 交互/续刷口径逐条核对上位机行为,协议文档与 codec/会话回放测试同步修订。
- BMS 版本按字节提取(codec 与升级流程文档同步修订)。
- DONE 后拦截旧缓存帧:升级终态已落盘后仍周期性上报旧帧会让平台把已升到的新版本档案倒回旧值,升级闭环后这一路改为宁缺不报。
- 随发 V261224→V261225 双角色差分包(60.5 KB / 63.6 KB)。

## V261226 — 55AA 升级时序与状态上报收口(2026-12-25,BMS uniq 0xfc1f63cf / PILE uniq 0xecc7d8c8)

包:全包 [ST82_BMS_V261226.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261226.7z) / [ST82_PILE_V261226.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261226.7z);差分 [ST82_BMS_OTA_V261225-V261226.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261225-V261226.bin) / [ST82_PILE_OTA_V261225-V261226.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261225-V261226.bin)

- 55AA 升级时序对齐真机:升级状态上报全档收口(WR 各进度都报、会话隔离、失败也能上报);A0/擦除/A4 容错与静默窗按实测参数收口,A3 改顺序读。
- 同步文档:55AA 升级时序表更新到当前参数(A0 10 轮、擦除 20 s、A4 静默 8 s)。
- 随发 V261225→V261226 双角色差分包(42.7 KB / 47.5 KB)。

## V261227 — 升级后新版本跨复位必达(2026-12-25,BMS uniq 0xdb936b0a / PILE uniq 0x77ef67d1)

包:全包 [ST82_BMS_V261227.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261227.7z) / [ST82_PILE_V261227.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261227.7z);差分 [ST82_BMS_OTA_V261226-V261227.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261226-V261227.bin) / [ST82_PILE_OTA_V261226-V261227.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261226-V261227.bin)

- BMS 升级后新版本必达:DONE 一送达即把目标包号落盘 bms_ver.d 并挂 3 s 补踢,4G 即使升级中被断电重启,开机首个 ONLINE 仍按此文件主动拉一帧新 0xB7 经 0x0900 上送,三段(读到新帧+发出+平台按流水号 ack)齐全才删文件;升级窗口用 8 s 静默窗避免把 BOOT 残帧当新帧报。
- 4G 开机无 pending 时主动发申请条默认关闭:宏 JT_OTA_BOOT_REQUEST=0,升级结果改由上面的 WAL 判据闭环。
- 编译收口:该宏为 0 时未使用函数曾致 -Werror 编译失败,本版修掉;test_jt808 同步补 134 行断言。
- release_dual 脚本位置/版本口径随本版同步。
- 随发 V261226→V261227 双角色差分包(67.2 KB / 67.7 KB)。

## V261228 — 55AA 下载段包尾拼接错位修复(2026-12-25,BMS uniq 0x78ab7235 / PILE uniq 0xadbf1b32)

包:全包 [ST82_BMS_V261228.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261228.7z) / [ST82_PILE_V261228.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261228.7z);差分 [ST82_BMS_OTA_V261227-V261228.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261227-V261228.bin) / [ST82_PILE_OTA_V261227-V261228.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261227-V261228.bin)

- 55AA 下载段滑窗余数拼接错位修复:旧实现 memmove 移位方向写反,包总长 %512 落在 (0,12) 时文件尾 12 字节被拼坏,偶发升级 FAIL phase=dl err=-2,且越界读到滑窗缓冲外;buf 紧凑尺寸断言与回放测试同步加强。
- 下载结果回调校验收口:ota_fetch 回调 → worker 的完成交班(状态/返回码/代次/接受值 + 字节记账)统一走这一个通道,下载路径不再依赖回调时序。
- 随发 V261227→V261228 双角色差分包(64.4 KB / 63.9 KB)。

## V261229 — BMS 探针可靠性 + 禁睡档上报节拍(2026-12-29,BMS uniq 0xfb9f27be / PILE uniq 0x6bf52a62)

包:全包 [ST82_BMS_V261229.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_V261229.7z) / [ST82_PILE_V261229.7z](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_V261229.7z);差分 [ST82_BMS_OTA_V261228-V261229.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_BMS_OTA_V261228-V261229.bin) / [ST82_PILE_OTA_V261228-V261229.bin](https://github.com/magicedward/LE270_ST82_FW/raw/master/ST82_PILE_OTA_V261228-V261229.bin)

- 0x27 探针触发阈值 3→10 次连续读超时:60 s 节拍下申请条最晚约 10 分钟才触发,防误判;触发时同步阻塞调用、超时 150 ms,watch 探针绝不发写命令,回 BOOT 只产 STUCK 事件加 600 s 节流。
- 在飞读防护:NT 读请求已发、应答未落地时探针绝不插针(探针会把 UART 切旁路环把 0x06 应答吞掉,形成"数据本来是好的却一直探"的自激循环);升级停在旁路窗口内暂停 NT 节拍推进。
- 探针无应答改走退避:坏帧/无应答不再当"APP 态"返回,返回负值走 300 s 退避分支,不再按命中态每 30 s 复探。
- 禁睡产品档上报节拍定为 3 min;开机首个 ONLINE 立刻补报一条(0x0900/0x0200)不等首个上报周期,只踢一次。
- 随发 V261228→V261229 双角色差分包(55.2 KB / 55.4 KB)。
