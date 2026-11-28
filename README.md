# RM 电控考核题 · 提交总仓库

> 2026 赛季 Helios 招新 · 电控组考核题
> 提交截止：2026-11-30 12:00

本仓库是提交总入口，三个任务分别放在独立子仓库里，通过 **git submodule** 关联。

## 克隆方式

```bash
git clone --recursive https://github.com/cloudsdff/rm-homework.git
```

已 clone 但没带 `--recursive`：

```bash
git submodule update --init --recursive
```

## 子仓库一览

| 目录 | 任务 | 内容 | 状态 |
|---|---|---|---|
| `f103_w1/` | 任务01 | STM32 分层框架（FreeRTOS + HAL + 抽象接口） | ✅ |
| `f407_port/` | 任务01 | 同一框架移植到 F407（换 MCU 只改 bsp 层） | ✅ |
| `gimbal/` | 任务02 | Yaw-Pitch 二轴云台（MPU6050 + 互补滤波 + 级联控制 + 蓝牙 + 上位机） | ✅ |
| `webots_pendulum/` | 任务03-A | Webots 一阶倒立摆（LQI vs 串级 PID + 参数摄动） | ✅ |

---

## 任务01：分层框架

**要求**：分层架构、外设抽象、FreeRTOS、可移植

| 分层 | 内容 |
|---|---|
| `app/` | 应用逻辑（不含任何 HAL 调用） |
| `modules/` | 与硬件无关的算法（姿态解算、控制器） |
| `bsp/` | 板级支持（UART / I2C / PWM 的具体实现） |
| `common/` | 日志、错误码、RTOS 钩子 |

**移植验证**：同一套 `app/` + `modules/` 直接跑在 F407 上，只替换 `bsp/`。

---

## 任务02：二轴云台

| 指标 | 要求 | 实测 |
|---|---|---|
| 静态抖动峰峰 | ≤2.0° | **0.5°** |
| 绝对指向误差 | ≤±5° | **≤2.0°** |
| 重复指向精度 | ±2° | **±0.12°** |
| 阶跃稳态误差 | ≤5% | 9%~38%（受回差 2.46° 限制） |

**技术要点**：
- 互补滤波（alpha 可在线调），上电自校准陀螺零偏
- 级联控制：角度环 P → 角速度环 PD，含抗积分饱和、死区、输出限幅
- 软件 I2C（bit-bang）：硬件 I2C 在舵机干扰下会锁死 BUSY，bit-bang 实测 98 Hz 不锁死
- 蓝牙指令 + 自写上位机（tkinter 实时波形 + 在线调参）

---

## 任务03-A：Webots 一阶倒立摆

| 指标 | LQI | 串级 PID |
|---|---|---|
| 阶跃稳态误差 | **16.7 mm** | 61.0 mm |
| 超调 | **22.0%** | 65.7% |
| 稳定时间（±5 cm） | **6.87 s** | >12 s |
| 参数摄动（±30% 质量、±20% 长度） | **全部稳定** | — |

**技术要点**：
- 拉格朗日建模 + 线性化，A/B 矩阵与文档一一对应
- LQI（LQR + 积分增广）解决纯 LQR 的稳态误差
- 参考滤波（τ=1.2 s）把超调从 52% 压到 22%
- 三组实验：阶跃 / 脉冲扰动 / 参数摄动

---

## 目录说明

```
rm-homework/
├── README.md                本文件
├── .gitmodules              submodule 定义
├── f103_w1/                 任务01 主框架
├── f407_port/               任务01 移植版
├── gimbal/                  任务02 云台
└── webots_pendulum/         任务03 Webots
```

每个子仓库里都有自己的 README、docs/、演示视频（在 Releases）。

---

## 演示视频

| 任务 | 链接 |
|---|---|
| 任务01 | https://github.com/cloudsdff/f103_w1/releases |
| 任务02（基础功能） | https://github.com/cloudsdff/gimbal/releases/download/v1.0/demo-task02.mp4 |
| 任务02（闭环自稳） | https://github.com/cloudsdff/gimbal/releases/download/v1.0/demo-closed-loop.mp4 |
