## 熵权法(EWM)(Entropy Weight Method)

熵权法是用于解决确定权重时主观性强的问题的一个算法。

用熵值判断某个指标的离散程度，离散程度越大，权重越大。

* 基本步骤

  * 数据标准化

    * $z_i = \dfrac{x_i}{\sqrt{\sum x_j^2}}$
    * 若存在负数，则 $\hat{z} = \dfrac{x - \min \{x_{1j},x_{2j},\cdots,x_{nj}\}}{\max\{x_{1j},x_{2j},\cdots,x_{nj}\} - \min \{x_{1j},x_{2j},\cdots,x_{nj}\}}$，即关于值域归一化。
  * 计算指标占比

    * $`p_{ij} = \dfrac{z_{ij}}{\sum _{i=1}^n z_{ij}}`$，即归一化。
  * 计算熵权

    * $`e_j = - \dfrac{1}{\ln n} \sum \limits _{i=1}^n p_{ij} \ln (p_{ij})$，$j=1,2,\cdots,m$. 若 $p_{ij}=0$，一般令 $p_{ij} \ln (p_{ij}) =0`$
    * $d_j = 1 - e_j$
    * $W_j = \dfrac{d_j}{\sum \limits _{j=1}^m d_j}$

代码实现参考 [https://github.com/hitszmath/templates/blob/main/model/EWM.py](https://github.com/hitszmath/templates/blob/main/model/EWM.py)