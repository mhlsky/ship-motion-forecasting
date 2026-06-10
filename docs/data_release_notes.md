# Data Release Notes

本仓库当前不直接包含原始训练/验证/测试数据文件，但本项目使用的数据集本身已经公开发布。

## 1. 当前状态

- 代码、配置、结果摘要已公开整理
- 原始数据未随本仓库打包发布
- 默认配置仍保留了项目内部使用的数据目录结构，便于后续复现实验
- 数据集可从 DaRUS 公开下载

当前对应的数据集为：

- `A Simulated 4-DOF Ship Motion Dataset for System Identification under Environmental Disturbances`
- DOI: `10.18419/DARUS-2905`
- URL: `https://darus.uni-stuttgart.de/dataset.xhtml?persistentId=doi:10.18419/darus-2905`
- Authors: `Alexandra Baier`, `Steffen Staab`
- Publication date: `2022-06-20`
- License: `CC BY 4.0`

根据数据集页面说明，该数据集包含 `125` 个 `1-hour` 仿真序列；其中 routine 部分为 `96 hours`，OOD 部分为 `29 hours`。routine 集按 `60-10-30` 划分为 train/validation/test，OOD 集仅用于测试。

## 2. 外部读者需要知道的最小信息

如果你准备把仓库对外发布，建议至少明确以下内容：

1. 数据来源
   - 当前数据为公开仿真数据
   - 发布源为 University of Stuttgart 的 DaRUS
   - 如后续混入你自己的私有实验数据，必须额外区分说明

2. 数据可见性
   - 当前主数据集可公开获取
   - 但本仓库仍不直接镜像分发原始文件，避免重复托管与仓库膨胀

3. 数据格式
   - 文件格式：CSV
   - 采样频率：当前文档中写为 1 Hz
   - 关键字段：

```text
time, n, deltal, deltar, Vw, alpha_x, alpha_y, u, v, p, r, phi
```

4. 目录结构

```text
data/
  patrol_ship_routine/processed/train/
  patrol_ship_routine/processed/validation/
  patrol_ship_routine/processed/test/
  patrol_ship_ood/processed/test/
```

## 3. 建议的公开策略

### 方案 A：公开一小部分样例数据

适合数据本身可以对外公开的情况。建议提供：

- 每个 split 1 到 2 个小 CSV
- 字段说明
- 一个最小 smoke 命令

### 方案 B：公开数据地址，不镜像数据文件

适合像当前这样已有第三方公开数据源的情况。建议提供：

- 正式数据集标题
- DOI 和网页地址
- 本项目使用的目录映射方式
- 字段说明和预处理入口

### 方案 C：不公开数据，只公开格式与接口

适合数据不能直接公开的情况。建议提供：

- 字段定义
- CSV 示例表头
- 伪造的小样例文件
- 说明外部用户如何把自己的数据转换成相同格式

### 方案 D：后续单独发布数据说明仓库

适合当前只想先公开代码与论文结果的情况。论文里可写：

```text
The code and curated experiment results are publicly released.
Dataset access or a processed-data schema will be provided in a follow-up repository.
```

## 4. 当前建议

对你现在这个阶段，最稳妥的是：

- 当前仓库先公开代码与精简结果摘要
- 在 README 中直接给出公开数据集 DOI 和下载地址
- 不在仓库中重复镜像 90MB 级原始压缩包
- 继续保留字段说明和目录结构要求
- 论文中明确说明数据发布状态
