## 灰色关联分析(GRA)(Grey Relation Analysis)

灰色关联度分析是一种多因素统计分析的方法，弥补了采用数理统计方法作系统分析导致的缺憾。

对于样本量多少、样本有无规律都同样适用。

母序列：反应系统行为特征的序列，类似于因变量。记为 $`Y = \begin{pmatrix}y_1 & y_2 & \cdots & y_n\end{pmatrix}^T`$.

子序列：影响系统行为的因素组成的数据序列，类似于自变量。记为 $`X = \begin{pmatrix}x_{11} & x_{12} & \cdots & x_{1m} \\x_{21} & x_{22} & \cdots & x_{2m} \\\vdots & \vdots & \ddots & \vdots \\x_{n1} & x_{n2} & \cdots & x_{nm}\end{pmatrix}`$.

数据预处理：去量纲，并统一到近似的范围内。先求出每个指标的均值，再用指标中的元素除以其均值。

计算灰色关联系数：
首先计算两极最小差和两极最大差，分别记为 $a,b$
两极最小差：子序列的某个列向量与母序列的差的最小值，每个列向量都对应一个如此的最小值，在所有最小值中的最小值。(其实似乎就是全局最小值啊)

构造 $`\xi_i(k) = \dfrac{a + \rho b}{|x_o(k) - x_i(k)| + \rho b}`$，其中 $`\rho`$ 为分辨系数，一般取 $`0.5`$.

计算关联度：$`r_i = \dfrac{1}{n} \sum \limits _{k=1} ^n \xi_i(k)`$

例子：

![image](https://github.com/hitszmath/todos/assets/41664195/457c31d7-6e89-4db7-8d3e-c89127e70514)


判断工业产值和农业产值哪个对国民生产总值的影响更大。

定义母序列为国民生产总值，工业产值、农业产值为子序列。

![image](https://github.com/hitszmath/todos/assets/41664195/acf4c2ca-6c33-4c9e-86e2-271dc4ae767e)

![image](https://github.com/hitszmath/todos/assets/41664195/624e4c53-44ad-4566-bb0b-74ba5d6230a9)

