# Ship Motion Forecasting

公开版船舶运动姿态多步预测实验仓库，面向论文代码公开、实验复现和结果查阅。仓库主线围绕 `CCG-xLSTM`、`VMD-CCG-xLSTM` 和 `VMD-CCG-Phys-xLSTM` 三类模型展开。

## Overview

本项目研究船舶多变量运动状态的多步预测问题。给定历史控制量、风场量和船舶状态序列，模型预测未来若干秒的：

```text
u, v, p, r, phi
```

当前公开仓库主要包含：

- 可复用的训练、评估与结果汇总代码
- 主实验与消融配置
- 本地 smoke 脚本与 Linux 正式实验脚本
- 论文可直接引用的精简结果摘要

## Main Models

- `CCG-xLSTM`
  - 在 xLSTM 风格循环主干中引入控制量/风场条件门控
- `VMD-CCG-xLSTM`
  - 在 `CCG-xLSTM` 基础上加入 VMD 辅助监督
- `VMD-CCG-Phys-xLSTM`
  - 在 `VMD-CCG-xLSTM` 基础上进一步加入平滑性和滚转相关物理约束

## Repository Layout

```text
ship-motion-forecasting/
  configs/               # 主实验、基线、消融配置
  docs/                  # 项目概览与实验手册
  results/summary/       # 论文结果摘要、CSV、图
  scripts/               # smoke、正式实验、汇总绘图脚本
  src/ship_motion/       # 核心源码
  pyproject.toml
  uv.lock
```

## What Is Included

- `src/ship_motion/` 中的核心模型、损失、数据流程、训练与评估逻辑
- `configs/` 中的 baseline、xLSTM、VMD、Phys 与消融配置
- `scripts/` 中的实验启动脚本和结果汇总脚本
- `results/summary/` 中整理好的结果摘要
- `docs/` 中的项目和实验说明

## What Is Not Included

以下内容不会随公开仓库发布：

- 仓库内不直接打包原始数据文件；数据需单独从公开数据仓库下载
- 本地虚拟环境、缓存、checkpoint、日志、大体积中间输出
- 论文排版工作区、LaTeX 构建产物、临时绘图资产

## Environment

本仓库当前固定面向 Python 3.11。

```bash
uv python install 3.11
uv sync
```

说明：

- 不建议直接使用 Python 3.12/3.13/3.14 创建环境。
- `uv sync` 会安装默认的 `torch` 依赖；如果你需要特定 CUDA 版本，建议先按目标平台安装对应的 `torch` wheel，再同步其余依赖。

## Quick Start

1. 数据流程 smoke

```bash
uv run python -m ship_motion.data.dataset --config configs/base.yaml --smoke
```

2. 基线训练 smoke

```bash
uv run python -m ship_motion.train --config configs/lstm.yaml --smoke
```

3. VMD 流程 smoke

```bash
uv run python -m ship_motion.data.vmd --config configs/vmd_ccg_xlstm.yaml --smoke
```

4. 结果摘要重生成

```bash
uv run python -m ship_motion.paper_result_summary
```

## Formal Experiment Entry

Linux 云服务器正式实验主入口：

```bash
bash scripts/run_formal_result.sh . result_public
```

已有结果重汇总与重画图：

```bash
bash scripts/plot_formal_result.sh . result_public
```

## Data Preparation

本仓库不直接包含原始数据文件，但本项目使用的数据集已公开发布：

- Dataset: `A Simulated 4-DOF Ship Motion Dataset for System Identification under Environmental Disturbances`
- DOI: `10.18419/DARUS-2905`
- Repository: `DaRUS, University of Stuttgart`
- URL: `https://darus.uni-stuttgart.de/dataset.xhtml?persistentId=doi:10.18419/darus-2905`

该数据集包含 `125` 个 `1-hour` 船舶运动仿真序列，覆盖 `surge-sway-yaw-roll` 四自由度、随机操纵与环境扰动场景；官方描述中给出了 routine 与 OOD 两部分，其中 routine 为 `96 hours`，OOD 为 `29 hours`。routine 集进一步按 `60-10-30` 划分为 train/validation/test，OOD 集仅用于测试。

将数据下载并整理到本项目期望的目录后，即可直接复现默认流程。默认配置期望如下目录结构：

```text
data/
  patrol_ship_routine/
    processed/
      train/
      validation/
      test/
  patrol_ship_ood/
    processed/
      test/
```

数据字段定义、窗口切分方式和任务设置见：

- [docs/project_overview.md](docs/project_overview.md)
- [configs/base.yaml](configs/base.yaml)
- [docs/data_release_notes.md](docs/data_release_notes.md)

建议公开仓库时同时在 release 或 README 中保留该数据集引用信息，避免代码与数据引用脱节。

## Documentation

- [docs/project_overview.md](docs/project_overview.md)
- [docs/experiment_manual.md](docs/experiment_manual.md)
- [docs/experiment3_manual.md](docs/experiment3_manual.md)
- [docs/experiment4_manual.md](docs/experiment4_manual.md)
- [docs/tmux_cloud_manual.md](docs/tmux_cloud_manual.md)

## Result Summary

论文当前可直接引用的代表性结果位于：

- [results/summary/README.md](results/summary/README.md)
- [results/summary/data](results/summary/data)
- [results/summary/figures](results/summary/figures)

## Suggested Paper Citation Text

论文中可以预留类似表述：

```text
Code and curated experiment results are available at:
https://github.com/<org-or-user>/ship-motion-forecasting
```

## Release Checklist

正式推 GitHub 之前，建议你至少补齐：

- 数据获取/脱敏说明
- `torch` 安装说明
- 仓库首页中的真实 GitHub 地址
- 一份最小可运行样例数据或数据格式说明
