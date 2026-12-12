## 题面

> [中文第 7 卷 · §42 · 第 4 题 · 原书 PDF 第 206 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s42-problems.tex)

试求静止向列相液晶中温度振动的色散关系。平衡指向矢 $\boldsymbol n_0$ 简记为 $\boldsymbol n$。

## 解答

### 解题思路

温度扰动靠热传导弛豫。向列相沿指向矢和垂直于指向矢的导热系数不同，因此先写出热流与温度梯度的张量关系，再代入平面波，求出给定传播方向上的衰减率。

### 从热量守恒求色散关系

设液晶的平衡温度均匀，$\rho$ 为质量密度，$c_p$ 为单位质量的定压热容。在线性、不可压缩近似下，温度扰动 $\delta T$ 满足热量守恒和傅里叶定律

$$
\rho c_p\frac{\partial \delta T}{\partial t}=-\partial_i q_i,
\qquad
q_i=-\varkappa_{ij}\partial_j\delta T.
$$

黏性耗散产生的热量是扰动的二阶量。平衡温度梯度为零，因而指向矢扰动引起的 $\varkappa_{ij}$ 变化与温度梯度相乘后也属于二阶，可以在线性方程中取平衡态的导热张量。定义热扩散张量

$$
\chi_{ij}=\frac{\varkappa_{ij}}{\rho c_p}
=\chi_\parallel n_i n_j+\chi_\perp(\delta_{ij}-n_i n_j),
$$

其中 $\chi_\parallel$ 和 $\chi_\perp$ 分别是平行和垂直于指向矢的热扩散系数，$\delta_{ij}$ 是克罗内克符号。于是

$$
\frac{\partial\delta T}{\partial t}
=\chi_{ij}\partial_i\partial_j\delta T.
$$

取 $\delta T\propto \exp(\mathrm i\boldsymbol k\cdot\boldsymbol r-\mathrm i\omega t)$，令 $\theta$ 为波矢 $\boldsymbol k$ 与指向矢 $\boldsymbol n$ 的夹角。由 $n_i n_j k_i k_j=k^2\cos^2\theta$ 得

$$
\boxed{\mathrm i\omega
=k^2\bigl(\chi_\parallel\cos^2\theta+\chi_\perp\sin^2\theta\bigr).}
$$

因此频率为纯虚数。热扩散系数为正时，$\omega$ 的虚部为负，温度振幅随时间指数衰减。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:对不可压缩向列相液晶的方程(40.8)作与对普通液体情况完全一样的变换(参见本教程第六卷§50),导出方程

$$
\frac {\partial T}{\partial t} = \chi_ {i k} \partial_ {i} \partial_ {k} T, \quad \chi_ {i k} = \frac {\varkappa_ {i k}}{\rho c _ {p}} = \chi_ {\parallel} n _ {i} n _ {k} + \chi_ {\perp} (\delta_ {i k} - n _ {i} n _ {k}),
$$

$\varkappa_{ik}$ 由式(40.10)给出. 对于 $\delta T \propto \exp(i\boldsymbol{k} \cdot \boldsymbol{r} - i\omega t)$ 的温度振动, 我们求得色散关系

$$
\mathrm{i} \omega = k ^ {2} (\chi_ {\parallel} \cos^ {2} \theta + \chi_ {\perp} \sin^ {2} \theta).
$$

---
