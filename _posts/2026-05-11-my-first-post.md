---
layout: post
title: "马氏距离与欧氏距离：两种距离度量方法的深入解析"
date: 2026-05-11 10:00:00
categories: [机器学习, 数学基础]
tags: [距离度量, 欧氏距离, 马氏距离, 数据分析]
---

## 引言

在机器学习和数据分析领域，距离度量是一项基础且重要的技术。它在聚类分析、分类算法、异常检测等多个场景中发挥着关键作用。本文将深入探讨两种常用的距离度量方法：**欧氏距离**和**马氏距离**，分析它们的计算原理、适用场景及优缺点。

---

## 一、欧氏距离（Euclidean Distance）

### 1.1 定义与公式

欧氏距离是最常见的距离度量方法，它衡量的是多维空间中两个点之间的直线距离。

**二维空间中的欧氏距离公式：**

$$d(p, q) = \sqrt{(q_1 - p_1)^2 + (q_2 - p_2)^2}$$

**n维空间中的欧氏距离公式：**

$$d(p, q) = \sqrt{\sum_{i=1}^{n} (q_i - p_i)^2}$$

其中，$p = (p_1, p_2, \ldots, p_n)$ 和 $q = (q_1, q_2, \ldots, q_n)$ 是n维空间中的两个点。

### 1.2 几何意义

欧氏距离的几何意义非常直观，它代表了两点之间的最短路径。

![欧氏距离几何示意图](/assets/images/1.png)

### 1.3 代码实现

```python
import numpy as np

def euclidean_distance(p, q):
    """计算欧氏距离"""
    p = np.array(p)
    q = np.array(q)
    return np.sqrt(np.sum((p - q) ** 2))

# 示例
point1 = [1, 2, 3]
point2 = [4, 5, 6]
distance = euclidean_distance(point1, point2)
print(f"欧氏距离: {distance:.2f}")  # 输出: 5.20
```

---

## 二、马氏距离（Mahalanobis Distance）

### 2.1 定义与公式

马氏距离是由印度统计学家P. C. Mahalanobis提出的，它考虑了数据的协方差结构。

**马氏距离公式：**

$$D_M(p, q) = \sqrt{(p - q)^T \Sigma^{-1} (p - q)}$$

其中：
- $p = (p_1, p_2, \ldots, p_n)$ 和 $q = (q_1, q_2, \ldots, q_n)$ 是n维空间中的两个数据点
- $\Sigma$ 是数据的协方差矩阵，描述了各维度之间的相关性
- $\Sigma^{-1}$ 是协方差矩阵的逆矩阵

### 2.2 几何意义

马氏距离考虑了数据的分布特性，当数据存在相关性时，它能给出更合理的距离度量。

![马氏距离几何示意图](/assets/images/683615-20181126115017492-1497527766.png)

### 2.3 代码实现

```python
import numpy as np

def mahalanobis_distance(p, q, cov_matrix):
    """计算马氏距离"""
    p = np.array(p)
    q = np.array(q)
    diff = p - q
    cov_inv = np.linalg.inv(cov_matrix)
    return np.sqrt(diff @ cov_inv @ diff.T)

# 示例
data = np.array([[1, 2], [3, 4], [5, 6], [7, 8]])
cov_matrix = np.cov(data.T)
point1 = [2, 3]
point2 = [6, 7]
distance = mahalanobis_distance(point1, point2, cov_matrix)
print(f"马氏距离: {distance:.2f}")
```

---

## 三、欧氏距离与马氏距离的对比

### 3.1 特性对比表

| 特性 | 欧氏距离 | 马氏距离 |
|------|----------|----------|
| **考虑变量相关性** | ❌ 不考虑 | ✅ 考虑 |
| **单位敏感性** | ✅ 受量纲影响 | ❌ 无量纲 |
| **协方差矩阵** | 单位矩阵 | 数据协方差矩阵 |
| **计算复杂度** | 低 | 高（需计算逆矩阵） |
| **适用场景** | 各维度独立、量纲一致 | 数据存在相关性、量纲不一致 |

### 3.2 适用场景分析

**欧氏距离适用于：**
- 数据各维度相互独立
- 各特征具有相同量纲
- 简单的距离度量需求

**马氏距离适用于：**
- 数据各维度存在相关性
- 不同特征具有不同量纲
- 需要消除量纲影响的场景
- 异常检测和分类任务

---

## 四、实际应用案例

### 4.1 案例：鸢尾花数据集分类

```python
from sklearn.datasets import load_iris
from sklearn.neighbors import KNeighborsClassifier

# 加载数据集
iris = load_iris()
X = iris.data
y = iris.target

# 使用欧氏距离的KNN
knn_euclidean = KNeighborsClassifier(metric='euclidean')
knn_euclidean.fit(X, y)

# 使用马氏距离的KNN
knn_mahalanobis = KNeighborsClassifier(metric='mahalanobis', 
                                        metric_params={'V': np.cov(X.T)})
knn_mahalanobis.fit(X, y)
```

### 4.2 案例：异常检测

马氏距离在异常检测中非常有效，因为它能考虑数据的整体分布：

```python
def detect_outliers(data, threshold=3):
    """使用马氏距离检测异常值"""
    mean = np.mean(data, axis=0)
    cov = np.cov(data.T)
    distances = []
    
    for point in data:
        diff = point - mean
        distance = np.sqrt(diff @ np.linalg.inv(cov) @ diff.T)
        distances.append(distance)
    
    outliers = np.where(np.array(distances) > threshold)[0]
    return outliers
```

---

## 五、总结

### 5.1 核心要点

| 距离类型 | 核心特点 | 适用场景 |
|----------|----------|----------|
| **欧氏距离** | 简单直观，不考虑数据分布 | 基础距离度量、维度独立的数据 |
| **马氏距离** | 考虑协方差结构，无量纲 | 数据存在相关性、量纲不一致的场景 |

### 5.2 选择建议

1. **优先使用欧氏距离**：当数据维度独立、量纲一致时
2. **考虑马氏距离**：当数据存在明显相关性或量纲差异较大时
3. **实践验证**：在实际项目中，可以同时尝试两种方法，选择效果更好的

---

## 参考文献

1. Mahalanobis, P. C. (1936). "On the generalized distance in statistics". Proceedings of the National Institute of Sciences of India.
2. Deza, M. M., & Deza, E. (2009). *Encyclopedia of Distances*. Springer.
3. sklearn官方文档：[距离度量](https://scikit-learn.org/stable/modules/generated/sklearn.metrics.pairwise.distance_metrics.html)

---

*欢迎在评论区分享你的想法和应用经验！*

---

**作者**: 朱瑞彭、王耀、张少澎、臧英博、张浩桐 

**日期**: 2026年5月11日  
**版权**: 本文采用 CC BY-NC-SA 4.0 许可协议
