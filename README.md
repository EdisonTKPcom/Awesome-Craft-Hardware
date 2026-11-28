<div align="center">

# Awesome Craft Hardware [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of open-source tools for PCB, FPGA, ASIC and chip design.

![Tools](https://img.shields.io/badge/tools-35-6366f1?style=for-the-badge)
[![Categories](https://img.shields.io/badge/categories-8-0ea5e9?style=for-the-badge)](#contents)
[![Combined stars](https://img.shields.io/badge/combined_stars-54.9k-f59e0b?style=for-the-badge&logo=github)](#-leaderboard)
[![Stars](https://img.shields.io/github/stars/EdisonTKPcom/Awesome-Craft-Hardware?style=for-the-badge&color=22c55e)](https://github.com/EdisonTKPcom/Awesome-Craft-Hardware/stargazers)
[![Last commit](https://img.shields.io/github/last-commit/EdisonTKPcom/Awesome-Craft-Hardware?style=for-the-badge&color=ec4899)](https://github.com/EdisonTKPcom/Awesome-Craft-Hardware/commits/main)

</div>

This list separates individual EDA tools from RTL-to-GDSII flows and from process design kits (PDKs). Official vendor FPGA and ASIC toolchains are proprietary and are not listed. Community bitstream projects are unofficial and incomplete on some families, and they do not grant a licence to vendor IP. Open PDKs still have foundry or shuttle-program terms. Check each project licence, including bundled components such as OpenSTA inside OpenROAD.

## Contents

- [Dashboard](#dashboard)
- [PCB design](#pcb-design)
- [Circuit simulation](#circuit-simulation)
- [HDL, simulation and formal](#hdl-simulation-and-formal)
- [FPGA implementation](#fpga-implementation)
- [ASIC and layout tools](#asic-and-layout-tools)
- [RTL-to-GDSII flows](#rtl-to-gdsii-flows)
- [Open PDKs](#open-pdks)
- [Packaged distributions](#packaged-distributions)
- [Related lists](#related-lists)
- [Star history](#star-history)


## Dashboard

<table>
<tr>
<td align="center"><h2>35</h2>listed projects</td>
<td align="center"><h2>8</h2>categories</td>
<td align="center"><h2>54.9k</h2>combined GitHub stars</td>
<td align="center"><h2>11.0k</h2>combined forks</td>
<td align="center"><h2>26/32</h2>pushed in the last 30 days</td>
<td align="center"><h2>8</h2>languages</td>
</tr>
</table>

**FACT** (snapshot taken 2026-11-15, GitHub API): 35 listed projects, 32 of them on GitHub with public repository statistics. Official documentation and other non-GitHub entries are listed but have no stars, forks or push dates.

**ESTIMATE**: 54.9k combined GitHub stars and 11.0k combined forks, summed from those API counts on the snapshot date. Live star badges next to GitHub entries may differ.

### 🏆 Leaderboard

<table>
<tr><th>Rank</th><th>Project</th><th>Kind</th><th align="right">Stars</th><th></th></tr>
<tr><td align="center">🥇</td><td><b>Yosys</b></td><td>RTL synthesis</td><td align="right">4.9k</td><td><code>████████████████████</code></td></tr>
<tr><td align="center">🥈</td><td><b>LiteX</b></td><td>FPGA SoC framework</td><td align="right">4.2k</td><td><code>█████████████████</code></td></tr>
<tr><td align="center">🥉</td><td><b>Verilator</b></td><td>HDL simulator</td><td align="right">4.1k</td><td><code>█████████████████</code></td></tr>
<tr><td align="center">4</td><td><b>SkyWater SKY130 PDK</b></td><td>PDK</td><td align="right">3.8k</td><td><code>████████████████</code></td></tr>
<tr><td align="center">5</td><td><b>Icarus Verilog</b></td><td>Verilog simulator</td><td align="right">3.7k</td><td><code>███████████████</code></td></tr>
<tr><td align="center">6</td><td><b>OpenROAD</b></td><td>Place and route</td><td align="right">3.3k</td><td><code>█████████████</code></td></tr>
<tr><td align="center">7</td><td><b>LibrePCB</b></td><td>PCB editor</td><td align="right">3.1k</td><td><code>█████████████</code></td></tr>
<tr><td align="center">8</td><td><b>GHDL</b></td><td>VHDL simulator</td><td align="right">2.9k</td><td><code>████████████</code></td></tr>
<tr><td align="center">9</td><td><b>cocotb</b></td><td>Testbench framework</td><td align="right">2.6k</td><td><code>███████████</code></td></tr>
<tr><td align="center">10</td><td><b>Amaranth</b></td><td>Python HDL</td><td align="right">2.1k</td><td><code>█████████</code></td></tr>
</table>


### Stars by category

```mermaid
pie showData
    title Combined GitHub stars by category
    "PCB design" : 4387
    "Circuit simulation" : 701
    "HDL, simulation and formal" : 19842
    "FPGA implementation" : 12677
    "ASIC and layout tools" : 5573
    "RTL-to-GDSII flows" : 4699
    "Open PDKs" : 5229
    "Packaged distributions" : 1822
```

### Licences

![Custom](https://img.shields.io/badge/Custom-8-64748b?style=flat-square) ![Apache-2.0](https://img.shields.io/badge/Apache--2.0-7-64748b?style=flat-square) ![ISC](https://img.shields.io/badge/ISC-6-64748b?style=flat-square) ![GPL-3.0](https://img.shields.io/badge/GPL--3.0-5-64748b?style=flat-square) ![GPL-2.0](https://img.shields.io/badge/GPL--2.0-3-64748b?style=flat-square) ![BSD-3-Clause](https://img.shields.io/badge/BSD--3--Clause-2-64748b?style=flat-square) ![BSD-2-Clause](https://img.shields.io/badge/BSD--2--Clause-1-64748b?style=flat-square)

"Custom" or "None" means GitHub could not match a standard SPDX licence, often because of extra terms or an undeclared licence. Read the project licence before you use it commercially.

## PCB design

- [Horizon EDA](https://github.com/horizon-eda/horizon) - A schematic and PCB tool with a pool-based library workflow. ![Stars](https://img.shields.io/github/stars/horizon-eda/horizon?style=flat-square&label=%E2%AD%90)
- [KiCad](https://www.kicad.org/) - A cross-platform EDA suite for schematic capture and PCB layout. The program is GPL-3.0-or-later; official libraries use CC-BY-SA 4.0.
- [LibrePCB](https://github.com/LibrePCB/LibrePCB) - A schematic and PCB editor with a consistent project library format. ![Stars](https://img.shields.io/github/stars/LibrePCB/LibrePCB?style=flat-square&label=%E2%AD%90)

## Circuit simulation

- [ngspice](https://ngspice.sourceforge.io/) - A SPICE-class circuit simulator used standalone and behind other schematic tools. Licence commonly given as BSD-3-Clause; confirm in the source distribution.
- [Xschem](https://github.com/StefanSchippers/xschem) - A schematic editor often used in open analog flows with ngspice and Magic or KLayout. ![Stars](https://img.shields.io/github/stars/StefanSchippers/xschem?style=flat-square&label=%E2%AD%90)
- [Xyce](https://github.com/Xyce/Xyce) - A parallel analog circuit simulator from Sandia National Laboratories, aimed at larger netlists. ![Stars](https://img.shields.io/github/stars/Xyce/Xyce?style=flat-square&label=%E2%AD%90)

## HDL, simulation and formal

- [cocotb](https://github.com/cocotb/cocotb) - A Python framework for writing HDL testbenches that talk to simulators through VPI, VHPI and similar interfaces. ![Stars](https://img.shields.io/github/stars/cocotb/cocotb?style=flat-square&label=%E2%AD%90)
- [GHDL](https://github.com/ghdl/ghdl) - A VHDL analyzer, compiler and simulator, with experimental synthesis paths. ![Stars](https://img.shields.io/github/stars/ghdl/ghdl?style=flat-square&label=%E2%AD%90)
- [GTKWave](https://github.com/gtkwave/gtkwave) - A waveform viewer for VCD, FST and related simulation dumps. ![Stars](https://img.shields.io/github/stars/gtkwave/gtkwave?style=flat-square&label=%E2%AD%90)
- [Icarus Verilog](https://github.com/steveicarus/iverilog) - A Verilog compiler and simulator. ![Stars](https://img.shields.io/github/stars/steveicarus/iverilog?style=flat-square&label=%E2%AD%90)
- [Surfer](https://github.com/surfer-project/surfer) - A waveform viewer with a modern interface. ![Stars](https://img.shields.io/github/stars/surfer-project/surfer?style=flat-square&label=%E2%AD%90)
- [SymbiYosys](https://github.com/YosysHQ/sby) - A front-end for Yosys-based formal verification such as bounded model checking. Solver backends have their own licences. ![Stars](https://img.shields.io/github/stars/YosysHQ/sby?style=flat-square&label=%E2%AD%90)
- [Verilator](https://github.com/verilator/verilator) - Compiles synthesizable Verilog and SystemVerilog into cycle-accurate C++ or SystemC models. Licence is LGPL-3.0-only or Artistic-2.0. ![Stars](https://img.shields.io/github/stars/verilator/verilator?style=flat-square&label=%E2%AD%90)
- [Yosys](https://github.com/YosysHQ/yosys) - An RTL synthesis framework with Verilog and synthesizable SystemVerilog support, used in FPGA and ASIC flows. ![Stars](https://img.shields.io/github/stars/YosysHQ/yosys?style=flat-square&label=%E2%AD%90)

## FPGA implementation

- [Amaranth](https://github.com/amaranth-lang/amaranth) - A Python-based HDL and toolchain that can target open FPGA flows. ![Stars](https://img.shields.io/github/stars/amaranth-lang/amaranth?style=flat-square&label=%E2%AD%90)
- [LiteX](https://github.com/enjoy-digital/litex) - A framework for building SoCs from LiteX cores and putting them on FPGA boards. Individual cores and board files may carry their own terms. ![Stars](https://img.shields.io/github/stars/enjoy-digital/litex?style=flat-square&label=%E2%AD%90)
- [nextpnr](https://github.com/YosysHQ/nextpnr) - A timing-driven, portable FPGA place-and-route tool that uses architecture databases from the bitstream projects below. This is not a drop-in replacement for vendor P&R on every family. ![Stars](https://img.shields.io/github/stars/YosysHQ/nextpnr?style=flat-square&label=%E2%AD%90)
- [openFPGALoader](https://github.com/trabucayre/openFPGALoader) - A utility for programming many FPGA boards over common debug adapters. ![Stars](https://img.shields.io/github/stars/trabucayre/openFPGALoader?style=flat-square&label=%E2%AD%90)
- [Project IceStorm](https://github.com/YosysHQ/icestorm) - Tools and documentation for Lattice iCE40 bitstreams, typically used with Yosys and nextpnr. This is community architecture documentation, not a vendor IDE. ![Stars](https://img.shields.io/github/stars/YosysHQ/icestorm?style=flat-square&label=%E2%AD%90)
- [Project Oxide](https://github.com/gatecat/prjoxide) - Documentation and tooling for Lattice Nexus devices, intended for use with nextpnr. Coverage and device testing are still incomplete. ![Stars](https://img.shields.io/github/stars/gatecat/prjoxide?style=flat-square&label=%E2%AD%90)
- [Project Trellis](https://github.com/YosysHQ/prjtrellis) - Documentation and databases for Lattice ECP5 bitstreams, used with nextpnr. ![Stars](https://img.shields.io/github/stars/YosysHQ/prjtrellis?style=flat-square&label=%E2%AD%90)
- [Project X-Ray](https://github.com/f4pga/prjxray) - Documentation and tooling for the Xilinx 7-series bitstream format. Coverage is incomplete relative to Vivado, and this is not official AMD or Xilinx support. ![Stars](https://img.shields.io/github/stars/f4pga/prjxray?style=flat-square&label=%E2%AD%90)

## ASIC and layout tools

- [KLayout](https://github.com/KLayout/klayout) - A high-capacity layout viewer and editor with DRC and LVS scripting, often used for GDS and OASIS inspection. ![Stars](https://img.shields.io/github/stars/KLayout/klayout?style=flat-square&label=%E2%AD%90)
- [Magic](https://github.com/RTimothyEdwards/magic) - A layout editor and DRC tool long used in academic and open ASIC flows. ![Stars](https://img.shields.io/github/stars/RTimothyEdwards/magic?style=flat-square&label=%E2%AD%90)
- [Netgen](https://github.com/RTimothyEdwards/netgen) - A layout-versus-schematic comparison tool, typically paired with Magic. ![Stars](https://img.shields.io/github/stars/RTimothyEdwards/netgen?style=flat-square&label=%E2%AD%90)
- [OpenROAD](https://github.com/The-OpenROAD-Project/OpenROAD) - A physical-design application covering floorplanning, placement, clock-tree synthesis and routing. The project is BSD-3-Clause but bundles OpenSTA, which is GPL-3.0. ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD?style=flat-square&label=%E2%AD%90)
- [OpenSTA](https://github.com/parallaxsw/OpenSTA) - A static timing analysis engine that reads Liberty, Verilog, SDC, SPEF and SDF. Licence is GPL-3.0. ![Stars](https://img.shields.io/github/stars/parallaxsw/OpenSTA?style=flat-square&label=%E2%AD%90)

## RTL-to-GDSII flows

- [LibreLane](https://github.com/librelane/librelane) - The maintained successor to Efabless OpenLane 2, an automated RTL-to-GDSII flow around Yosys, OpenROAD, Magic, Netgen and KLayout. This is a flow, not a PDK. ![Stars](https://img.shields.io/github/stars/librelane/librelane?style=flat-square&label=%E2%AD%90)
- [OpenLane](https://github.com/The-OpenROAD-Project/OpenLane) - The earlier Efabless RTL-to-GDSII flow. Treat this as a legacy line unless a project you inherit still depends on it. ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenLane?style=flat-square&label=%E2%AD%90)
- [OpenROAD Flow Scripts](https://github.com/The-OpenROAD-Project/OpenROAD-flow-scripts) - A reference RTL-to-GDSII flow that integrates Yosys, OpenROAD and KLayout. ![Stars](https://img.shields.io/github/stars/The-OpenROAD-Project/OpenROAD-flow-scripts?style=flat-square&label=%E2%AD%90)
- [SiliconCompiler](https://github.com/siliconcompiler/siliconcompiler) - A modular hardware build system that can drive open-source and, where the user has licences, proprietary EDA tools. ![Stars](https://img.shields.io/github/stars/siliconcompiler/siliconcompiler?style=flat-square&label=%E2%AD%90)

## Open PDKs

- [GlobalFoundries GF180MCU PDK](https://github.com/google/gf180mcu-pdk) - An open PDK for GlobalFoundries 180 nm MCU process. The repository licence is not a substitute for foundry or shuttle-program rules. ![Stars](https://img.shields.io/github/stars/google/gf180mcu-pdk?style=flat-square&label=%E2%AD%90)
- [IHP Open PDK](https://github.com/IHP-GmbH/IHP-Open-PDK) - Open PDK material from IHP, including the SG13G2 process used in several open analog and RF flows. Read IHP documentation and foundry access terms before use. ![Stars](https://img.shields.io/github/stars/IHP-GmbH/IHP-Open-PDK?style=flat-square&label=%E2%AD%90)
- [SkyWater SKY130 PDK](https://github.com/google/skywater-pdk) - An open PDK for SkyWater 130 nm, widely used with LibreLane and OpenROAD flows. Tape-out still depends on foundry or shuttle-program terms. ![Stars](https://img.shields.io/github/stars/google/skywater-pdk?style=flat-square&label=%E2%AD%90)

## Packaged distributions

- [OSS CAD Suite](https://github.com/YosysHQ/oss-cad-suite-build) - A binary distribution of YosysHQ and related digital-design tools. Bundled tools keep their individual licences. ![Stars](https://img.shields.io/github/stars/YosysHQ/oss-cad-suite-build?style=flat-square&label=%E2%AD%90)

## Related lists

Other lists in the Awesome Craft series:

- [Awesome Craft](https://github.com/EdisonTKPcom/Awesome-Craft) - A curated list of open-source, self-hostable alternatives to popular SaaS tools.
- [Awesome Craft 3DPrinting](https://github.com/EdisonTKPcom/Awesome-Craft-3DPrinting) - A curated list of open-source 3D printing tools, including slicers, firmware, printer hosts, CAD and model tools, mesh repair, printer designs, resin tools and AI print-failure detection.
- [Awesome Craft Agents](https://github.com/EdisonTKPcom/Awesome-Craft-Agents) - A curated list of open-source chat apps, coding agents, self-hosted agent bots, workflow automation and image-generation UIs.
- [Awesome Craft AI](https://github.com/EdisonTKPcom/Awesome-Craft-AI) - A curated list of open-source, self-hostable AI runtimes, servers, Hugging Face libraries and related infrastructure.
- [Awesome Craft AWS](https://github.com/EdisonTKPcom/Awesome-Craft-AWS) - A curated list of open-source tools for Amazon Web Services, including official SDKs and CLIs, infrastructure as code, local emulators, EKS and container tools, serverless frameworks, AI tooling, cost and FinOps utilities, security posture tools and learning material.
- [Awesome Craft Azure](https://github.com/EdisonTKPcom/Awesome-Craft-Azure) - A curated list of open-source Azure tools, including official SDKs and CLIs, Bicep and other infrastructure as code, Functions and Container Apps tooling, local emulators, AKS and cloud-native tools, Azure AI samples, cost and governance, and security posture tools.
- [Awesome Craft Bitcoin](https://github.com/EdisonTKPcom/Awesome-Craft-Bitcoin) - A curated list of open-source Bitcoin full nodes, Lightning implementations, wallets, libraries, explorers, hardware-wallet firmware and self-hosted node operating systems.
- [Awesome Craft BSC](https://github.com/EdisonTKPcom/Awesome-Craft-BSC) - A curated list of verified open-source clients, SDKs, dev tools and protocol code for BNB Smart Chain and opBNB.
- [Awesome Craft Canva](https://github.com/EdisonTKPcom/Awesome-Craft-Canva) - A curated list of open-source tools in the Canva ecosystem, including official Apps SDK and Connect API starter kits, Canva CLI and n8n tooling, agent skills and MCP clients, community Connect API integrations, and open-source design editors, canvas libraries and programmatic graphics tools.
- [Awesome Craft ClickUp](https://github.com/EdisonTKPcom/Awesome-Craft-ClickUp) - A curated list of open-source ClickUp tools, including API clients, CLIs, MCP servers and self-hosted project-management alternatives.
- [Awesome Craft CodeGen](https://github.com/EdisonTKPcom/Awesome-Craft-CodeGen) - A curated list of open-source code-generation tools, including open code models, DeepSeek models and tooling, coding harnesses, app and UI generators, IDE assistants, review and test generators, local serving, benchmarks and prompt collections.
- [Awesome Craft Copilot](https://github.com/EdisonTKPcom/Awesome-Craft-Copilot) - A curated list of open-source tools for Microsoft 365 Copilot, including the Agents Toolkit, declarative agents, Copilot Studio, Graph connectors, the Agents SDK, samples and prompt libraries.
- [Awesome Craft Creative](https://github.com/EdisonTKPcom/Awesome-Craft-Creative) - A curated list of open-source creative apps, including the storytold Craft App Suite and tools for photo, video, animation, 3D, audio and design.
- [Awesome Craft CUDA](https://github.com/EdisonTKPcom/Awesome-Craft-CUDA) - A curated list of open-source CUDA learning material, kernel libraries, tooling and portability projects.
- [Awesome Craft Cybersecurity](https://github.com/EdisonTKPcom/Awesome-Craft-Cybersecurity) - A curated list of open-source cybersecurity tools, including recon and scanning, web app testing, vulnerability and secrets scanning, SIEM and detection, network monitoring and IDS, cloud and container security, forensics, threat intelligence and AI security.
- [Awesome Craft Databricks](https://github.com/EdisonTKPcom/Awesome-Craft-Databricks) - A curated list of open-source tools in the Databricks ecosystem, including Apache Spark and Delta Lake, Unity Catalog, MLflow, Mosaic training libraries, official SDKs and CLIs, SQL connectors, Terraform and dbt tooling, Databricks Labs utilities, and lakehouse interop projects.
- [Awesome Craft DeepSeek](https://github.com/EdisonTKPcom/Awesome-Craft-DeepSeek) - A curated list of official DeepSeek repositories and open-source harnesses, serving engines, eval tools and fine-tuning stacks that work with DeepSeek models.
- [Awesome Craft DesignSystem](https://github.com/EdisonTKPcom/Awesome-Craft-DesignSystem) - A curated list of open-source design-system tools, including design editors and Figma alternatives, component libraries, company design systems, design tokens, documentation workshops, Figma API and MCP tools, AI design-to-code agents and accessibility linters.
- [Awesome Craft DevOps](https://github.com/EdisonTKPcom/Awesome-Craft-DevOps) - A curated list of open-source, self-hostable alternatives to popular DevOps and hosting SaaS tools.
- [Awesome Craft DNA](https://github.com/EdisonTKPcom/Awesome-Craft-DNA) - A curated list of open-source tools for DNA, genomics and synthetic biology.
- [Awesome Craft Dynamics365](https://github.com/EdisonTKPcom/Awesome-Craft-Dynamics365) - A curated list of open-source tools for Microsoft Dynamics 365, Dataverse and Power Platform, including admin toolboxes, PCF controls, CLI and ALM, SDKs, testing, starter kits and data migration.
- [Awesome Craft Ethereum](https://github.com/EdisonTKPcom/Awesome-Craft-Ethereum) - A curated list of verified open-source Ethereum clients, SDKs, dev frameworks, wallets and security tools.
- [Awesome Craft EV](https://github.com/EdisonTKPcom/Awesome-Craft-EV) - A curated list of open-source software and hardware for electric vehicles and charging.
- [Awesome Craft GCP](https://github.com/EdisonTKPcom/Awesome-Craft-GCP) - A curated list of open-source tools for Google Cloud, including official client libraries, Terraform and Pulumi providers, the Cloud Foundation Toolkit, GKE and container tools, local emulators, Functions Framework and Cloud Run samples, data and BigQuery tools, Vertex AI and MCP tooling, security and FinOps utilities and learning material.
- [Awesome Craft Gemini](https://github.com/EdisonTKPcom/Awesome-Craft-Gemini) - A curated list of open-source tools around Google Gemini and NotebookLM, including official CLIs and SDKs, cookbooks, the Agent Development Kit, NotebookLM alternatives, podcast generators and unofficial NotebookLM tooling.
- [Awesome Craft GitHub](https://github.com/EdisonTKPcom/Awesome-Craft-GitHub) - A curated list of open-source tools for GitHub and GitHub Copilot, including the gh CLI and extensions, GitHub Actions, Octokit SDKs, the GitHub MCP server, Copilot SDK and CLI, prompt collections, Copilot alternatives, Probot apps, self-hosted runners and GitHub Pages tooling.
- [Awesome Craft GTA6](https://github.com/EdisonTKPcom/Awesome-Craft-GTA6) - A curated list of open-source tools around Grand Theft Auto, centred on the GTA V and RAGE-engine ecosystem that later GTA VI PC tooling may build on, including script hooks and SDKs, FiveM and roleplay frameworks, RAGE asset tools, map and data projects, loaders and learning material.
- [Awesome Craft HomeRobot](https://github.com/EdisonTKPcom/Awesome-Craft-HomeRobot) - A curated list of open-source home robots, centred on robot vacuums, including open vacuum builds, cloud-free firmware and local control for vacuums you own, Home Assistant integrations and map cards, ROS 2 home navigation, mobile manipulators and lawn-mower robots.
- [Awesome Craft Hyperliquid](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperliquid) - A curated list of verified open-source SDKs, node tools, analytics and community libraries for the Hyperliquid ecosystem.
- [Awesome Craft Hyperloop](https://github.com/EdisonTKPcom/Awesome-Craft-Hyperloop) - A curated list of open-source hyperloop student-pod software, control and BMS firmware, levitation and propulsion models, and related simulation tools.
- [Awesome Craft ImageGen](https://github.com/EdisonTKPcom/Awesome-Craft-ImageGen) - A curated list of open-source image generation tools, including open models, local UIs, libraries, LoRA trainers, ControlNet and editing, upscaling, ComfyUI node packs, and serving and acceleration.
- [Awesome Craft Jarvis](https://github.com/EdisonTKPcom/Awesome-Craft-Jarvis) - A curated list of open-source tools to run a personal JARVIS-style AI assistant locally, including dashboards, agent runtimes, voice, MCP connections and memory.
- [Awesome Craft macOS](https://github.com/EdisonTKPcom/Awesome-Craft-macOS) - A curated list of open-source macOS apps and tools, including window managers, menu bar utilities, launchers, package managers, terminals, system utilities, media tools, virtualization, Swift development and privacy tools.
- [Awesome Craft Malaysia](https://github.com/EdisonTKPcom/Awesome-Craft-Malaysia) - A curated list of open-source tools useful to Malaysian SMEs, with verified MyInvois support called out separately.
- [Awesome Craft Mars](https://github.com/EdisonTKPcom/Awesome-Craft-Mars) - A curated list of open-source tools and open data for Mars missions and settlement planning.
- [Awesome Craft Microsoft365](https://github.com/EdisonTKPcom/Awesome-Craft-Microsoft365) - A curated list of open-source tools for Microsoft 365, including Microsoft Graph SDKs and CLIs, PnP libraries, SharePoint Framework samples and tools, Teams and Office add-in tooling, Entra and Exchange admin and security-assessment tools, and learning resources.
- [Awesome Craft Monday](https://github.com/EdisonTKPcom/Awesome-Craft-Monday) - A curated list of open-source monday.com tools, including official SDKs and CLIs, the apps framework and examples, MCP servers, integrations, and self-hosted board and project-management alternatives.
- [Awesome Craft Neuralink](https://github.com/EdisonTKPcom/Awesome-Craft-Neuralink) - A curated list of open-source tools adjacent to intracortical brain-computer interfaces, including spike sorting, neural decoding, data standards and open recording hardware.
- [Awesome Craft Neuro](https://github.com/EdisonTKPcom/Awesome-Craft-Neuro) - A curated list of open-source tools for brain-computer interfaces, electrophysiology and neurotechnology.
- [Awesome Craft Notion](https://github.com/EdisonTKPcom/Awesome-Craft-Notion) - A curated list of open-source Notion tools, including official SDKs, MCP servers, exporters, renderers and self-hosted wiki and workspace alternatives.
- [Awesome Craft PersonalFinance](https://github.com/EdisonTKPcom/Awesome-Craft-PersonalFinance) - A curated list of open-source personal-finance tools, including budgeting and money trackers, plain-text and double-entry bookkeeping, investment and portfolio trackers, mortgage and housing calculators, shared expenses, tax helpers and rental management.
- [Awesome Craft QuantumComputing](https://github.com/EdisonTKPcom/Awesome-Craft-QuantumComputing) - A curated list of open-source quantum computing tools, including SDKs, simulators, compilers, error-correction libraries, quantum chemistry packages and learning repositories.
- [Awesome Craft Robotics](https://github.com/EdisonTKPcom/Awesome-Craft-Robotics) - A curated list of open-source robotics software and hardware, including Microduck, Unitree SDKs, open humanoids, arms, simulation and middleware.
- [Awesome Craft Salesforce](https://github.com/EdisonTKPcom/Awesome-Craft-Salesforce) - A curated list of open-source tools for Salesforce development, including CLI and DX tools, Lightning Web Components, Apex frameworks, DevOps and CI, data tools, client libraries and AI integrations.
- [Awesome Craft SAP](https://github.com/EdisonTKPcom/Awesome-Craft-SAP) - A curated list of open-source tools for SAP landscapes, including ABAP tooling, CAP plugins, OpenUI5 and Fiori tools, BTP SDKs, connectors, testing, CI/CD and community samples.
- [Awesome Craft SecondBrain](https://github.com/EdisonTKPcom/Awesome-Craft-SecondBrain) - A curated list of open-source tools for a personal second brain, including knowledge apps, LLM memory layers, RAG over notes, capture tools, MCP servers and knowledge graphs.
- [Awesome Craft Solana](https://github.com/EdisonTKPcom/Awesome-Craft-Solana) - A curated list of verified open-source Solana clients, SDKs, frameworks, explorers and program libraries.
- [Awesome Craft Space](https://github.com/EdisonTKPcom/Awesome-Craft-Space) - A curated list of open-source tools for spaceflight and rockets, covering orbit simulation, telemetry, launch data and more.
- [Awesome Craft Spark](https://github.com/EdisonTKPcom/Awesome-Craft-Spark) - A curated list of open-source natural-language prompt-to-app builders in the spirit of the retired GitHub Spark, including local and in-browser builders, self-hosted builder platforms, artifact and UI generators, archived legacy generators, and the sandboxes and runtimes they run on.
- [Awesome Craft Starlink](https://github.com/EdisonTKPcom/Awesome-Craft-Starlink) - A curated list of open-source tools for Starlink and other LEO satellite internet systems.
- [Awesome Craft Steam](https://github.com/EdisonTKPcom/Awesome-Craft-Steam) - A curated list of open-source tools around the Steam platform and PC gaming, including Proton and Wine compatibility, Steam Deck and SteamOS, library tools, Steamworks wrappers, the Steam Web API, dedicated servers, workshop modding and overlays.
- [Awesome Craft UFO](https://github.com/EdisonTKPcom/Awesome-Craft-UFO) - A curated list of open-source tools for sky observation and UAP-related data work, including all-sky cameras, meteor and fireball detection, aircraft and satellite identification, and planetarium software.
- [Awesome Craft Video](https://github.com/EdisonTKPcom/Awesome-Craft-Video) - A curated list of open-source video-making tools, including programmatic video, short-video automation, captions, FFmpeg tooling, cutting and assembly, screen recording and motion-graphics runtimes.
- [Awesome Craft VideoGen](https://github.com/EdisonTKPcom/Awesome-Craft-VideoGen) - A curated list of open-source video generation tools, including open text-to-video and image-to-video models, portrait animation, ComfyUI video workflows, video LoRA training, interpolation and upscaling, acceleration and evaluation.
- [Awesome Craft Web3](https://github.com/EdisonTKPcom/Awesome-Craft-Web3) - A curated list of open-source DEX protocol code, self-custody software, indexers, frameworks and Blockchain infrastructure.

## Star history

[![Star History Chart](https://api.star-history.com/chart?repos=EdisonTKPcom/Awesome-Craft-Hardware&amp;type=Date)](https://www.star-history.com/#EdisonTKPcom/Awesome-Craft-Hardware&Date)

## Contributing

Contributions welcome! Read the [contribution guidelines](contributing.md) first.

<div align="center">

If this list is useful, give it a ⭐ so others can find it.

</div>
