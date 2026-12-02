## 王智超 · Zhichao Wang

**研究员 · 博士生导师** ｜ 建科环能科技有限公司专业总工、建筑环境与能源检测院副院长 ｜ 中国建筑科学研究院空调所副所长  
全国暖通空调及净化设备标准化技术委员会（SAC/TC143）委员 · ISO/TC146/SC6 国内技术对口单位负责人

[![Portal](https://img.shields.io/badge/OpenThermoLab-openthermolab.org-0284c7?style=flat-square)](https://openthermolab.org)
[![Gitee](https://img.shields.io/badge/Gitee_国内下载主页-bigtaurus-0d9488?style=flat-square)](https://gitee.com/bigtaurus)
[![Google Scholar](https://img.shields.io/badge/Google_Scholar-2390%2B_Citations-334155?style=flat-square)](https://scholar.google.com/citations?user=JRnEXg0AAAAJ)
[![ORCID](https://img.shields.io/badge/ORCID-0000--0001--6662--835X-475569?style=flat-square)](https://orcid.org/0000-0001-6662-835X)

长期从事建筑通风与室内环境、空气源热泵及暖通空调设备的性能检测、系统仿真与标准化研究。主持或参与起草 GB/T 14295《空气过滤器》、GB/T 14294《组合式空调机组》、JGJ/T 440《住宅新风系统技术标准》等 30 余项标准；著有《空气源热泵——北方清洁供热的绿色革命》（2026）及《会呼吸的好房子——住宅通风设计与评价》。

---

### 一、 核心开源工程软件 / Core Open-Source Engineering Suite

> 🌟 **旗舰主推 · [OpenResiVent](https://github.com/wangzhichao-jpg/OpenResiVent)** — **住宅健康通风与全屋压差校核软件（Apache-2.0）**  
> 配套行业标准 **JGJ/T 440《住宅新风系统技术标准》** 与专著 **《会呼吸的好房子》**。支持全屋新风量双判据核算、高气密住宅厨卫排风户内负压与补风口反求、33 层公共烟道串味评估及卧室倍频程声学校核。  
> 👉 **[独立项目站与在线试算 (vent.openthermolab.org)](https://vent.openthermolab.org)** · **[Gitee 国内高速下载](https://gitee.com/bigtaurus/OpenResiVent/releases)** · **[GitHub Releases](https://github.com/wangzhichao-jpg/OpenResiVent/releases)**

| 项目 Project | 工程定位与核心功能 Overview | 独立网站与下载入口 Links |
| :--- | :--- | :--- |
| **[fintube-hx](https://github.com/wangzhichao-jpg/fintube-hx)** | **翅片管换热器热工水力计算核（MIT）** — 覆盖冷水表冷器、直膨蒸发器与冷凝器（基于 CoolProp），支持湿工况析湿与目标流量反求<br>*Thermal-hydraulic simulation core for water coils, DX evaporators & condensers* | [fintube.openthermolab.org](https://fintube.openthermolab.org) · [Gitee](https://gitee.com/bigtaurus/fintube-hx) · [视频](https://www.bilibili.com/video/BV1Y1JC6FEs9/) |
| **[OpenHydroNet](https://github.com/wangzhichao-jpg/OpenHydroNet)** | **供热与空调水系统水力平衡工作台（Apache-2.0）** — 离线可视化管网拓扑建模、亚秒级环网稳态求解、水力失调诊断与平衡阀选型<br>*Offline visual workbench for district-heating & HVAC hydronic network balancing* | [hydronet.openthermolab.org](https://hydronet.openthermolab.org) · [Gitee](https://gitee.com/bigtaurus/OpenHydroNet) · [GitHub 下载](https://github.com/wangzhichao-jpg/OpenHydroNet/releases) · [视频](https://www.bilibili.com/video/BV1cnxy6ZEvQ/) |
| **[opencompressor-twin](https://github.com/wangzhichao-jpg/opencompressor-twin)** | **容积式压缩机半物理标定与预测（MIT）** — 滚动转子与涡旋压缩机内建压比建模、标定有效域预警、AHRI 十系数基线对比<br>*Semi-physical calibration & domain-aware prediction for rotary and scroll compressors* | [compressor.openthermolab.org](https://compressor.openthermolab.org) · [Gitee](https://gitee.com/bigtaurus/opencompressor-twin) · [视频](https://www.bilibili.com/video/BV12Xnw6TEY2/) |

### 二、 专项试验与计量统计开源工具 / Specialist Lab Utilities

- **[openpt](https://github.com/wangzhichao-jpg/openpt)**（[独立站 openpt.openthermolab.org](https://openpt.openthermolab.org) · [Gitee 免安装版下载](https://gitee.com/bigtaurus/openpt/releases/latest) · [视频合集](https://www.bilibili.com/video/BV1vPyizHE3K/)）：能力验证样品均匀性（F检验 / $S_s \le 0.3\sigma_{pt}$ 双判据）、稳定性与 ISO 13528 稳健算法 A 小工具（Apache-2.0 永久免费）。
- **[OpenEnclosure-Thermal](https://github.com/wangzhichao-jpg/OpenEnclosure-Thermal)**（[独立站 enclosure.openthermolab.org](https://enclosure.openthermolab.org) · [Gitee](https://gitee.com/bigtaurus/OpenEnclosure-Thermal) · [PyPI](https://pypi.org/project/openenclosure-thermal/)）：成套电气柜与箱变温升试验曲线拟合（$\Delta\theta_\infty, \tau$）与高原强迫通风核算工具（MIT）。

### 三、 装备正向研发与学术专著独立专题站 / Research & Forward-Design Showcase ([openthermolab.org](https://openthermolab.org))

- **闭式冷却塔三流体传热传质正向设计平台（CTB-280）**：[cct.openthermolab.org](https://cct.openthermolab.org)
- **低噪声四极直联两级轴流风机气动重构与 CFD（AF-D900）**：[fan.openthermolab.org](https://fan.openthermolab.org)
- **粮衡（LiangHeng）高大平房仓低温储粮全年热湿耦合模拟（研究专题站）**：[granary.openthermolab.org](https://granary.openthermolab.org)
- **毫开尔文级（±5 mK）超精密恒温测温标尺与频谱溯源（PEC-21C）**：[mk.openthermolab.org](https://mk.openthermolab.org)
- **极寒气候（−40℃）空气源热泵曲率模型与 103 户实证专著（CAPM）**：[heatpump.openthermolab.org](https://heatpump.openthermolab.org)

---

<sub>**说明**：各软件适用范围与验证边界详见各独立子站与仓库说明，模型计算结果仅供工程设计与技术分析参考，不构成法定检验结论。微信公众号技术专栏：**《老师傅的测试笔记》** ｜ 科研与工程合作联系：<a href="mailto:wangzhichao@chinaibee.com">wangzhichao@chinaibee.com</a></sub>
