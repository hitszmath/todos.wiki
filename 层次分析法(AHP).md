## 归一化(Normalization)

多个指标范围不同时，可以采用归一化，将值域限制在 $[0,1]$ 之间。

归一化的方法有许多种。

### 和占比归一化

自己瞎起的名字。

例如：A、B、C 三个指标：

|A|B|C|
| ------| ---| -----|
|1000|2|0.1|
|2000|3|0.2|
|3000|4|0.3|

则可归一化：$`\dfrac{1000}{1000 + 2000 + 3000}$，$\dfrac{2000}{1000 + 2000 + 3000}$，$\dfrac{3000}{1000 + 2000 + 3000}`$，其他同理。

|A|B|C|
| -----| -----| -----|
|1/6|2/9|1/6|
|1/3|1/3|1/3|
|1/2|4/9|1/2|

## 层次分析法(AHP) (**Analytic Hierarchy Process)**

多指标综合评价。

* 三个层次

  * 目标层

    * 只有一个元素，预定目标、理想结果。
  * 准则层

    * 用于评价的准则指标。
  * 方案层

    * 可以选择的方案。

![image](https://github.com/hitszmath/todos/assets/41664195/caad6ba8-1f1d-4b30-aa76-93833f110889)


微博之星的例子：

![image](https://github.com/hitszmath/todos/assets/41664195/5ca435b0-1de8-4760-84af-48a1fc99ddc5)


判断矩阵(Judgment Matrix)：$`a_{ij}`$ 代表指标 $i$ 相对于指标 $j$ 的重要程度，即 $`a_{ij} = \dfrac{i 的重要程度}{j 的重要程度}`$.  
显然有 $`a_{ij} \times a_{ji} = 1`$.

![image](https://github.com/hitszmath/todos/assets/41664195/4aac4f19-7072-4cff-86dc-c4ee7f73f6ea)


### 一致性检验(Consistency Check)

根据重要程度定义，理当有 $`a_{ij} = a_{ik} \times a_{kj}`$，但实际情况并不一定符合。  
满足条件的判断矩阵称为**一致矩阵**，一致矩阵的各行、各列成比例。

![image](https://github.com/hitszmath/todos/assets/41664195/bd368d96-96b9-4560-adb8-8fe85f3897d3)


若不满足，则可能存在矛盾。例如重要程度上 A>B，B>C，C>A 的矛盾情况出现。

一致性检验就是检验构造的判断矩阵与一致矩阵是否有太大差别。

* 一致性检验步骤

  * 求出判断矩阵的最大特征值模长，一致性指标 $`CI = \dfrac{\lambda _{\max} - n}{n-1}`$，其中 $n$ 为矩阵维数。
  * 查找对应的平均随机一致性指标 $RI$.  
    (由蒙特卡洛法抽样得到)    
![image](https://github.com/hitszmath/todos/assets/41664195/c2ccd5cb-6050-4e5c-ad53-89db3f053e17)
    若 $`n>10`$ 可考虑建立二级指标体系，或使用模糊综合评价模型。
  * 计算一致性比例 $`CR = \dfrac{CI}{RI} \begin{cases}0, 判断矩阵为一致矩阵\\< 0.1, 判断矩阵一致\\\ge 0.1判断矩阵不一致\end{cases}`$

### 求权重(Calc Weight)

* 求权重

  * 算术平均法求权重

    * 将判断矩阵按列归一化。
    * 将归一化的各列相加得到列向量。
    * 每个元素除以 $n$ 即可得到权重向量。
  * 几何平均法求权重

    * 计算每行元素的几何平均值，得到一个列向量。
    * 对该列向量归一化即可。
  * 特征值法求权重

    * 求出判断矩阵最大特征值对应的特征向量。
    * 对特征向量归一化即可得到权重。


参考 [https://github.com/hitszmath/templates/blob/main/model/AHP.py](https://github.com/hitszmath/templates/blob/main/model/AHP.py)
