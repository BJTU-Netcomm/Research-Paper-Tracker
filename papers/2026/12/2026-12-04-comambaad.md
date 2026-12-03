---
title: "CoMambaAD: Expanded Convolutional State Space Duality for Multiscale Time Series Anomaly Detection"
authors: ["Rui Wang", "Zexin Wu", "Xudong Mou", "Tiejun Wang", "Yilong Yang", "Shiru Chen", "Tianyu Wo", "Hao Peng", "Xudong Liu", "Renyu Yang"]
year: 2026
publication: "arXiv"
publication_type: "preprint"
status: "preprint; venue_unverified"
doi: ""
arxiv_id: "2612.03532"
url: "https://arxiv.org/abs/2612.03532"
pdf_url: "https://arxiv.org/pdf/2612.03532v1"
first_publication_date: "2026-12-02T09:53:39Z"
formal_publication_date: ""
last_updated: "2026-12-02T09:53:39Z"
version: "v1"
topics: ["Time Series", "Anomaly Detection"]
score: null
reading_priority: "high"
full_text_reviewed: false
created_at: "2026-12-04"
---

# CoMambaAD: Expanded Convolutional State Space Duality for Multiscale Time Series Anomaly Detection

## 1. 基本信息

作者见元数据；arXiv:2612.03532v1，首次公开2026-12-02 UTC。正式录用未核实；DOI注册待定，留空。代码链接与可运行性未核实。

## 2. 一句话总结

用SSD先引入全局背景，再以扩展卷积细化局部多尺度表示，借紧凑重构瓶颈形成异常残差。

### 2.1 摘要中文翻译

来源：arXiv v1；范围：简短要点译述，并非完整翻译。

作者针对长程依赖与细粒度时间—特征交互融合不足，提出由全局到局部逐步细化的重构模型，并结合不带跳连旁路的压缩瓶颈进行检测。

### 2.2 数据集—问题—解决方案

| 数据场景 | 任务 | 问题 | 方案及机制 | 依据与边界 |
|---|---|---|---|---|
| 单变量AIOps、UCR；多变量Exathlon、SMD、ESA、SWaT | 无监督时序异常检测 | 局部模式缺少全局上下文 | SSD → ExConv多分支细化 → 瓶颈重构 | 摘要、§4.1；不是根因对象定位实验 |

## 3. 研究背景

同一局部偏离的含义依赖上下文；并行提取全局与局部特征未必能充分融合。

## 4. 研究问题

如何让局部时间—特征表示受到全局背景约束，并避免重构直接绕过压缩？

## 5. 核心方法

### 5.1 整体框架

重构式encoder-decoder，包含多尺度时间—特征融合和异常增强压缩重构。

### 5.2 关键模块

SSD建立长程上下文，ExConv细化多尺度邻域；瓶颈没有encoder-decoder跳连旁路。

### 5.3 数学公式

本轮未逐式核查训练目标，不转录原式；见§3.5。

### 5.4 数据输入与输出

时间序列滑动窗口输入，经重构偏差得到异常评分；不输出因果根因证明。

### 5.5 技术路线

全局编码 → 局部细化 → 压缩/重构 → 残差评分。

## 6. 创新点

作者主张：顺序融合与无旁路压缩共同改善表示。助手评价：需要通过同预算消融区分结构顺序与容量变化的贡献。

## 7. 实验设计

§4.1使用六个数据集，与27个baseline比较；Table 1报告五随机种子均值。评价为Best RPA-F1、VUS-ROC、VUS-PR。完整切分与超参数尚未核查，不声称复现完成。

## 8. 关键实验结果

摘要报告六数据集宏平均依次为72.0%、91.0%、72.0%；在有完整结果的方法中，Best RPA-F1和VUS-PR第一、VUS-ROC第二。不同数据集/指标不可混成单一准确率，也不可视为部署阈值下的效果。

## 9. 局限性

作者明确局限：本轮未找到并完整核查专门限制段，不代作者编写。助手分析：紧瓶颈未必拒绝所有异常；Best指标需核查标签与阈值使用，不能直接外推线上报警表现。

## 10. 与相关研究的联系

与库内STAGER均关注多尺度，但全局—局部融合机制不同。两者评价协议不同，不跨表比较名次或F1。

## 11. 对研究的启发

建议实验（非论文结论）：固定窗口、参数量和阈值校准数据，比较串行融合、并行融合及带/不带跳连瓶颈，同时报告误报与延迟。

虽涉及SWaT，本文没有董方向要求的根因排序、诊断选窗或Agent取证贡献，因此不复制进专题目录。

## 12. 阅读建议

高优先级异常检测方法参考；先读§4.1评价协议，再读§3与消融。复现需补充SSD、卷积与范围指标知识。

## 13. 总结可靠性

依据为摘要和HTML方法概览、数据集及结果摘要；未完整精读补充材料、未运行代码。发表状态、完整实现及部署可用性待核实。

## 14. 参考来源

- [arXiv元数据与摘要](https://arxiv.org/abs/2612.03532)，访问2026-12-04。
- [v1 HTML](https://arxiv.org/html/2612.03532v1)，§3目录、§4.1及Table 1。
