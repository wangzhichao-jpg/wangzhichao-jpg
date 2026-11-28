### 王智超 Zhichao Wang

研究员、博士生导师。现任建科环能科技有限公司专业总工、建筑环境与能源检测院副院长，兼任中国建筑科学研究院空气调节研究所副所长；全国暖通空调及净化设备标准化技术委员会（SAC/TC143）委员，ISO/TC146/SC6 国内技术对口单位负责人。

长期从事暖通空调、热泵与工业热工设备的检测评价、实验室能力建设及标准化工作；主持或参与起草 GB/T 14295《空气过滤器》、GB/T 14294《组合式空调机组》、GB/T 14296《空气冷却器与空气加热器》、JJF 1939《热式风速仪校准规范》等 30 余项标准与规范。著有《空气源热泵——北方清洁供热的绿色革命》（中国建筑工业出版社，2026）。

🌐 **在线试算与工具门户 / Live Calculators & Portal**：**[openthermolab.org](https://openthermolab.org)**  
📚 [ORCID 0000-0001-6662-835X](https://orcid.org/0000-0001-6662-835X) · [Google Scholar](https://scholar.google.com/citations?user=JRnEXg0AAAAJ) · [Gitee 镜像主页 (bigtaurus)](https://gitee.com/bigtaurus) · 研发合作与检测咨询 / Cooperation: [wangzhichao@chinaibee.com](mailto:wangzhichao@chinaibee.com)

---

#### 开源工程与实验室工具矩阵 / Open-Source Engineering & Laboratory Toolkits

##### 1. 计量校准与实验室统计评价 / Metrology, Calibration & Lab Statistics
| 项目 Project | 核心能力 Scope | 入口 Links |
|---|---|---|
| **openpt** | 能力验证样品均匀性（F检验与 $S_s \le 0.3\sigma$ 双判据）、稳定性自由度核查、稳健算法 A 定值与 $z/z'$ 评价（Apache-2.0，提供 Windows 离线免安装版）<br>Proficiency testing homogeneity, stability & robust assigned-value toolkit (ISO 13528 / GB/T 28043 / CNAS-GL003) | [在线核查](https://openthermolab.org/#calc-openpt) · [GitHub](https://github.com/wangzhichao-jpg/openpt) · [Gitee 免安装版](https://gitee.com/bigtaurus/openpt/releases/latest) · [B站合集](https://www.bilibili.com/video/BV1vPyizHE3K/) · [YouTube](https://youtube.com/shorts/oF8_y89ukRg) |

##### 2. 热处理、温场均匀性与柜体热管理 / Thermal Uniformity & Enclosure Cooling
| 项目 Project | 核心能力 Scope | 入口 Links |
|---|---|---|
| **OpenEnclosure-Thermal** | 开关柜、箱变温升试验曲线参数辨识（$\Delta\theta_\infty, \tau$）与百叶/滤网/风机通风散热计算<br>Temperature-rise test analysis & ventilation design for switchgear and prefabricated substations | [在线试算](https://openthermolab.org/#calc-enclosure) · [GitHub](https://github.com/wangzhichao-jpg/OpenEnclosure-Thermal) · [Gitee](https://gitee.com/bigtaurus/OpenEnclosure-Thermal) · [PyPI](https://pypi.org/project/openenclosure-thermal/) |

##### 3. 制冷空调部件、建筑通风与流体管网仿真 / HVAC&R Components, Ventilation & Hydronic Networks
| 项目 Project | 核心能力 Scope | 入口 Links |
|---|---|---|
| **fintube-hx** | 翅片管换热器（水盘管、蒸发器、冷凝器）热工水力正向校核与有界流量反求计算核心（基于 CoolProp）<br>Fin-tube heat-exchanger thermal-hydraulic simulation core | [在线试算](https://openthermolab.org/#calc-fintube) · [GitHub](https://github.com/wangzhichao-jpg/fintube-hx) · [Gitee](https://gitee.com/bigtaurus/fintube-hx) · [B站](https://www.bilibili.com/video/BV1Y1JC6FEs9/) · [YouTube](https://youtu.be/anapOEsmAU0) |
| **opencompressor-twin** | 滚动转子与涡旋压缩机性能标定、外推预测、十系数基线对比与下一测点推荐<br>Calibration, prediction & test planning for rolling-piston and scroll compressors | [GitHub](https://github.com/wangzhichao-jpg/opencompressor-twin) · [Gitee](https://gitee.com/bigtaurus/opencompressor-twin) · [B站](https://www.bilibili.com/video/BV12Xnw6TEY2/) · [YouTube](https://youtu.be/IrX2Fq-NGEU) |
| **OpenHydroNet** | 供热与空调冷热水系统可视化建模、亚秒级稳态水力求解与平衡调节桌面工作台<br>Offline desktop workbench for steady-state hydronic network simulation & balancing | [GitHub](https://github.com/wangzhichao-jpg/OpenHydroNet) · [Gitee 免安装版](https://gitee.com/bigtaurus/OpenHydroNet/releases) · [B站](https://www.bilibili.com/video/BV1cnxy6ZEvQ/) · [YouTube](https://youtu.be/MAnBSn9L4e4) |
| **OpenResiVent** | 住宅通风计算与校核：新风量核算、户内门窗压差分析、厨卫排风补风校核与风管声学评估<br>Residential ventilation, indoor pressure differential & make-up air verification software | [GitHub](https://github.com/wangzhichao-jpg/OpenResiVent) · [Gitee 免安装版](https://gitee.com/bigtaurus/OpenResiVent/releases) |

> **说明 / Disclaimer**：各仓库验证边界与适用条件详见各自文档；输出仅供工程分析与实验室技术核查参考，不构成法定检验检测或校准结论。版权与开源许可见各仓库 `LICENSE`。欢迎在 Issues 中交流共性工程问题或反馈公开测试算例。

---

**Zhichao Wang** — Professor-level Senior Researcher and doctoral supervisor. Chief Engineer at Jianke Environment and Energy Technology Co., Ltd.; Deputy Director, Institute of Air Conditioning, China Academy of Building Research (CABR); member of SAC/TC143. Focuses on HVAC&R equipment testing, laboratory metrology, thermal-fluid modeling, and national/international standardization. Interactive web calculators are hosted at **[openthermolab.org](https://openthermolab.org)**.
