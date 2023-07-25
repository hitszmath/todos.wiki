## TOPSIS(Technique for Order Preference by Similarity to an Ideal Solution)

逼近理想解排序法，或优劣解距离法。

设有若干个指标 A、B、C……，则：

理想解：最优解，各个属性值达到各备选方案中最好的值。
负理想解：最劣解，各个属性值达到各备选方案中最差的值。

* 基本步骤

  * 原始矩阵正向化

    * 有的指标是越大越好，有的是越小越好。将所有指标类型统一转化为**极大型指标**。
  * 正向矩阵标准化
  * 计算得分并归一化

### 原始矩阵正向化

![image](https://github.com/hitszmath/todos/assets/41664195/7dd1b62b-389c-4493-b794-3dfcd8cc3ec7)

![image](https://github.com/hitszmath/todos/assets/41664195/263e0f98-3c0f-444c-b218-9beb52f6ae05)


极小型指标转化：$`\hat{x} = \max - x`$

中间型指标转化：$`M = \max (|x_i - x_{best}|)$，$\hat{x}_i = 1 - \dfrac{|x_i - x_{best}|}{M}`$

区间性指标转化：最佳区间为 $`[a,b]$，$M = \max(a - \min \{x_i\}, \max\{x_i\} - b)`$：

$$
\hat{x} _i = \begin{cases}
1 - \dfrac{a - x_i}{M} ,x _i < a\\
1,a\le x_i \le b\\
1- \dfrac{x_i - b}{M},x_i > b
\end{cases}
$$

### 正向矩阵标准化

消除不同指标量纲的影响。

每个元素除以其所在列的元素的平方和开根。

$$
z_i = \dfrac{x_i}{\sqrt{\sum x_j^2}}
$$

标准化后，还可以给不同指标加上权重。这里又回到了确定权重的方法，比如层次分析法、熵权法等等。

### 计算得分并归一化

定义最大值 $Z^+ = (Z_1^+,Z_2^+,\cdots) = (\max(Z_{11},Z_{21},\cdots), \cdots)$
同理定义最小值。

记某个对象 $i$ 与最大值的距离为 $D_i^+$，与最小值的距离为 $D_i^-$，则其得分为：

$$
S_i = \dfrac{D_i^-}{D_i^+ + D_i^-}
$$

将得分归一化：

$$
\hat{S_i} = \dfrac{S_i}{\sum S_i}
$$

代码参考：[https://github.com/hitszmath/templates/blob/main/model/TOPSIS.py](https://github.com/hitszmath/templates/blob/main/model/TOPSIS.py)