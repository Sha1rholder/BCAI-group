# Task 3 用历史表现、瞳孔和风险条件预测首屏表现

Paintings和Quotes联合建模。加入当轮风险条件后，Lasso对固定验证集的182条预测与原Task 3逐条相同，RMSE为17.223。训练集的参与者聚类OLS检验中，Risk与瞳孔的系数均未达到5%显著性水平

## 复现

先安装uv，再在仓库根目录同步锁定的依赖，项目开发依赖包含ty和Ruff。分析使用仓库已跟踪的6张行为及生理汇总表。[uv安装说明](https://docs.astral.sh/uv/getting-started/installation/)

```sh
uv sync --locked
uv run --locked src/task3.py
uv run --locked ruff check src/task3.py
uv run --locked ty check src/task3.py
```

结果生成至`output/task3/`，可用`--output`指定其他目录。分析代码见[src/task3.py](../src/task3.py)

## 样本与特征

一个探索周期有两个后续决策屏幕。生理表的`round`为周期号，对应行为表第`2 × cycle − 1`及第`2 × cycle`屏。以行为表第一屏的`performance`为预测目标。按`trueID`、周期、休息分段及实验条件对齐表格，仅保留两项生理数据均有有限`phase=0`值的预测周期。Quotes心率表中有9条探索记录的实验条件与行为表不一致，均位于休息后首轮，因历史重置而没有进入候选样本。[实验流程](../experiment/experiment_guide.md) · [Workshop 6](../experiment/BCAI4%20Workshop%206%20EN.md)

| 模型输入 | 定义 |
| --- | --- |
| `previous_performance` | 同一休息分段内，上一周期第一屏的`performance` |
| `history_mean` | 同一休息分段内，此前所有周期第一屏的`performance`均值 |
| `pupil_explore` | 当前探索阶段的瞳孔中位值，源表已减去该参与者最初10分钟的平均值 |
| `risk` | 行为表记录的当轮风险条件，低风险为0，高风险为1。HL和LH组按休息后的实际条件更新。[Workshop 4.2](../experiment/BCAI4%20Workshop%204.2%20中文.md) |

历史从行为表先计算，再做生理数据筛选，所以此前任何有行为得分的周期都能提供历史，包括各段首轮和缺少生理读数的轮次。两段各自从第2轮产生样本。心率仅用于确定四项任务的共有样本。沿用任务分工中的固定`trueID`名单，全部88人均有入模记录。训练集含303条低风险与354条高风险记录，验证集含107条低风险与75条高风险记录

| 实验 | 数据集 | 人数 | 候选周期 | 缺瞳孔 | 缺心率 | 入模记录 |
| --- | --- | ---: | ---: | ---: | ---: | ---: |
| Paintings | 训练 | 28 | 363 | 2 | 69 | 292 |
| Paintings | 验证 | 8 | 97 | 0 | 11 | 86 |
| Quotes | 训练 | 41 | 373 | 0 | 8 | 365 |
| Quotes | 验证 | 11 | 103 | 0 | 7 | 96 |
| 合计 | 训练 | 69 | 736 | 2 | 77 | 657 |
| 合计 | 验证 | 19 | 200 | 0 | 18 | 182 |

## 训练集交叉验证

按`trueID`做5折`GroupKFold`。所有模型用相同的折，`StandardScaler`只用各折训练部分拟合。Lasso、Ridge和Elastic Net的`alpha`取从10⁻⁴到10⁴的17个等对数间隔值。Elastic Net的`l1_ratio`取0.1、0.5、0.9。对每组特征，按5折RMSE的算术平均值选超参数和模型，随后在全部训练样本上重新拟合

| 模型 | 纯历史 | 历史＋瞳孔 | 历史＋Risk | 历史＋瞳孔＋Risk |
| --- | ---: | ---: | ---: | ---: |
| OLS | 16.7191 | 16.7333 | 16.7437 | 16.7603 |
| Lasso | **16.6703** | **16.6723** | **16.6748** | **16.6768** |
| Ridge | 16.7057 | 16.7206 | 16.7287 | 16.7455 |
| Elastic Net | 16.6863 | 16.6895 | 16.6924 | 16.6956 |

四组特征选出的Lasso均为`alpha=0.316227766`。直接使用上一周期第一屏表现的基准，其5折平均RMSE为20.4539。各模型最优参数与逐折RMSE见`cv_summary.csv`

## 验证集预测增量

| 模型 | RMSE | MAE | R² |
| --- | ---: | ---: | ---: |
| 直接使用上一周期表现 | 20.330 | 15.187 | −0.163 |
| 纯历史Lasso | 17.223 | 14.292 | 0.165 |
| 历史＋瞳孔Lasso | 17.223 | 14.292 | 0.165 |
| 历史＋Risk Lasso | 17.223 | 14.292 | 0.165 |
| 历史＋瞳孔＋Risk Lasso | 17.223 | 14.292 | 0.165 |

含Risk的Task 3 Lasso换回原始特征尺度后，截距为16.897015，`previous_performance`系数为0.034579，`history_mean`系数为0.556789。`risk`和`pupil_explore`系数均被收缩为0

在已有历史和瞳孔的模型上加入Risk，RMSE改善量为0.000。在已有历史和Risk的模型上加入瞳孔，RMSE改善量也为0.000。两项改善的95%百分位区间均为[0.000, 0.000]。区间用按实验分层、以参与者为单位的10,000次配对重采样计算，衡量已拟合模型在验证集上的误差差值。由于逐条预测相同，每次重采样的差值均为0

## Risk与瞳孔的系数显著性

在训练集的657条记录、69名参与者上，单独拟合包含两项历史表现、瞳孔及Risk主效应的OLS。以`trueID`聚类计算CR1稳健标准误，使用自由度68的双侧t检验。95%置信区间为单项区间，两项p值一并做Holm校正

| 因子 | OLS系数 | 95%置信区间 | p值 | Holm校正p值 |
| --- | ---: | ---: | ---: | ---: |
| Risk（高风险相对低风险） | −0.264 | [−3.198, 2.669] | 0.858 | 1.000 |
| 瞳孔（每增加一个源表单位） | 0.007 | [−0.408, 0.422] | 0.973 | 1.000 |

在历史表现和瞳孔相同的条件下，高风险组的首屏表现估计比低风险组低0.264便士，区间同时涵盖得分下降和上升。系数描述的是合并两项实验后的条件关联

## 加载已拟合模型

`task3_risk_model.pkl`包含训练集上拟合的`StandardScaler`和Lasso。输入原始尺度的数据，列顺序为`previous_performance`、`history_mean`、`pupil_explore`、`risk`。在仓库根目录运行以下示例

```sh
uv run --locked python - <<'PY'
import pickle

with open("output/task3/task3_risk_model.pkl", "rb") as model_file:
    model = pickle.load(model_file)

print(model.predict([[40.0, 36.5, 0.8, 1]])[0])
PY
```

## 输出文件

| 文件 | 内容 |
| --- | --- |
| `samples.csv` | 四项任务可共用的周期记录、训练或验证标签、训练折与三类数据 |
| `sample_counts.csv` | 实际人数、候选周期、缺失数与入模记录数 |
| `cv_summary.csv` | 各模型最佳参数、每折RMSE、平均值及标准差 |
| `cv_grid.csv` | 所有候选参数及交叉验证结果 |
| `task3_risk_model.pkl` | 可直接调用`predict`的含Risk模型，包含特征标准化 |
| `task3_model.pkl` | 原三列输入的历史＋瞳孔对照模型 |
| `model_parameters.json` | 四组特征对应模型的超参数、原尺度截距与系数 |
| `validation_metrics.csv` | 固定验证集RMSE、MAE与R² |
| `validation_comparison.csv` | 同样本Risk及瞳孔的RMSE增量与配对区间 |
| `validation_predictions.csv` | 每条验证记录的`trueID`、周期、屏幕、Risk、实际值和五组预测值 |
| `coefficient_tests.csv` | Risk和瞳孔的OLS系数、聚类标准误、置信区间与p值 |
