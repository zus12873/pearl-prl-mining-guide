<!--
title: a100 lab host — ThinkSystem ST650 V2 hardware, cooling, power
description: Field inventory of aiserver (SSH alias a100, formerly chenxi) — chassis, dual Xeon 8375C, 256 GB DDR4, 4× A100-SXM4-40GB, chassis fans, dual 1800 W PSUs, and a dated IPMI/nvidia-smi snapshot.
language: [en, zh]
updated: 2026-10-22
tags: [a100, aiserver, thinksystem, st650-v2, ipmi, cooling, psu]
verified: SSH a100 / dmidecode + ipmitool + nvidia-smi / 2026-10-22 ~11:40 UTC
-->

# 04 · a100 lab host hardware / 实验室主机硬件

> Snapshot **2026-10-22 ~11:40 UTC**, collected on `aiserver` via SSH alias `a100` (`dmidecode`, `ipmitool`, `nvidia-smi`, `lscpu`, `lsblk`). Chassis DMI Power Supply State and Thermal State were both **Safe**. The SSH name was `chenxi` until 2026-10-22.
> 快照 **2026-10-22 ~11:40 UTC**，在 `aiserver` 上通过 SSH 别名 `a100` 采集（`dmidecode`、`ipmitool`、`nvidia-smi`、`lscpu`、`lsblk`）。机箱 DMI 电源状态和热状态都是 **Safe**。SSH 称呼在 2026-10-22 前是 `chenxi`。
>
> Identity (SKU, DIMM map, PSU FRU) is stable. Temperatures, fan RPM, and watts are a live sample and will move with load.
> 机型 / 内存槽位 / 电源 FRU 是稳定身份。温度、风扇转速、瓦数是当时负载下的现场样本，会随任务变化。

This host is a **shared lab GPU node**, separate from the WSL RTX 5080 mining PC in [02](02-deployment-runbook.md). Do not treat the A100 power-limit or fan figures as the 5080 rig.
这台是**实验室共享 GPU 节点**，和 [02](02-deployment-runbook.md) 里的 WSL RTX 5080 矿机不是同一台。不要把 A100 的功耗墙或风扇数据套到 5080 上。

---

## 1. Chassis / 机箱

| Item / 项 | Value / 值 |
|---|---|
| Call name / 称呼 | SSH `a100`（旧别名 `chenxi` 仍可用） |
| OS hostname | `aiserver`（未改） |
| Product / 产品 | Lenovo ThinkSystem ST650 V2 |
| Form / 形态 | Tower / 塔式（可上架，约 4U） |
| SKU | `7Z74CTO1WW` |
| Serial / 序列号 | `J304HHEH` |
| Board / 主板 | Lenovo `7Z74CTO1WW`，FRU `SB27B08784`，序列 `L6HF21E0086` |
| BIOS | `U8E132E-3.20`（2025-04-30），BIOS rev 3.20 |
| BMC | Lenovo XCC，IPMI 2.0，fw 5.10，管理口 `172.16.232.10` |
| Hostname / OS | `aiserver` / Ubuntu 24.04.3 LTS x86_64 |
| Power cords / 电源线 | 2 |

Onboard devices reported by DMI: ServerEngines Pilot 4 (XCC video), Broadcom 57416 ×2 (Ethernet).
DMI 上报的板载设备：ServerEngines Pilot 4（XCC 视频）、Broadcom 57416 ×2（网卡）。

---

## 2. Compute, memory, GPU / 计算、内存、显卡

