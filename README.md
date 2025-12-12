# FluxWave 🧤｜VR + 五指力反馈遥操作 / VR + Five-Finger Haptic Teleoperation

FluxWave 是 FluxBody 家庭模块化远程身体系统的 **“手与感觉”层**：用户在异地佩戴 VR 头显与五指遥操作手套，就能以低学习成本完成“上身”操作，在家中机器人身上做出 **抓取、递物、整理、开关柜门、拿药** 等细致动作，并获得基础触感/力反馈与状态回传。

FluxWave is the **hands-and-sensation layer** of FluxBody modular telepresence. By wearing a VR headset and a five-finger haptic glove, users can “inhabit” the home robot with **gamepad-like onboarding**, performing dexterous household tasks (grasping, handing over items, tidying, opening cabinets, fetching medicine) with **tactile feedback and closed-loop control**.

---

## 项目初衷 | Motivation

远程关系的痛点不在“看见”和“听见”，而在 **“做不到”**：  
视频通话能陪聊，但无法顺手收快递、拿药、整理桌面，也无法让“我为你做了什么”从语言变成动作。

FluxWave 的目标是把遥操作体验做成“像游戏机一样容易上手”：  
- **低延迟、可预期的控制手感**  
- **五指级别的可用灵巧度**  
- **基础触感/力反馈闭环**  
- 在通信异常时还能被系统安全接管（降级/急停）

The real limitation of remote relationships isn’t seeing/hearing—it’s **not being able to act**.  
Video calls can’t pick up a package, fetch meds, or tidy a room. FluxWave turns intent into action by making teleoperation feel **as approachable as a console controller**, with predictable latency, usable five-finger dexterity, and haptic closed-loop feedback—while remaining safe under network uncertainty.

---

## 核心能力 | Key Capabilities

- **五指位置跟踪 / Five-finger tracking**：手指姿态与关节角/位姿映射到机器人末端执行器（手/夹爪/灵巧手）。  
  Tracks finger poses and maps them to robot end-effectors (hand/gripper/dexterous hand).

- **触感/力反馈闭环 / Haptic closed-loop feedback**：提供基础触感提示与接触/碰撞/抓取状态回传，提升“真实在场感”。  
  Provides tactile cues and contact/grasp state feedback for stronger embodiment.

- **VR 视角融合 / VR view integration**：与市售 VR 头显联动，完成端到端遥操作 demo，并在家庭典型场景测试延迟与体验。  
  Integrates with off-the-shelf VR headsets for end-to-end demos and home-scenario latency testing.

- **可扩展输入层 / Extensible input layer**：面向不同手型、不同机器人手部模组（入门夹爪/灵巧手）保留可配置映射与校准路径。  
  Configurable mapping/calibration across glove sizes and robot hand modules.

---

## 近期进展 | Recent Progress

- 完成 **第一代五指灵巧遥操作手套**，实现位置与触感反馈闭环。  
  Built the first-gen five-finger teleop glove with position + haptic feedback closed loop.
- 结合市售 VR 头显实现 **端到端 demo**，并在典型家庭场景进行延迟与体验测试。  
  Achieved an end-to-end demo with commercial VR headsets and evaluated latency/UX in home scenarios.

---

## 后续计划 | Roadmap

### 1) 缩小体积与提升佩戴舒适度 / Smaller, lighter, more ergonomic
- 减重、优化绑带与手型适配，降低长时间佩戴疲劳  
  Reduce weight and improve fit to minimize fatigue.
- 结构更紧凑，便于家庭/办公室随身携带与快速穿戴  
  More compact for everyday carry and quick setup.

### 2) 提升跟踪精度与稳定性 / Better tracking accuracy & robustness
- 改进标定流程，降低个体差异带来的漂移与误差  
  Improve calibration to reduce drift across users.
- 提升遮挡、快速运动下的稳定性与重现性  
  More robust under occlusion and fast motions.

### 3) 强化触感表达与任务可用性 / Richer haptics & task readiness
- 从“提示型触感”逐步增强到可区分的接触事件（抓稳/滑移/碰撞边界等）  
  Move from simple cues to distinguishable contact events (stable grasp/slip/collision boundary).
- 针对家庭任务打磨：收快递、拿药、收拾桌面、开关柜门等  
  Task-focused tuning for packages, meds, tidying, cabinets.

### 4) 工程化与量产路径 / Manufacturability
- 连接器、线束与可维护性设计，提升可修复与可替换性  
  Better serviceability via connectors/harness design.
- 控制成本，为不同价位机器人手部模组提供可用体验  
  Cost control to match entry-to-pro glove/hand configs.

---

## 购买方式 | How to Get One

> 我们采用“社区优先 / 先内测再公开”的硬件发布模式（公告格式如下）。  
> We follow a community-first hardware release model (announcement-style below).

- **[2025.xx.xx]** FluxWave v0.x 内测版本开放，WeChat 用户群已开启！请扫描二维码加入：  
  **[2025.xx.xx]** FluxWave v0.x early access is live — WeChat group is now open! Scan the QR code to join:

  `![WeChat Group QR](./assets/wechat_group_qr.png)`

- **[2025.xx.xx]** 加入我们一起打造 FluxWave，推动家庭远程具身交互落地。我们正在招聘全职 / 校招 / 实习。  
  简历请发送至：**your-email@your-domain.com** 或扫描二维码添加 WeChat：  
  **[2025.xx.xx]** Join us to build FluxWave and shape the future of home telepresence embodiment. We’re hiring full-time / new grads / interns.  
  Send your resume to: **your-email@your-domain.com** or scan the QR code with WeChat.

  `![WeChat Hiring QR](./assets/wechat_hiring_qr.png)`

---

## 在 Flux 体系中的位置 | Where FluxWave Fits

- **FluxWave**：人类侧输入（五指）+ 触感反馈 + VR 沉浸交互  
  Human-side input (five fingers) + haptics + VR embodiment
- **FluxTide**：跨本体控制与遥操作会话编排  
  Cross-body control and teleop session orchestration
- **FluxTendril**：底层硬件通信与执行器接口  
  Low-level hardware communication and actuator I/O
- **FluxWeave**：模块自描述、拓扑发现、通信编排（为“可插拔机体”服务）  
  Module self-description, topology discovery, orchestration
- **FluxCurrent**：统一供电与母线（为“可升级硬件”服务）  
  Unified power + bus backbone

---

## 相关仓库 | Related Repos

- FluxWeave: https://github.com/DataFlux-Robot/FluxWeave  
- FluxTendril: https://github.com/DataFlux-Robot/FluxTendril  

---

## License
TBD
