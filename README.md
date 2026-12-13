![碳基12 · 海洋 · 气象 · 行星科学 —— 超强台风 Champi 的 MODIS/Aqua 真彩色影像](assets/banner-champi-20261021.jpg)

<p align="center"><sub>Supertyphoon Champi · 2026-10-21 · MODIS/Aqua True Color · NASA GIBS</sub></p>

<div align="center">

# 碳基12

**脚踏实地，仰望星空**

*Rooted on Earth, reaching for the stars.*

<sub>遥感反演 · 雷达气象 · 科研工程化　｜　Remote-sensing retrieval · Radar meteorology · Research engineering</sub>

<br/><br/>

[![Bilibili](https://img.shields.io/badge/Bilibili-%E7%A2%B3%E5%9F%BA12-FB7299?style=for-the-badge&logo=bilibili&logoColor=white)](https://space.bilibili.com/1904371048)
[![Team](https://img.shields.io/badge/%E7%B2%A4%E6%B0%94%E7%88%B1%E8%BF%BD%E9%A3%8E%E5%B0%8F%E9%98%9F-yueqiai.pages.dev-1B7A8F?style=for-the-badge&logo=cloudflare&logoColor=white)](https://yueqiai.pages.dev/)

![Ocean](https://img.shields.io/badge/%E6%B5%B7%E6%B4%8B-0B4F6C?style=for-the-badge)
![Atmosphere](https://img.shields.io/badge/%E6%B0%94%E8%B1%A1-1B7A8F?style=for-the-badge)
![Planetary](https://img.shields.io/badge/%E8%A1%8C%E6%98%9F%E7%A7%91%E5%AD%A6-0A1A2E?style=for-the-badge)
![Remote Sensing](https://img.shields.io/badge/%E9%81%A5%E6%84%9F-2AA7BB?style=for-the-badge)

</div>

<p align="center">
  <a href="#about">关于 About</a> ·
  <a href="#now">此刻 Now</a> ·
  <a href="#research">研究 Research</a> ·
  <a href="#stack">科研工程 Stack</a> ·
  <a href="#projects">开源 Projects</a> ·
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

研究主线是**遥感反演**：从有限、带噪的观测信号中，稳健地还原物理量。

海面粗糙度与波谱、低空风场、云与气溶胶、行星大气的散射与辐射收支——**问题各异，方法同源**。海洋与大气的星载、地基观测是这条主线的验证场，行星探测则是它在尺度上的延伸。

科学问题之外，我也把「观测 → 反演 → 验证 → 产品」这条链路当作一项**工程**来做：数据可复现，方法能被别人跑通，图表可以直接进稿。

My research centers on **remote-sensing retrieval**: robustly inferring physical variables from limited, noisy observations.

Sea-surface roughness and wave spectra, low-level winds, cloud and aerosol fields, planetary atmospheric scattering and radiation budgets: **distinct problems, a shared methodology**. Spaceborne and ground-based observations of the ocean and atmosphere are its proving ground; planetary exploration carries it across scales.

The science is half the job; the other half is engineering the chain **observation → retrieval → validation → product**, so that data are reproducible, methods are runnable by others, and figures are ready for the manuscript.

### 关注领域 / Fields

<table align="center">
  <tr>
    <td align="center" width="240">
      <h3>🌊 海洋</h3>
      <sub><em>Ocean</em></sub><br /><br />
      海面粗糙度与波谱<br />
      星载激光雷达测风
    </td>
    <td align="center" width="240">
      <h3>☁️ 大气</h3>
      <sub><em>Atmosphere</em></sub><br /><br />
      雷达气象与低空风场<br />
      云、气溶胶与辐射收支
    </td>
    <td align="center" width="240">
      <h3>🪐 行星</h3>
      <sub><em>Planetary</em></sub><br /><br />
      行星大气散射与辐射<br />
      反演方法的跨尺度迁移
    </td>
  </tr>
</table>

---

<a id="now"></a>

## 此刻 / Now

<p align="center"><sub>更新于 2026-12-13 · Last updated 2026-12-13</sub></p>

<table align="center">
  <tr>
    <td align="center" width="240">
      <h3>🔭 在研</h3>
      <sub><em>Researching</em></sub><br /><br />
      机场终端区雷达数据处理<br />
      ICESat-2 海面风速反演
    </td>
    <td align="center" width="240">
      <h3>🧩 在做</h3>
      <sub><em>Building</em></sub><br /><br />
      科研 Agent 工具链<br />
      <sub>Skill + MCP + 出图管线</sub><br />
      DeepSeek Harness 插件
    </td>
    <td align="center" width="240">
      <h3>📖 在学</h3>
      <sub><em>Learning</em></sub><br /><br />
      雷达气象与反演<br />
      <sub>以及可复现的数据工程</sub>
    </td>
  </tr>
</table>

---

<a id="research"></a>

## 研究与经历 / Research & Experience

- **机场终端区雷达数据处理**（在研）—— 面向民航气象保障，处理扫描式相干多普勒测风激光雷达、风廓线雷达等多体制观测：数据质量控制、径向速度与低空风场反演、回波结构的批量产品化，目标是把原始观测转化为可直接接入临近预警流程的格点场。
  <br><sub><em>Airport terminal-area radar data engineering (in progress) — quality control, radial-velocity and low-level wind retrieval, and batch product generation across scanning coherent Doppler wind lidars, wind profilers and related systems, turning raw observations into nowcasting-ready gridded fields.</em></sub>
- **星载单光子激光雷达海面风速反演**（在研）—— 基于 ICESat-2 / ATL03 光子点云：去噪与海面信号提取、波形参数反演，联合海面均方斜率与波谱特征建立风速模型，并与 GNSS-R（CYGNSS）产品交叉验证。
  <br><sub><em>Spaceborne single-photon lidar retrieval of sea-surface wind speed (in progress) — ICESat-2 / ATL03 photon point clouds: denoising and sea-surface signal extraction, waveform-parameter inversion, and a wind-speed model driven by mean square slope and wave-spectrum features, cross-validated against GNSS-R (CYGNSS) products.</em></sub>
- **北京大学地球科学夏令营**（2024）· 地球系统科学方向
  <br><sub><em>Peking University Earth Science Summer Camp (2024) — Earth System Science track</em></sub>
- **全国中学生地球科学奥林匹克竞赛（CESO）**（2023–2024 学年）· 决赛金奖 · 全国第 41 名
  <br><sub><em>Chinese Earth Science Olympiad (CESO), 2023–2024 — Gold Medal in the national final, ranked 41st</em></sub>

---

<a id="stack"></a>

## 科研工程 / Research Engineering

> 从「拿到一份数据」到「交出一张能发表的图」，中间那几十步手动操作，都应该被自动化。
>
> <sub><em>Every manual step between "I have the data" and "here is a publishable figure" should be automated.</em></sub>

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3>🤖 Agent 科研工具链</h3>
      <sub><em>Agentic research toolchain</em></sub><br /><br />
      在 DeepSeek Harness 上装配 <b>近 40 个科研方向 Skill</b>，覆盖文献综述、统计检验、实验设计、论文写作、投稿前自审与参考文献真伪核验；一句话即可调度数据、计算与成图。<br />
      <sub>~40 research skills driving literature, statistics, writing and pre-submission review from a single prompt.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>🛰️ 五类数据 MCP</h3>
      <sub><em>Five live data feeds</em></sub><br /><br />
      海洋观测、卫星影像、再分析场、数值预报与本地计算，全部以 MCP 协议接入；Agent 可直接查询 ERA5、ECMWF IFS / AIFS、海浪场、Sentinel-2 与 Argo。<br />
      <sub>ERA5, ECMWF IFS / AIFS, wave fields, Sentinel-2 and Argo, all queryable by the agent over MCP.</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🧮 自建 xarray MCP Server</h3>
      <sub><em>Self-built xarray server</em></sub><br /><br />
      10 个带 schema 校验的工具（open / select / bbox / stats / plot / save / run_python），把本地 netCDF 与 Zarr 变成 Agent 可调用的结构化接口。<br />
      <sub>Ten schema-checked tools turning local netCDF / Zarr into a structured, agent-callable interface.</sub>
    </td>
    <td width="50%" valign="top">
      <h3>⚙️ 无界面计算与排版</h3>
      <sub><em>Headless compute &amp; typesetting</em></sub><br /><br />
      MATLAB <code>-batch</code> 脚本化出图（300 dpi PNG + 矢量 PDF，单图约 12 s）；Tectonic 单二进制编译中文 LaTeX，约 3 s 出稿，无需安装 TeX Live。<br />
      <sub>Scripted MATLAB figures at 300 dpi in ~12 s; Tectonic compiles Chinese LaTeX in ~3 s without TeX Live.</sub>
    </td>
  </tr>
</table>

<p align="center"><b>数据源 / Data feeds</b><br/><sub>ERA5 · ECMWF IFS / AIFS · ECMWF WAM · Sentinel-2 (STAC) · Argo · GEBCO · HYCOM · GHCND</sub></p>

---

<a id="projects"></a>

## 开源与工程 / Open Source & Engineering

<table align="center">
  <tr>
    <td width="50%" valign="top">
      <h3>🌦️ <a href="https://github.com/python3603/dsh-weather-panel">dsh-weather-panel</a></h3>
      <sub><em>天气面板 · Weather panel for DeepSeek Harness</em></sub><br /><br />
      DSH 侧边栏天气面板：自动定位、5 天预报、逐小时降水、中央气象台分级预警、台风路径与官方雷达拼图。纯浏览器端运行，无需 API key；Open-Meteo 异常时自动降级至中央气象台数据源。<br />
      <sub>Geolocation, 5-day forecast, hourly precipitation, CMA warnings, typhoon tracks and radar mosaics, all in the browser with no API key.</sub><br /><br />
      <a href="https://github.com/python3603/dsh-weather-panel"><img src="https://img.shields.io/github/stars/python3603/dsh-weather-panel?style=flat-square&logo=github&color=1B7A8F" alt="GitHub stars" /></a>
      <a href="https://www.npmjs.com/package/dsh-weather-panel"><img src="https://img.shields.io/npm/v/dsh-weather-panel?style=flat-square&logo=npm&color=cb3837" alt="npm version" /></a>
    </td>
    <td width="50%" valign="top">
      <h3>🍂 <a href="https://github.com/python3603/dsh-seasonal-composer">dsh-seasonal-composer</a></h3>
      <sub><em>四季输入框 · Seasonal composer effects for DeepSeek Harness</em></sub><br /><br />
      依照气象学四季划分（MAM / JJA / SON / DJF）与浏览器原生 ICU 农历引擎，为对话输入框叠加四季粒子与十个节日限定特效；零依赖，<code>Alt + Shift + S</code> 一键切换。<br />
      <sub>Particle effects for four meteorological seasons and ten festivals, driven by the ICU lunar calendar, with zero dependencies.</sub><br /><br />
      <a href="https://github.com/python3603/dsh-seasonal-composer"><img src="https://img.shields.io/github/stars/python3603/dsh-seasonal-composer?style=flat-square&logo=github&color=1B7A8F" alt="GitHub stars" /></a>
      <a href="https://www.npmjs.com/package/dsh-seasonal-composer"><img src="https://img.shields.io/npm/v/dsh-seasonal-composer?style=flat-square&logo=npm&color=cb3837" alt="npm version" /></a>
    </td>
  </tr>
</table>

- **DeepSeek Harness 插件开发** —— Host / Client 双侧插件，TypeScript 与 Cordis 依赖注入，自定义 UI Slot 与 patcher 层加载；以上两款插件均已发布至 npm，MIT 协议开源。
  <br><sub><em>DeepSeek Harness plugin development — host- and client-side plugins in TypeScript, with Cordis dependency injection, custom UI slots and patcher-layer loading; both plugins above are published on npm under the MIT License.</em></sub>
- **遥感数据处理流水线** —— 光子级点云处理、沿轨剖面重构与波数谱分析，以全流程可复现、结果可验证为工程准则。
  <br><sub><em>Remote-sensing data pipeline — photon-level point-cloud processing, along-track profile reconstruction and wavenumber spectral analysis, engineered for reproducibility and verifiability.</em></sub>
- **追风工具（自用）** —— FastAPI 后端 + Leaflet 前端，实现全国雷达拼图的透明叠加与风暴单体标注，用来盯华南的强对流。
  <br><sub><em>Storm-chasing toolkit (personal use) — FastAPI backend and Leaflet front end for transparent radar-mosaic overlays and storm-cell annotation, built for tracking severe convection in South China.</em></sub>

---

<a id="orgs"></a>

## 组织 / Organizations

<table align="center">
  <tr>
    <td align="center" width="400">
      <a href="https://github.com/Supercell-Hunter"><img src="https://avatars.githubusercontent.com/u/275766086?v=4" width="84" alt="Supercell Hunter" /></a>
      <br /><br />
      <a href="https://github.com/Supercell-Hunter"><strong>Supercell Hunter</strong></a>
      <br />
      <sub><em>粤气爱追风小队</em></sub>
      <br /><br />
      成立于 2025 年，追逐强对流、台风与锋面，<br />
      记录并传播华南的剧烈天气。
      <br />
      <sub><em>Founded in 2025 · chasing severe convection, typhoons and fronts across South China.</em></sub>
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

### 🔬 科学计算 / Scientific Computing

![NumPy](https://img.shields.io/badge/NumPy-013243?style=for-the-badge&logo=numpy&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=for-the-badge&logo=pandas&logoColor=white)
![xarray](https://img.shields.io/badge/xarray-2E7FBE?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-8CAAE6?style=for-the-badge&logo=scipy&logoColor=white)
![Dask](https://img.shields.io/badge/Dask-FC6E6B?style=for-the-badge&logo=dask&logoColor=white)
![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=for-the-badge)
![Cartopy](https://img.shields.io/badge/Cartopy-1B7A8F?style=for-the-badge)
![rioxarray](https://img.shields.io/badge/rioxarray-2AA7BB?style=for-the-badge)

### 🛰️ 观测与再分析 / Earth Observation & Reanalysis

![ICESat-2](https://img.shields.io/badge/ICESat--2-0B3D91?style=for-the-badge)
![GNSS-R](https://img.shields.io/badge/GNSS--R-14746F?style=for-the-badge)
![Sentinel-2](https://img.shields.io/badge/Sentinel--2-2AA7BB?style=for-the-badge)
![ERA5](https://img.shields.io/badge/ERA5-0B4F6C?style=for-the-badge)
![ECMWF](https://img.shields.io/badge/ECMWF-1B7A8F?style=for-the-badge)
![Argo](https://img.shields.io/badge/Argo-14746F?style=for-the-badge)

### ⚙️ 工程 / Engineering

![VS Code](https://img.shields.io/badge/VS%20Code-007ACC?style=for-the-badge&logo=visualstudio&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=for-the-badge&logo=git&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white)
![pnpm](https://img.shields.io/badge/pnpm-F69220?style=for-the-badge&logo=pnpm&logoColor=white)
![npm](https://img.shields.io/badge/npm-CB3837?style=for-the-badge&logo=npm&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![Leaflet](https://img.shields.io/badge/Leaflet-199900?style=for-the-badge&logo=leaflet&logoColor=white)
![MCP](https://img.shields.io/badge/MCP-1F6FEB?style=for-the-badge)
![LaTeX](https://img.shields.io/badge/LaTeX-008080?style=for-the-badge&logo=latex&logoColor=white)
![Jupyter](https://img.shields.io/badge/Jupyter-F37626?style=for-the-badge&logo=jupyter&logoColor=white)

### 🖥️ 环境 / Environment

![Windows](https://img.shields.io/badge/Windows-0078D6?style=for-the-badge&logo=windows11&logoColor=white)
![Linux](https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black)
![WSL](https://img.shields.io/badge/WSL-4D9EE6?style=for-the-badge&logo=linux&logoColor=white)

---

<p align="center"><sub>© 2026 python3603 · 碳基12 · Banner: NASA GIBS / MODIS-Aqua · Last updated 2026-12-13</sub></p>