| Part / 部件 | Spec / 规格 | Notes / 备注 |
|---|---|---|
| CPU | 2× Intel Xeon Platinum 8375C @ 2.90 GHz（Ice Lake-SP） | DMI Core Count 32 / Core Enabled **28** per socket. OS: 2 sockets × 28 cores × 2 threads = **112** CPUs, 4 NUMA nodes. Turbo max 3.50 GHz |
| CPU TDP | RAPL long-term **300 W** / short-term **360 W** per package | Two packages → 600 W CPU budget |
| RAM | 8× 32 GB = **256 GB** DDR4-3200 ECC RDIMM | Micron, 1.2 V, rank 2. 8 of 32 slots populated |
| GPU | 4× NVIDIA A100-SXM4-40GB | Driver **570.195.03**, CUDA **12.8**. Persistence on, MIG off, ECC on (0/0 errors that day) |
| GPU interconnect / 互连 | GPU0–1 **NV12**; GPU2–3 **NV12** | Cross-pair is SYS (UPI / other NUMA) |
| GPU power wall / 功耗墙 | Default TDP 400 W; **enforced 250 W** | Adjustable 100–400 W |
| NIC | Broadcom BCM57416 dual-media 10G | `eno16np0` 10 Gb/s `172.16.233.100`; `eno17np1` 1 Gb/s `172.16.253.101` (default route) |
| Disk / 盘 | No local SAS/NVMe (SAS backplanes Absent) | OS is iSCSI 500 GB `Virtual HD` from `172.16.233.240:3260` |

### 2.1 DIMM map / 内存槽位

All populated modules are 32 GB DDR4-3200 ECC, Micron `36ASF4G72PZ-3G2J3`, except DIMM 23 (`36ASF4G72PZ-3G2E7`).
已安装条均为 32 GB DDR4-3200 ECC，美光 `36ASF4G72PZ-3G2J3`，DIMM 23 除外（`36ASF4G72PZ-3G2E7`）。

| CPU | Slots / 槽位 |
|---|---|
| CPU 1 | DIMM 3, 7, 10, 14 |
| CPU 2 | DIMM 19, 23, 26, 30 |

`/proc/meminfo` MemTotal ≈ 251.5 GiB (256 GB minus reserved). Swap `/swap.img` 8 GB.
`/proc/meminfo` 的 MemTotal 约 251.5 GiB（256 GB 减去保留）。Swap 为 `/swap.img` 8 GB。

### 2.2 GPU PCI and topology / GPU 总线与拓扑

| Index | PCI | VRAM | NUMA affinity |
|---|---|---|---|
| 0 | `0000:31:00.0` | 40960 MiB | node 0 (`0-13,56-69`) |
| 1 | `0000:4B:00.0` | 40960 MiB | node 1 (`14-27,70-83`) |
| 2 | `0000:98:00.0` | 40960 MiB | node 2 (`28-42,84-98`) |
| 3 | `0000:CA:00.0` | 40960 MiB | node 3 (`43-55,99-111`) |

`nvidia-smi topo -m`: GPU0↔GPU1 **NV12**, GPU2↔GPU3 **NV12**, other pairs **SYS**.
`nvidia-smi topo -m`：GPU0↔GPU1 为 **NV12**，GPU2↔GPU3 为 **NV12**，其余为 **SYS**。

SXM4 modules have **no onboard fan** (`fan.speed` = `[N/A]`). Cooling is chassis airflow only.
SXM4 模组**没有独立风扇**（`fan.speed` = `[N/A]`），只靠机箱风道。

Thermal trip points (all four cards, that day):
四张卡当天的温度跳变点：

| Limit / 限值 | °C |
|---|---|
| Max operating / 最高工作温度 | 85 |
| Slowdown / 降频 | 89 |
| Shutdown / 关机 | 92 |

### 2.3 Storage layout / 存储布局

| Device | Size | Role |
|---|---|---|
| `sda` | 500 G | iSCSI `MSFT Virtual HD`, HCTL `14:0:0:0` |
| `sda1` | 1 G vfat | `/boot/efi` |
| `sda2` | 150 G ext4 | `/` (~148 G usable) |
| `sda3` | 348.9 G ext4 | `/tempdisk` (~343 G usable) |

