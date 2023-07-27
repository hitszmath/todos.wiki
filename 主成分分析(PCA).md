## 主成分分析(PCA)

实际问题中，变量往往很多，且互相有相关性。

人们希望，用较少的变量代替原先较多的变量，并使得这些较少的新变量尽可能保留原有的信息。

这是一种数据降维的方法。

将 $n$ 维的指标降维为 $k$ 维的综合指标，并希望降维后的综合指标两两正交(相互无关)。

设有 $n$ 个样本，$p$ 个指标，样本矩阵 $`X = \begin{pmatrix}X_1 & X_2 & \cdots & X_p\end{pmatrix}`$
希望找到一组新的变量 $`Z = \begin{pmatrix}Z_1 & Z_2 & \cdots Z_m\end{pmatrix}`$，满足：$Z_i$ 是 $X$ 的线性组合，且：

* $Z_i, Z_j$ 正交
* $Z_1$ 是 $X_1,\cdots,X_n$ 的一切线性组合中方差最大的。
* $Z_2$ 是与 $Z_1$ 不相关的一切线性组合中方差最大的。
* 其他以此类推。

PCA 的计算步骤：

* 标准化处理

  * 又是一个全新的处理方法。。。
  * 计算均值 $\overline{x_j}$ 和标准差 $`S_j = \sqrt{\dfrac{\sum \limits _{i=1}^n (x_{ij} - \overline{x_j})^2}{n-1}}`$，计算标准化数据 $X_{ij} = \dfrac{x_{ij} - \overline{x_j}}{S_j}$
* 计算协方差矩阵(样本相关系数矩阵)

  * $`r_{ij} = \dfrac{1}{n-1} \sum \limits _{k=1} ^n (X_{ki} - \overline{X_i})(X_{kj} - \overline{X_i})`$
* 计算 $R$ 的特征值和特征向量

  * 将特征值从大到小排序，对应的有特征向量 $a_1,a_2,\cdots$
* 计算主成分的贡献率及累计贡献率

  * $\alpha_i = \dfrac{\lambda_i}{\sum \lambda_i}$，累计贡献率 $G_i$ 就是贡献率的前缀和。
  * 一般取累计贡献率不超过 $80\%$ 时的特征值、特征向量作为主成分。
  * 第 $i$ 个主成分：$`F_i = a_{1i}X_1 + a_{2i}X_2 + \cdots + a_{pi}X_p  =  X\cdot a_i`$，此时 $a_{ij}$ 是特征向量矩阵的元素。
* 分析主成分代表的意义

  * $F_i$ 线性组合，系数代表某指标 $X_i$ 影响 $F_i$ 的程度。
* 利用主成分的结果进行后续分析。

  * 主成分得分
  * 聚类分析
  * 回归分析

![image](https://github.com/hitszmath/todos/assets/41664195/d651b4fe-eaec-423a-b5cf-f4e1a11ddb38)


一个相对失败的例子，直接给出了相关系数矩阵。

另一个例子就比较可靠了，已经经过我的检验。具体看代码吧。

代码参考 [https://github.com/hitszmath/templates/blob/main/model/PCA.py](https://github.com/hitszmath/templates/blob/main/model/PCA.py)