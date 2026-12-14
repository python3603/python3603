![碳基12 · 海洋遥感 · 雷达气象 · 海洋声学 —— 超强台风 Champi 的 MODIS/Aqua 真彩色影像](assets/banner-champi-20261021.jpg)

<p align="center"><sub>Supertyphoon Champi · 2026-10-21 · MODIS/Aqua True Color · NASA GIBS</sub></p>

<div align="center">

# 碳基12

**脚踏实地，仰望星空**

*Rooted on Earth, reaching for the stars.*

<sub>物理反演 · 遥感与雷达气象 · 科研软件工程　｜　Physical Inversion · Remote Sensing &amp; Radar Meteorology · Scientific Software</sub>

<br/><br/>

[![Bilibili](https://img.shields.io/badge/Bilibili-%E7%A2%B3%E5%9F%BA12-FB7299?style=for-the-badge&logo=bilibili&logoColor=white)](https://space.bilibili.com/1904371048)
[![Team](https://img.shields.io/badge/%E7%B2%A4%E6%B0%94%E7%88%B1%E8%BF%BD%E9%A3%8E%E5%B0%8F%E9%98%9F-yueqiai.pages.dev-1B7A8F?style=for-the-badge&logo=cloudflare&logoColor=white)](https://yueqiai.pages.dev/)

![Remote Sensing](https://img.shields.io/badge/%E6%B5%B7%E6%B4%8B%E9%81%A5%E6%84%9F-0B4F6C?style=for-the-badge)
![Radar Meteorology](https://img.shields.io/badge/%E9%9B%B7%E8%BE%BE%E6%B0%94%E8%B1%A1-1B7A8F?style=for-the-badge)
![Ocean Acoustics](https://img.shields.io/badge/%E6%B5%B7%E6%B4%8B%E5%A3%B0%E5%AD%A6-14746F?style=for-the-badge)
![Planetary Science](https://img.shields.io/badge/%E8%A1%8C%E6%98%9F%E7%A7%91%E5%AD%A6-0A1A2E?style=for-the-badge)

</div>

<p align="center">
  <a href="#about">关于 About</a> ·
  <a href="#research">研究 Research</a> ·
  <a href="#now">此刻 Now</a> ·
  <a href="#projects">开源与工程 Projects</a> ·
  <a href="#orgs">组织 Orgs</a> ·
  <a href="#toolbox">工具箱 Toolbox</a>
</p>

---

<p align="center">
  <em>“地球是人类的摇篮，但人类不可能永远生活在摇篮里。”</em><br/>
  <em>"The Earth is the cradle of humanity, but mankind cannot stay in the cradle forever."</em><br/>
  <sub>—— 康斯坦丁·齐奥尔科夫斯基 · Konstantin Tsiolkovsky</sub>
</p>

---

<a id="about"></a>

## 关于 / About

海洋技术方向在读，关注**海洋与大气观测中的物理反演与数据工程**。当前研究涵盖星载单光子激光雷达海面波高反演、民航机场扫描式相干多普勒测风激光雷达数据处理与低空风场短临预报，以及浅海环境噪声无源地声参数反演，并对行星大气与地球系统科学保持长期兴趣。

长期关注灾害性天气与雷达实况，与同伴共同维护华南追风团队 **Supercell Hunter**。科研之外，热衷于把观测处理流水线、气象可视化面板与日常效率工具做成可复现、可维护的开源软件，欢迎就地球科学数据工程、物理反演及开源工具开发交流与合作。

Undergraduate researcher in ocean technology focusing on **physical inversion and observational data engineering** across ocean and atmosphere systems. My current work spans spaceborne single-photon lidar wave retrieval, airport scanning coherent Doppler wind lidar data processing and low-level wind nowcasting, and passive geoacoustic inversion from shallow-water ambient noise, alongside a long-standing interest in planetary atmospheres.

Outside formal research, I follow severe convection and operational radar with **Supercell Hunter**, a South China storm-chasing group, and enjoy turning geophysical workflows and meteorological feeds into reproducible, open-source software. Open to discussion and collaboration on Earth-observation pipelines, inversion methods, and scientific tooling.

### 研究方向 / Research Focus

<table align="center">
  <tr>
    <td align="center" width="250">
      <h3>🌊 海洋遥感</h3>
      <sub><em>Ocean Remote Sensing</em></sub><br /><br />
      ICESat-2 单光子点云处理<br />
      海面波高反演与星地同址验证
    </td>
    <td align="center" width="250">
      <h3>🌪️ 雷达气象</h3>
      <sub><em>Radar Meteorology</em></sub><br /><br />
      相干多普勒测风激光雷达<br />
      CAPPI 数据工程、短临风场与强对流
    </td>
    <td align="center" width="250">
      <h3>🔊 海洋声学</h3>
      <sub><em>Ocean Acoustics</em></sub><br /><br />
      浅海环境噪声空间相关建模<br />
      敏感性驱动的无源地声参数反演
    </td>
  </tr>
</table>

---

<a id="research"></a>

## 研究与主要成果 / Research &amp; Outcomes

### 1. 星载单光子激光雷达海面波高反演与星—地同址验证
<sub><em>Spaceborne Single-Photon Lidar Wave Retrieval &amp; Collocated Validation · 在研（已完成中期）· 课题负责人</em></sub>

基于 ICESat-2 / ATL03 单光子计数点云（24 轨、约 8.81 × 10⁸ 个光子），联合波浪骑士浮标（Waverider buoy）与漂浮测风激光雷达观测，建立沿轨 5 km 分段线性去趋势与 <i>H</i><sub>s</sub> = 4<i>σ</i> 有效波高反演链；引入有限水深色散关系 <i>ω</i>² = <i>gk</i> tanh(<i>kh</i>) 数值求解波数，论证 2 / 5 / 10 km 分段尺度的抽样波数与偏差权衡，并推进风廓线对数拟合（<i>u</i><sub>*</sub>、<i>z</i><sub>0</sub>）、10 m 风速外推及波龄标度分析。

- **定位并修正切窗偏移**：排查出官方 `reference_photon` 空段占位值导致的公里级窗心偏移（最大 26 km），改用光子级球面最近点与有效段轨迹拟合双口径校验，将沿轨对齐差收敛至 **≤ 0.11 km**。
- **昼间失效恢复与大浪误剔缓解**：针对昼间强太阳背景光下官方海洋置信度标签失效问题，提出高度带筛选与峰形联合判据（峰态 > 2.2、中心占比 > 30%、峰突出度 ≫ 1），恢复昼间过境反演（2026-01-03 反演 4.17 m，浮标实测 4.35 m）并剔除均匀噪声伪影；采用自适应噪声底阈值（<i>K</i><sub>opt</sub> = <i>N</i><sub>mean</sub> + <i>kN</i><sub><i>σ</i></sub>）双档对照缓解大浪信号展宽误剔。
- **同址验证精度**：严格以单次过境为独立统计单元（避免波束与分段伪重复），4 次具备完整真值的独立过境强波束 <i>H</i><sub>s</sub> 反演相对浮标实测**平均偏差 −0.26 m、RMS 0.30 m**。

<sub><em>Retrieved significant wave height (<i>H</i><sub>s</sub>) from 24 ICESat-2 / ATL03 tracks (~8.81 × 10⁸ photons) collocated with Waverider buoy and floating lidar observations. Eliminated kilometer-scale window-center offsets from official reference-photon placeholders (alignment error ≤ 0.11 km), developed elevation-band and peak-shape criteria (kurtosis, central fraction, prominence) to recover daytime passes where official ocean confidence flags fail, and mitigated high-sea-state over-filtering via adaptive noise-floor thresholding. Across 4 independent ground-truthed overpasses (strong beams), strong-beam <i>H</i><sub>s</sub> achieves a mean bias of −0.26 m and RMS of 0.30 m against buoy measurements.</em></sub>

### 2. 民航机场扫描式相干多普勒测风激光雷达数据处理与低空风场短临预报
<sub><em>Airport Coherent Doppler Wind Lidar Processing &amp; Low-Level Wind Nowcasting · 在研（已完成原型与验证）· 数据工程与多源验证</em></sub>

面向民航机场扫描式相干多普勒测风激光雷达 100–300 m AGL（5 层、121 × 121 水平格点、平均采样间隔约 6.1 min）连续 374 天、**84,688 帧** CAPPI 产品（未压缩约 325 GB），构建质控、多源时空匹配与 15 分钟级低空风场短临预测数据底座。

- **大规模 CAPPI 数据流水线**：设计按月流式解包、坐标/单位校验、有效掩码（Mask）保留与 `float16` 分片存储流程；修复标准化统计量泄漏与训练/验证时间窗口交叉，按真实时间戳构造 15 min 步长样本（拒绝盲目插值）。
- **多源外源观测时空对位**：自动化抓取并匹配逐时再分析资料（ERA5 / MERRA-2，四点反距离平方加权 IDW + 线性时间插值）、高空探空（匹配 **6,999 帧**，±30 min 窗口）及机场 METAR 实况（匹配 **13,688 帧**，±5 min 窗口），用于天气背景场修正与独立交叉验证。
- **短临预报原型支撑**：对接轻量级 ConvLSTM 概率分位数网络（输出多步风场预测与不确定性区间）及 FastAPI 推理服务层（数据时效核验与风场粒子回放），覆盖常规边界层演变与台风过境强风过程。

<sub><em>Engineered a reproducible preprocessing and multi-source validation pipeline for 374 days (84,688 frames, ~325 GB uncompressed) of 100–300 m AGL CAPPI wind fields (5 levels, 121 × 121 grid) from a civil airport scanning coherent Doppler wind lidar. Implemented leakage-free monthly sharding with validity masks and true-timestamp 15-min alignment, plus automated collocation against ERA5 / MERRA-2 (4-point IDW + linear time interpolation), radiosonde soundings (6,999 matched lidar frames, ±30 min), and METAR reports (13,688 matched frames, ±5 min), supporting a lightweight ConvLSTM quantile nowcasting and FastAPI visualization prototype.</em></sub>

### 3. 基于海洋环境噪声空间相关特性的无源地声参数反演
<sub><em>Passive Geoacoustic Inversion from Shallow-Water Ambient Noise Spatial Coherence · 已立项（在研）· 反演方法与验证</em></sub>

以风浪、航船等天然海洋环境噪声替代人工主动声源，构建浅海波导环境噪声空间相关数值仿真模型，量化相关峰位、相关长度、零点位置与干涉结构对海底声速 <i>c</i>、密度 <i>ρ</i> 与衰减 <i>α</i> 的响应特征。

- **敏感性驱动分步反演**：针对多参数同步反演易耦合失稳的问题，依据海底临界角 <i>θ</i><sub>c</sub> 划分掠射角敏感区间，设计「临界角内先反演声速与衰减 → 大掠射角估计密度 → 多参数联合优化」的分步估计框架，并开展声速剖面失配与噪声源非均匀扰动下的仿真及实测环境噪声验证。

<sub><em>Funded research project on estimating seabed sound speed (<i>c</i>), density (<i>ρ</i>), and attenuation (<i>α</i>) passively from shallow-water ambient noise spatial coherence. Models waveguide coherence features and applies a critical-angle-guided staged inversion strategy—inverting <i>c</i> and <i>α</i> below <i>θ</i><sub>c</sub>, estimating <i>ρ</i> at steeper grazing angles, and refining jointly—followed by robustness evaluation under sound-speed profile mismatch and non-uniform noise sources.</em></sub>

### 学术竞赛与经历 / Honors &amp; Programs

- **全国中学生地球科学奥林匹克竞赛（CESO）**（2023–2024 学年）· 决赛金奖 · 全国第 41 名
  <br><sub><em>Chinese Earth Science Olympiad (CESO), 2023–2024 — National Final Gold Medal, ranked 41st</em></sub>
- **北京大学地球科学夏令营**（2024）· 地球系统科学方向
  <br><sub><em>Peking University Earth Science Summer Camp (2024) — Earth System Science Track</em></sub>

---

<a id="now"></a>

## 此刻 / Now

<p align="center"><sub>更新于 2026-12-14 · Last updated 2026-12-14</sub></p>

<table align="center">
  <tr>
    <td align="center" width="250">
      <h3>🔭 在研</h3>
      <sub><em>Researching</em></sub><br /><br />
      ICESat-2 风廓线同址验证<br />
      机场测风激光雷达数据工程<br />
      浅海无源地声参数反演
    </td>
    <td align="center" width="250">
      <h3>🛠️ 在开发</h3>
      <sub><em>Building</em></sub><br /><br />
      气象与遥感数据处理管线<br />
      DeepSeek Harness 开源插件<br />
      雷达拼图与强对流可视化工具
    </td>
    <td align="center" width="250">
      <h3>📖 在学</h3>
      <sub><em>Exploring</em></sub><br /><br />
      边界层雷达气象与反演理论<br />
      浅海波导声学与统计推断<br />
      可复现科研软件工程
    </td>
  </tr>
</table>

---

<a id="projects"></a>

## 开源与工程 / Open Source &amp; Engineering

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3>🌦️ <a href="https://github.com/python3603/dsh-weather-panel">dsh-weather-panel</a></h3>
      <sub><em>天气面板 · Weather panel for DeepSeek Harness</em></sub><br /><br />
      面向 DeepSeek Harness 的侧边栏天气插件：自动定位、5 天预报、逐小时降水、中央气象台分级预警、台风路径与官方雷达拼图。纯浏览器端运行，无需 API key，Open-Meteo 异常时自动切换至中央气象台数据源。<br />
      <sub>Browser-only weather sidebar with geolocation, 5-day forecast, hourly precipitation, CMA warnings, typhoon tracks, and official radar mosaics; zero API key required.</sub><br /><br />
      <a href="https://github.com/python3603/dsh-weather-panel"><img src="https://img.shields.io/github/stars/python3603/dsh-weather-panel?style=flat-square&logo=github&color=1B7A8F" alt="GitHub stars" /></a>
      <a href="https://www.npmjs.com/package/dsh-weather-panel"><img src="https://img.shields.io/npm/v/dsh-weather-panel?style=flat-square&logo=npm&color=cb3837" alt="npm version" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🍂 <a href="https://github.com/python3603/dsh-seasonal-composer">dsh-seasonal-composer</a></h3>
      <sub><em>四季输入框 · Seasonal composer effects for DeepSeek Harness</em></sub><br /><br />
      基于气象学四季划分（MAM / JJA / SON / DJF）与浏览器原生 ICU 农历引擎的对话输入框特效插件，内置四季粒子与十个岁时节日主题；零第三方依赖，支持快捷键切换与动态范围调节。<br />
      <sub>Zero-dependency canvas particle effects aligned to meteorological seasons (MAM / JJA / SON / DJF) and 10 festivals via the browser ICU lunar calendar.</sub><br /><br />
      <a href="https://github.com/python3603/dsh-seasonal-composer"><img src="https://img.shields.io/github/stars/python3603/dsh-seasonal-composer?style=flat-square&logo=github&color=1B7A8F" alt="GitHub stars" /></a>
      <a href="https://www.npmjs.com/package/dsh-seasonal-composer"><img src="https://img.shields.io/npm/v/dsh-seasonal-composer?style=flat-square&logo=npm&color=cb3837" alt="npm version" /></a>
    </td>
  </tr>
</table>

- **追风雷达实况工具（自用）** —— FastAPI 后端 + Leaflet 前端，支持全国雷达拼图透明叠加、时次动画与风暴单体标注，服务华南强对流实时追踪。
  <br><sub><em>Storm-chasing radar viewer (personal) — FastAPI + Leaflet web app for transparent national radar-mosaic overlays, loop playback, and storm-cell annotation across South China.</em></sub>
- **海洋技术 AI 辅助科研工作流** —— 面向海洋遥感、激光雷达数据处理、水下声学与 MATLAB / Python 数值计算，构建专业化 Agent 技能与科学数据接入工作流（覆盖 NASA Earthdata、地理空间分析与自动化科研绘图），服务日常数据质控、文献核验与可复现分析。
  <br><sub><em>AI-assisted ocean-technology workflow — domain-oriented agent skills and scientific data connectors spanning ocean lidar/remote sensing, underwater acoustics, NASA Earthdata/GIS, and scripted MATLAB/Python pipelines for reproducible QC and plotting.</em></sub>
- **插件架构与开源维护** —— 熟悉 TypeScript / Cordis 依赖注入、Host / Client 双侧插件架构与自定义 UI Slot 扩展；以上两款插件均已发布至 npm 并以 MIT 协议开源。
  <br><sub><em>Plugin architecture — TypeScript host/client plugins with Cordis DI and custom UI slots; both plugins above are published on npm under the MIT License.</em></sub>

> 持续维护气象、海洋观测可视化与科研效率工具；如果你在做遥感/雷达数据处理、数值反演或地球科学开源项目，欢迎通过 Issue 或 PR 交流。
>
> <sub><em>Actively building open-source tools for meteorology, Earth-observation visualization, and reproducible research workflows — issues, PRs, and technical exchanges are always welcome.</em></sub>

---

<a id="orgs"></a>

## 组织 / Organizations

<table align="center">
  <tr>
    <td align="center" width="420">
      <a href="https://github.com/Supercell-Hunter"><img src="https://avatars.githubusercontent.com/u/275766086?v=4" width="84" alt="Supercell Hunter" /></a>
      <br /><br />
      <a href="https://github.com/Supercell-Hunter"><strong>Supercell Hunter</strong></a>
      <br />
      <sub><em>粤气爱追风小队</em></sub>
      <br /><br />
      成立于 2025 年，面向华南地区追踪并记录<br />
      强对流、台风与锋面等剧烈天气过程。
      <br />
      <sub><em>Founded in 2025 · tracking and documenting severe convection, typhoons, and frontal systems across South China.</em></sub>
      <br /><br />
      <a href="https://yueqiai.pages.dev/"><img src="https://img.shields.io/badge/Website-yueqiai.pages.dev-1B7A8F?style=for-the-badge&logo=cloudflare&logoColor=white" alt="yueqiai.pages.dev" /></a>
    </td>
  </tr>
</table>

---

<a id="toolbox"></a>

## 工具箱 / Toolbox

### 💻 语言 / Languages

![Python](https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white)
![MATLAB](https://img.shields.io/badge/MATLAB-e16737?style=for-the-badge)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![PowerShell](https://img.shields.io/badge/PowerShell-5391FE?style=for-the-badge&logo=powershell&logoColor=white)

### 🔬 科学计算与建模 / Scientific Computing &amp; ML

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![xarray](https://img.shields.io/badge/xarray-2E7FBE?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Dask](https://img.shields.io/badge/Dask-FC6E6B?style=for-the-badge&logo=dask&logoColor=white)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=for-the-badge&logo=pytorch&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Cartopy](https://img.shields.io/badge/Cartopy-1B7A8F?style=for-the-badge)
![rioxarray](https://img.shields.io/badge/rioxarray-2AA7BB?style=for-the-badge)

### 🛰️ 观测与数据源 / Earth Observation &amp; Data

![ICESat-2](https://img.shields.io/badge/ICESat--2-0B3D91?style=for-the-badge)
![Doppler Lidar](https://img.shields.io/badge/Doppler%20Lidar-14746F?style=for-the-badge)
![Sentinel-2](https://img.shields.io/badge/Sentinel--2-2AA7BB?style=for-the-badge)
![ERA5](https://img.shields.io/badge/ERA5-0B4F6C?style=for-the-badge)
![ECMWF](https://img.shields.io/badge/ECMWF-1B7A8F?style=for-the-badge)
![Argo](https://img.shields.io/badge/Argo-14746F?style=for-the-badge)
![METAR](https://img.shields.io/badge/METAR-0B4F6C?style=for-the-badge)

### ⚙️ 工程与排版 / Engineering &amp; Typesetting

![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudio&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-1F6FEB?style=for-the-badge)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

### 🖥️ 环境 / Environment

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![WSL](https://img.shields.io/badge/WSL-4D9EE6?style=for-the-badge&logo=linux&logoColor=white)

---

<p align="center"><sub>© 2026 python3603 · 碳基12 · Banner: NASA GIBS / MODIS-Aqua · Last updated 2026-12-14</sub></p>
