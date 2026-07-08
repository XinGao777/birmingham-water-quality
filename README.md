# Birmingham River Water Quality — Intervention Prioritisation 💧

**Prioritising river monitoring sites for targeted water quality intervention**
**为伯明翰河流监测点排定水质干预优先级**

---

## Overview / 项目概述

UK local authorities have limited resources and **cannot intervene equally across all river monitoring sites**. This project uses Environment Agency data to identify *which Birmingham river sites need attention most*, and tests whether routine indicators can **predict high-concern water quality events** — enabling a shift from reactive to proactive environmental management.

英国地方政府资源有限，**无法对所有河流监测点平均投入**。本项目利用英国环境署数据，识别伯明翰**最需要干预的河流监测点**，并验证能否用常规指标**预测高风险水质事件**，从而将环境管理从"被动应对"转向"主动预防"。

**Data source / 数据来源:** [UK Government Environment Agency — Water Quality Data](https://environment.data.gov.uk/water-quality/view/landing) (480 observations across Birmingham monitoring sites) / 英国政府环境署水质数据（伯明翰监测点 480 条观测）。

---

## Approach / 方法

The methodology has two components / 方法分为两部分：

**1. Multi-Indicator Risk Prioritisation / 多指标风险排序**
Indicators use different units, so each was **scaled to 0–1**. A **"Low Oxygen Risk"** metric was engineered by *reverse-scaling* dissolved oxygen, so all indicators point the same way (higher = worse). Averaging them yields an **Overall Relative Risk Score** to rank each site.

各指标单位不同，因此统一缩放到 0–1。通过**反向缩放**溶解氧构造"低氧风险"指标，使所有指标方向一致（越高越差），再取平均得到**综合相对风险评分**用于排序。

**2. Predictive Modelling / 预测建模**
A **Decision Tree Classifier** predicts whether a sample is "High Concern" (characterised by low dissolved oxygen), using only routine indicators like temperature, conductivity, and pH.

用**决策树分类器**，仅凭温度、电导率、pH 等常规指标，预测水样是否属于"高风险"（以低溶解氧为特征）。

---

## Key Findings / 核心发现

| Site / 监测点 | Risk Score | Priority Rank |
|---|---|---|
| **RIVER REA – BRISTOL ROAD SOUTH** | **0.857** | 🥇 1 |
| RIVER REA – DOG POOL LANE | 0.572 | 2 |
| LANGLEY BROOK – DORDON ROAD | 0.505 | 3 |
| RIVER REA – CANNON HILL PARK | 0.482 | 4 |
| RSN0662 PLANTS BROOK SUTTON PARK | 0.000 | 5 |

- **Highest-priority site**: RIVER REA – BRISTOL ROAD SOUTH — consistently weak across dimensions, with the lowest dissolved oxygen (severe ecological stress). / 最高优先级站点在多个维度持续表现不佳，溶解氧最低。
- **Different pollution profiles**: Langley Brook stood out for high nitrate & conductivity, hinting at agricultural run-off or effluent — a single indicator is insufficient. / 不同站点污染特征不同，单一指标不足以评估。
- **Predictive model**: Decision Tree reached **87.5% accuracy, F1 = 0.80**, classifying nearly all high-concern samples from routine indicators alone. / 决策树模型准确率 87.5%、F1 = 0.80。

---

## Business Value / 商业价值

1. **Targeted intervention / 精准干预**: Direct audit resources first to Bristol Road South; investigate Langley Brook's nitrate sources next. / 优先审计最高风险站点，其次排查硝酸盐来源。
2. **Early-warning system / 预警系统**: Feed easily obtained metrics (pH, conductivity) into the model to predict oxygen-depletion events *before* they turn critical. / 用易获取指标预测缺氧事件，防患于未然。

---

## Tech Stack / 技术栈

`Python` · `pandas` · `NumPy` · `scikit-learn` · `matplotlib` · `seaborn`

---

## How to Run / 运行方法

```bash
# 1. Install dependencies / 安装依赖
pip install -r requirements.txt

# 2. Open the notebook / 打开 notebook
jupyter notebook Birmingham_Water_Quality.ipynb
```

> The dataset (`birmingham_observations_csv.csv`) is included in this repo. / 数据集已包含在仓库中。

---

## Limitations / 局限

Missing indicator data at some sites (e.g. Merrits Brook) limited comparison scope. Future work should ensure consistent coverage of core indicators and add contextual data (rainfall, land use) to strengthen the model.

部分站点指标缺失限制了比较范围；未来应保证核心指标覆盖一致，并引入降雨、土地利用等背景数据以增强模型。

---

*A data science project supporting evidence-based environmental management · 支持循证环境管理的数据科学项目*
