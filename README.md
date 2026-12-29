# OPPO Pad 3 Pro（OPD2401）原生双启动研究笔记

**国行 8 GB + 256 GB · ColorOS 17 与 16 同机对照 · 2026-12-29 暂停**

我想让这台平板平时照常启动 ColorOS，需要时再手动选择原生 macOS。做到目前，最有用的发现是两条。

- **项目号 23926 和 8 GB 内存档都能匹配，型号仍过不了预检。** 我在电脑上完成了机型识别、面板解析、内存模拟和启动回退实验，平板上没有运行过移植版 UEFI 或 XNU。
- **从 ColorOS 17 官方回退到 16.0.5.1201 后，Windows 仍未发现能查询的 Bootloader Fastboot。** 这台平板最后一次记录是正常开机、BL 锁定。解锁许可值未知。

我为这次回退和重新整理数据花了不少时间。把过程写下来，希望下一位拿到 OPD2401 的人，可以先对照已有结果，再决定是否值得动自己的设备。本文只发布研究记录，没有可刷镜像、解锁工具或实机安装包。

## 1. 先确认手里是哪台平板

| 项目 | 本机记录 |
|---|---|
| 型号 / 设备代号 / 项目号 | `OPD2401` / `OP5D76L1` / `23926` |
| 平台 / GPU | SM8650（pineapple） / Adreno750v2 |
| 屏幕 / 内存 | 2120 × 3000 / `MemTotal = 7,732,928 KiB` |
| 回退前 | `OPD2401_17.0.0.101(CN01)`，Android 17，B 槽 |
| 官方回退后 | `OPD2401_16.0.5.1201(CN01)`，Android 16，A 槽 |
| 回退后 OTA / 安全补丁 | `OPD2401_11.F.26_2260_202608061906` / 2026-08-01 |
| 回退后内核 | `6.1.141-android14-11-o-g5cdab3b518c1` |