On the snapshot `/` was ~92% full and `/tempdisk` ~94% full. Large data belongs on `/tempdisk`; do not pile models on `/`.
快照时 `/` 约 92% 满，`/tempdisk` 约 94% 满。大文件放 `/tempdisk`，不要往 `/` 堆模型。

---

## 3. Cooling / 散热

XCC exposes **4 dual-rotor** system fans (1A/1B … 4A/4B). There is no GPU-side PWM. Ambient inlet that day was **22°C** (warn / crit 43 / 47 / 50°C).
XCC 暴露 **4 组双转子**系统风扇（1A/1B … 4A/4B）。没有 GPU 侧 PWM。当天进风 **22°C**（告警 / 严重 43 / 47 / 50°C）。

| Sensor / 测点 | Reading / 读数 | Threshold / 阈值 |
|---|---|---|
| Ambient / 环境 | **22°C** | 43 / 47 / 50°C |
| CPU 1 package | **84–85°C** | coretemp high 86°C, crit 96°C |
| CPU 2 package | **76–78°C** | same high / crit |
| GPU 0 | **83–85°C** (HBM ~79–84°C) | max operating **85°C** |
| GPU 1 | **81–82°C** (HBM ~74–75°C) | max operating 85°C |
| GPU 2 / 3 | **38°C / 41°C** | idle util 0% that sample |
| PCH | 25°C | OK |
| NIC `bnxt_en` | 60°C | OK |
| Fan 1A / 1B | 5040 / 4464–4500 RPM | stall ~288 RPM |
| Fan 2A / 2B | 5544 / 4896 RPM | |
| Fan 3A / 3B | 5544 / 4896 RPM | |
| Fan 4A / 4B | 5040 / 4464 RPM | |
| Airflow / 风量 | **152–154 CFM** | |
| Fan power / 风扇功耗 | **30 W** | Fan Mismatch none |

CPU1 was against the 86°C high line. GPU0 was on the **85°C max operating** limit. Fans were in the mid range (~4.5–5.5 kRPM), not pegged.
CPU1 贴着 86°C high。GPU0 顶在 **85°C 最高工作温度**。风扇在中段（约 4.5–5.5 kRPM），没有拉满。

If GPU 2 and 3 also go to 100% util, expect higher CFM and hotter CPU/GPU readings. The 250 W GPU cap still leaves thermal headroom smaller than electrical headroom.
若 GPU 2/3 也拉到 100% 利用率，风量和 CPU/GPU 温度还会再升。250 W 功耗墙下，**热余量小于电余量**。

---

## 4. Power supply / 供电

| Item / 项 | Value / 值 |
|---|---|
| PSU | 2× Lenovo/ARTE **1800 W** 80 PLUS Platinum, hot-swap |
| FRU / 备件 | `SP57A80790`（联想 `02JJ992`），fw 6.51 |
| Serials / 序列 | PSU1 `P2ZS16J0644`；PSU2 `P2ZS1460271` |
| Input / 输入 | Auto-switch. Lenovo 1800 W Platinum is **200–240 VAC** for full 1800 W (240 VDC also listed for mainland China) |
| Redundancy / 冗余 | Both Present/OK, hot-replaceable, **N+N**. PSU Mismatch none |
| PDB | Lenovo `STA7A33787`，序列 `L1HF17H011A` |
| Rails / 主板电压 | 3.3 V = 3.48 V；5 V = 4.99 V；12 V = **11.66 V** (low warn ~10.62 V) |
| CMOS battery | 3.09 V |

Two 1800 W units in N+N means **one** 1800 W PSU must cover the whole box if the other drops. That is why the A100s are capped at **250 W** (4×250 + 2×300 CPU + board/fans ≈ 1800 W), rather than the 400 W nameplate TDP (4×400 would blow the single-PSU budget).
两路 1800 W 做 N+N 时，掉一路必须由**单路 1800 W** 扛整机。所以 A100 被限在 **250 W**（4×250 + 两路 CPU 300 + 板卡风扇 ≈ 1800 W），而不是铭牌 400 W TDP（四卡 400 W 会顶穿单路预算）。

