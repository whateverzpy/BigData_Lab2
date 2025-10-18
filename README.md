# 大数据导论 - 2025秋季学期实验二

本项目是“大数据导论”课程的第二次实验，旨在通过两个实际任务，加深对机器学习核心概念的理解和实践能力。

## 目录结构

```
.
├── Task1.ipynb               # 任务一：泰坦尼克号生存预测
├── Task2.ipynb               # 任务二：从零实现CART回归树
├── cart_regression_tree.json # 任务二生成的决策树模型
├── data/
│   ├── train.csv             # 任务一训练数据
│   ├── test.csv              # 任务一测试数据
│   └── CaliforniaHousing/    # 任务二数据目录
│       ├── cal_housing.data
│       └── cal_housing.domain
└── README.md                 # 项目说明
```

---

## 任务一：泰坦尼克号生存预测

此任务是一个经典的二分类问题。

- **目标**: 基于乘客的个人信息（如年龄、性别、船舱等级等）预测其是否在泰坦尼克号沉船事件中生还。
- **数据**: 使用了 Kaggle 著名的“Titanic”数据集，分别位于 [`data/train.csv`](data/train.csv) 和 [`data/test.csv`](data/test.csv)。
- **实现**: 详细的实现步骤、数据分析和模型构建过程请参见 Jupyter Notebook 文件 [Task1.ipynb](Task1.ipynb)。

---

## 任务二：从零实现CART回归树并预测加州房价

此任务要求不使用现有机器学习框架（如 scikit-learn）的决策树模型，从零开始手动实现一个 CART (Classification and Regression Tree) 回归树。

- **目标**:
    1. 理解并实现 CART 回归树的核心算法，包括：
        - 基于最小化平方误差和（SSE）的最佳切分点选择。
        - 递归构建决策树。
    2. 使用实现的模型预测加州房价。
- **数据**: 使用加州住房数据集，位于 `data/CaliforniaHousing/` 目录下。
- **实现**:
  - 核心算法实现在 [Task2.ipynb](Task2.ipynb) 中。
  - 关键函数包括：
    - `build_decision_tree`: 递归构建决策树。
    - `choose_best_split`: 选择最优分裂特征和阈值。
    - `predict`: 使用训练好的模型进行预测。
  - 训练完成的决策树模型会被保存为 [`cart_regression_tree.json`](cart_regression_tree.json)。
  - 最终会对模型的性能进行评估，计算 MSE、RMSE、MAE 和 R² 等指标。
- **运行**: 直接运行 [Task2.ipynb](Task2.ipynb) 中的所有单元格即可完成模型的训练、保存、加载和评估。