板级对照主要参考 [xin1104/oneplus-pad-pro-macos 的 24516d1](https://github.com/xin1104/oneplus-pad-pro-macos/tree/24516d18b911bf247e532a1e91d278e893d0e52b)。该版本的 [机型表](https://github.com/xin1104/oneplus-pad-pro-macos/blob/24516d18b911bf247e532a1e91d278e893d0e52b/board.toml#L198-L208)列出 OPD2404 和 OPD2403，包含项目号 23926。[安装器预检](https://github.com/xin1104/oneplus-pad-pro-macos/blob/24516d18b911bf247e532a1e91d278e893d0e52b/installer/baseline.py#L540-L588)分别判断型号、项目号、内存和锁状态。

本机的 `ro.boot.prjname` 与 `ro.separate.soft` 都返回 23926，`ro.boot.project_name` 为空。只读最后一个字段会漏掉有用信息。即使补齐项目号，仍需保留独立的型号检查。

## 2. 已经做了哪些适配

下面的改动都在本地研究副本或电脑模型中完成。文中的 v0.1–v0.7 是我的实验编号。上游版本另用提交号标注。

### 机型检测与屏幕解析

早期基于 [25a2492](https://github.com/xin1104/oneplus-pad-pro-macos/tree/25a2492691a6750c478c23150c14f1d913b1b0c3) 修改了 `detect_pad_device.py`。识别出 OPD2401 后只输出核对结果，停止后续设备绑定。标识冲突、关键字段缺失或请求保存时也停止。独立报告可以生成成功，安装许可仍保持关闭。

从 `prepare_pad_dpu.py` 拆出时序和数据包校验，加入截断指令头检测。用 [OPPO 公开的 CSOT NT36532 面板 DTSI](https://github.com/oppo-source/android_kernel_modules_and_devicetree_oppo_sm8650/blob/99e3447041a14fdbf7573aeeeefb431838298e31/vendor/qcom/proprietary/display-devicetree/oplus/panel/dsi-panel-caihong-csot-nt36532-2120-3000-dual-dsc-144Hz-vid.dtsi) 离线解析出双链路、DSC 和七档刷新率。

| 目标刷新率 | 按参考驱动公式计算的相对偏差 |
|---|---:|
| 30、48、60、120、144 Hz | 0 ppm |
| 50 Hz | −70.74 ppm |
| 90 Hz | −106.11 ppm |

这是源码时序计算值。尚未确认这台平板运行时选中的面板配置，也没有验证实际点屏、调压、触控或显示 DMA。GPU 型号字符串已读到，频率表和功放校准仍缺实机证据。

### 8 GB 内存布局与 GPU 内存池

我最初以为知道容量就能套用同档配置。后来发现，**地址跨度相同，里面的保留区也可能不同。**

在 ColorOS 17 上两次看到了相同的 63 个内存块目录，编号为 `16–26、28–31、272–319`。系统页大小为 4096 字节，内存块大小和在线状态无法读取，当前权限下也看不到运行时 FDT 和 `/memory/reg`。

假定每块 128 MiB，高地址的 48 个编号就跨越 6 GiB。[上游 8 GB 合成测试样例](https://github.com/xin1104/oneplus-pad-pro-macos/blob/fcfc12923fb1bd921328d4f00f8f2aa54411db7d/tests/test_ram_storage_tier_matrix.py#L353-L364)也跨越 6 GiB，但按同一假设换算后不覆盖编号 279，本机能看到这个目录。128 MiB 尚未实测，目录存在也不能证明整块可分配。后来者需要核对真实内存范围与保留区。

GPU 部分做了两轮电脑实验。

1. 以 [4d1eea6 的分配器](https://github.com/xin1104/oneplus-pad-pro-macos/blob/4d1eea6ebdc69d5e59687d96ee356c107eb44b8c/package/PadA750SlabPool.inc#L40-L60) 为基线，每次增加 128 MiB 请求。仅把初始池从 2560 MiB 调到 512 MiB，保持上限不变。在累计请求 256 MiB 时，两组池占用相差 2048 MiB。到 3072 MiB 负载时，两组都占用 3072 MiB。降低初始值主要影响轻负载占用。
2. 上游后来已有 [8 GB 分档实现](https://github.com/xin1104/oneplus-pad-pro-macos/blob/fcfc12923fb1bd921328d4f00f8f2aa54411db7d/package/PadMemoryTiers.h#L33-L65)。我在 Windows x64 上用模拟内存块复核了分配和回收，无需把早期实验值再套到新版上。

| 第二轮模拟条件 | 启动时获得 | 峰值 | 释放后仍占用 |
|---|---:|---:|---:|
| 8 GB 档，供应充足 | 512 MiB | 1280 MiB | 512 MiB |
| 8 GB 档，启动时只能提供 64 块 | 128 MiB | 1280 MiB | 256 MiB |

这些数值只描述模型中的池占用，不能换算成平板可用内存增量、帧率或 Metal 兼容性。

### 启动菜单和异常回退

我希望平板不接电脑也能默认进 ColorOS。最值得保留的测试是下面这个跨两次启动的场景。

| 时点 | 合成输入 | 模型中观察到的问题 |
|---|---|---|
| 第一次启动 | 已有一次性 macOS 请求，用户手动选择 Android，清除请求失败 | 本次可以进入 Android，但旧请求可能残留 |
| 第二次启动 | 旧请求仍在，本次清除成功 | 如果只看本次交接记录，旧请求可能看起来像新请求 |

对照代码见 [前置选择逻辑](https://github.com/xin1104/oneplus-pad-pro-macos/blob/24516d18b911bf247e532a1e91d278e893d0e52b/boot/stage0/handoff.h#L509-L572) 和 [调用位置](https://github.com/xin1104/oneplus-pad-pro-macos/blob/24516d18b911bf247e532a1e91d278e893d0e52b/boot/stage0/stage0.c#L376-L395)。这项风险来自两次合成输入，未在真机复现。

我在独立菜单模型里要求先观察到按键释放，再接受本次新的确认。正常情况下默认 Android。若上一次启动未确认、保护记录异常或入口缺失，就暂停自动选择。最终确认层枚举了 172,032 组输入，8 组明确确认后选择 macOS，自动进入 macOS 的有 0 组。组合数无法代表实际故障率，模型也没有接入平板按键或持久存储。

## 3. 三次引导接口实测

同一台原厂锁定设备。B2、B3 在 ColorOS 17 下进行，随后通过官方渠道回退，B4 在 ColorOS 16 下进行。每轮只请求一次重启到 bootloader，均自行回到 ColorOS。没有发送解锁指令。

| Windows 观测项 | B2 · 17 | B3 · 17 | B4 · 16 F.26 |
|---|---:|---:|---:|
| 原 USB 接口断开 | 约 1.70 s | 3.391 s | 3.407 s |
| Android 接口再次出现 | 约 28.24 s | 28.313 s | 26.375 s |
| ADB 恢复 | 28.7 s | 28.5 s | 26.5 s |
| 系统启动完成 | 32.9 s | 33.0 s | 32.7 s |
| USB 采样次数 | 未同口径记录 | 1,315 | 1,315 |
| Fastboot 检出 / 检查 | 未检出 | 0 / 207 | 0 / 200 |

B3 和 B4 使用 Windows 即插即用通知、USB 列表采样和 Fastboot 枚举交叉检查。两轮监听错误均为 0，最大采样间隔分别为 32 ms 和 47 ms。B3 的 USB 标识由 `22D9:2765` 变为 `22D9:2769`，B4 前后均为 `22D9:2769`。期间没有记录到另一种设备。407 次检查只覆盖两次启动。

B4 前确认 OEM 解锁开关开启。返回后记录如下。

```text
ro.boot.bootreason            bootloader
ro.boot.flash.locked          1
ro.boot.vbmeta.device_state   locked
ro.boot.verifiedbootstate     green
sys.boot_completed            1
```

**卡点是未取得可用接口。** 没有向引导加载程序发出 `get_unlock_ability` 查询，结果应记为未知。启动原因只能说明重启请求，不能证明平板停留过可交互的 Fastboot。也没有证据把原因归结为某次升级或永久限制。

## 4. 后来者容易遇到的问题

- **相同显示版本，包标签不同。** [社区回退包目录](https://www.daxiaamu.com/8848/)把 16.0.5.1201 标作 F.88。本机回退后读到 F.26。请分栏记录下载包标签与安装后 OTA，不能按包大小或显示版本推断二者相同。
- **电脑没识别和平板没进入是两个问题。** 这次没有单独更换线材和端口作对照，屏幕是否短暂停留也缺少同步记录。[Android 文档](https://source.android.com/docs/setup/test/running?hl=zh-cn)提到线材和接口可能影响 Fastboot 通信。若已有对照记录，注明屏幕、线材、端口和 Windows 事件比单独贴设备列表更有用。
- **把三种状态分开。** [模式说明](https://source.android.com/docs/core/architecture/bootloader/fastbootd?hl=zh-cn)中，`is-userspace=yes` 对应 fastbootd，`no` 对应引导加载程序。能建立连接、允许解锁、已经解锁各需独立证据。临时 Root、OEM 开关和其他型号的成功记录都不足以证明 OPD2401 可以解锁。
- **能切回 Android 和能救回原厂系统有不同前提。** 菜单自身起不来时，菜单里的回退选项也用不上。Android A/B 槽与移植项目的 EFI/PREV 不是同一套备份。[参考项目完整恢复流程](https://github.com/xin1104/oneplus-pad-pro-macos/blob/24516d18b911bf247e532a1e91d278e893d0e52b/installer/executor.py#L1139-L1193)涉及清除数据。普通文件备份无法恢复启动分区。
- **不要为了补一条记录承担数据损失。** [Android 解锁规范](https://source.android.com/docs/core/architecture/bootloader/locking_unlocking?hl=zh-cn)要求确认解锁后重置设备。我没有验证这台机器在系统和 Recovery 都不可用时的独立恢复路径，也不建议用一加或其他同芯片设备的镜像试错。

## 5. 给上游维护者的改进建议

这些建议针对上面链接的提交，后续版本可能已经有变化。每项都可以先在电脑端做回归测试。

| 建议 | 一个可复核的验收用例 |
|---|---|
| 为未知机型提供只读报告，把能识别与能安装分开显示 | 输入 OPD2401、23926、8 GB、locked。报告同时显示项目号匹配、型号未支持、BL 锁定，且不进入设备绑定 |
| 统一检测脚本和安装器的内存分档函数 | 旧检测逻辑的容差区间有重叠。把 10.1 GiB 和各分档边界加入测试，要求两个入口返回一致结果 |
| 内存检查区分没有数据和已验证无重叠 | 缺少运行时内存表时输出未知。加入两段按字节分离但共用一个 16 KiB 页的样例，检查整页对齐后的占用 |
| 给一次性启动请求增加跨重启测试 | 首次清除失败且用户选择 Android，第二次读到旧请求。没有新确认时不应自动切换系统 |
| 分别标明日常切换、启动失败回退和完整卸载的前提 | 模拟菜单不可用、上一轮启动未确认、完整恢复会清数据三种情况，在执行前分别显示仍可用的选项与数据影响 |

## 6. 如果有人想接着研究

最有价值的是一台独立的国行 OPD2401 对照机，尤其是从未升级到 17 的 F.26，或同样升过 17 再官方回退的设备。欢迎用本仓库 Issues 补充已有记录，失败结果也有用。无需为此专门降级或解锁。

```text
型号 / 地区 / 内存档：
当前完整系统版本 / 安装后 OTA / 安全补丁：
此前最高版本 / 回退方式 / 是否曾解锁：
屏幕显示与停留时长 / 是否自动返回：
电脑系统 / 线材与端口 / USB VID:PID：
接口模式 / 解锁许可 / 返回后的锁状态（未读到填未知）：
若有适配结果，注明上游提交、电脑模拟或真机验证，以及恢复条件：
```

请删去序列号、账号、设备唯一标识和电脑用户名。无需上传整份日志、备份或分区镜像。

感谢 [breezeczz/UniXNU-caihong](https://github.com/breezeczz/UniXNU-caihong)、[xin1104/oneplus-pad-pro-macos](https://github.com/xin1104/oneplus-pad-pro-macos) 和 [OPPO 开源项目](https://github.com/oppo-source/android_kernel_modules_and_devicetree_oppo_sm8650)。[此前的同型号讨论](https://github.com/breezeczz/UniXNU-caihong/issues/4)中，我的留言只覆盖回退前的记录。这里补上回退后的对照和电脑实验。研究与整理过程中使用了 Codex 辅助。