### 4.1 Live watts that day / 当天功耗

DCMI sampling period 1 s, state activated.
DCMI 采样周期 1 s，读数有效。

| Sensor / 测点 | Watts |
|---|---|
| Sys Power (instant) | **~1269–1280** (min 1244, max 1289) |
| CPU Power | **530** |
| Mem Power | **20** |
| GPU sum (nvidia-smi, jittery) | **~470** |
| Sys Fan Pwr | **30** |
| PSU1 AC in / DC out | ~610–630 / ~580–590 |
| PSU2 AC in / DC out | ~645–660 / ~605–615 |
| Conversion / 转换效率 | DC ~1200 / AC ~1285 ≈ **93%** |

Headroom vs one 1800 W PSU: about **520 W**. N+N still holds at this load.
相对单路 1800 W 大约还有 **520 W** 余量。这个负载下 N+N 仍然成立。

ACPI `power_meter-acpi-0` agreed: **1.26 kW**.
ACPI `power_meter-acpi-0` 同步读到 **1.26 kW**。

### 4.2 GPU load that explains the heat / 对应散热的 GPU 负载

Process names change. This table is only the 11:40 UTC sample, so you can match watts to thermals.
进程会变。下表只是 11:40 UTC 那一刀，用来把瓦数和温度对上。

| GPU | Power / cap | Temp | Util | Memory | Then running / 当时进程 |
|---|---|---|---|---|---|
| 0 | ~136–185 W / 250 W | 83–85°C | 100% | ~29886 MiB | 4× `…/h2225/bin/python3` |
| 1 | ~178–183 W / 250 W | 81–82°C | 100% | ~2460 MiB | `./peakminer` |
| 2 | ~46–52 W / 250 W | 38°C | 0% | ~37785 MiB | `VLLM::Worker_TP0` |
| 3 | ~52–57 W / 250 W | 41°C | 0% | ~37785 MiB | `VLLM::Worker_TP1` |

---

## 5. How to re-read / 怎么复测

```bash
ssh a100 'hostname; date -u; uptime'
ssh a100 'sudo dmidecode -t system -t processor -t 39 | less'
ssh a100 'sudo ipmitool sdr elist | egrep -i "Sys Power|CPU Power|Mem Power|PSU. AC|PSU. DC|Ambient|Fan |Air Flow|CPU . Temp|12V"'
ssh a100 'sudo ipmitool dcmi power reading'
ssh a100 'nvidia-smi --query-gpu=index,name,power.draw,power.limit,temperature.gpu,utilization.gpu,memory.used --format=csv'
ssh a100 'sensors'
```

`nvidia-smi` is world-readable on this host (`/dev/nvidia*` 0666). IPMI and `dmidecode` need sudo; `trainer2` has passwordless sudo.
这台机器上 `nvidia-smi` 任意登录都能跑（`/dev/nvidia*` 为 0666）。IPMI 和 `dmidecode` 需要 sudo；`trainer2` 有免密 sudo。

---

## 6. Takeaway / 结论

- **Power is OK.** ~1280 W into dual 1800 W Platinum N+N; one PSU can still carry this snapshot.
  **供电有余量。** 约 1280 W，双路 1800 W Platinum N+N；这一刀负载单路也能扛。
- **Cooling is the short board.** Inlet 22°C, yet GPU0 sits on the 85°C operating limit and CPU1 sits on the 86°C high line while only two of four GPUs are at 100% util.
  **散热是短板。** 进风只有 22°C，但只有两张卡 100% 时 GPU0 已顶 85°C 工作上限、CPU1 已贴 86°C high。
- **Do not raise the GPU cap toward 400 W** without revisiting both the 1800 W single-PSU budget and chassis airflow.
  **不要把 GPU 功耗墙往 400 W 抬**，除非重新算过单路 1800 W 预算和机箱风道。
