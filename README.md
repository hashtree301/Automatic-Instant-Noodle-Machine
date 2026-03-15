# 自动泡面机 (Automatic Instant Noodle Machine)

[English](#english) | [中文](#chinese)

---

<a name="english"></a>
## English Version

### 🍜 Introduction
The **Automatic Instant Noodle Machine** is a low-cost, high-efficiency, smart self-service terminal designed for shopping malls, office buildings, and transit hubs. It automates the entire process from storage and automated lid-opening to precise hot water brewing and delivery, providing a "24h Smart Canteen" in just 1 square meter.

### 🌟 Project Highlights
- **Cost-Efficiency**: Built with standardized industrial components, reducing the initial prototype cost to approximately **¥3,600 - ¥4,500**.
- **Innovative Mechanism**: Replaces expensive robotic arms with a simplified "Vacuum Suction + Z-axis Lift" mechanism, reducing complexity and maintenance.
- **High-Speed Heating**: Utilizes 2200W thick-film instant heating technology (3s to hot water), ensuring energy efficiency and food hygiene.
- **Smart Ecosystem**: Fully integrated with WeChat Mini-programs for one-click payment, couponing, and real-time operational monitoring.
- **Compact Footprint**: Optimized for standard vending machine dimensions (~1m²), maximizing revenue per square meter.

### 🏗️ System Architecture
The machine is divided into five core modular systems:
1.  **Storage & Dispensing**: Spiral spring cargo lanes (standard vending parts) for high-density storage (80-120 bowls).
2.  **Lid-Opening & Motion**: High-precision Z-axis motor module paired with a vacuum suction head for reliable lid tearing.
3.  **Water & Thermal**: RO reverse osmosis filtration combined with a thick-film instant heating module (instant boil).
4.  **Control & Interaction**: Android industrial motherboard (RK3288) with a 9-inch LCD for advertisement and user interaction.
5.  **Hygiene & Safety**: Timed UV-C sterilization and activated carbon air filtration to ensure a clean, odorless environment.

### 💰 BOM & Cost Analysis (V1.0 Prototype)
| Module | Key Components | Est. Cost (RMB) |
| --- | --- | --- |
| **Structure** | Standard Cabinet + Spiral Lanes + Motors | 1,500 - 2,500 |
| **Motion** | Z-axis Rail + Vacuum Pump/Suction | 400 - 600 |
| **Water** | RO Filter + Thick-film Heater + Pump | 400 - 600 |
| **Electronics**| RK3288 Board + 9" LCD + 4G Module | 600 - 800 |
| **Auxiliary** | UV Lamp + Exhaust + Fork Box | 150 - 200 |
| **Total** | | **¥3,050 - ¥4,700** |

---

<a name="chinese"></a>
## 中文版

### 🍜 项目简介
**自动泡面机**是一款面向商场、办公楼、枢纽站等场景设计的低成本、高效智能自助终端。它实现了从储料、自动化开盖到精准出水冲泡的全流程自动化，在仅 1 平米的占地空间内打造了一个“24小时深夜食堂”。

### 🌟 项目优势
- **极致成本落地**：采用工业标准化通用件，单台原型机成本控制在 **¥3,600 - ¥4,500** 之间。
- **创新机械结构**：摒弃昂贵的机械臂，采用“真空吸盘 + Z轴升降”的相对运动方案，极大地降低了结构复杂度和维护难度。
- **秒级即热系统**：采用 2200W 厚膜即热技术（3秒出热水），水电分离，节能且避免细菌滋生，符合食品安全标准。
- **智能化生态**：原生适配微信小程序，支持扫码支付、发券促销、远程运营监控（补货、故障自检）。
- **紧凑型设计**：基于标准自动售货机尺寸优化，坪效比远超传统便利店。

### 🏗️ 系统架构
机器分为五个核心模块：
1.  **仓储取料**：采用标准螺旋弹簧货道，支持 80-120 碗大容量存储，兼容市面主流碗面。
2.  **开盖运动**：高精度 Z 轴丝杠模组配合微型真空吸盘，实现无损、无纸屑开盖。
3.  **水路加热**：三级过滤（RO反渗透）适配厚膜即热模块，保证每一碗面都使用纯净沸水。
4.  **控制交互**：RK3288 安卓工业主板驱动 9 寸 LCD 屏，支持广告投放与指令处理。
5.  **卫生防护**：内置 UV-C 定时杀菌灯与活性炭除味系统，确保机内无异味。

### 💰 BOM 造价与成本分析 (V1.0 原型机)
| 模块 | 主要零件 | 预估成本 (RMB) |
| --- | --- | --- |
| **结构壳体** | 二手/定制机身 + 弹簧货道 + 电机 | 1,500 - 2,500 |
| **开盖运动** | Z轴模组 + 真空泵吸盘 | 400 - 600 |
| **水路系统** | RO滤芯 + 厚膜加热器 + 水泵 | 400 - 600 |
| **电控交互** | 安卓主板 + 9寸屏幕 + 4G模块 | 600 - 800 |
| **辅助模块** | 杀菌灯 + 活性炭排风 + 叉子盒 | 150 - 200 |
| **合计** | | **¥3,050 - ¥4,700** |

---

## 🎨 Design Artifacts / 设计素材
Included in the repository (check the `/assets` or root folder):
- `结构设计.png` (Structural Design)
- `渲染图.png` (Product Rendering)
- `工业设计.png` (Industrial Design Sketch)

## 🚀 Future Roadmap / 未来规划
- **V2.0**: 自动投放调料包功能。
- **V2.1**: 智能配菜模块（如自动加蛋、加火腿肠）。
- **AI**: 基于用户口味偏好的 AI 智能推荐引擎。

---
**License**: MIT
