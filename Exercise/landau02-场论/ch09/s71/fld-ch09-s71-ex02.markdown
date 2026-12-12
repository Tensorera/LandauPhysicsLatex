## 题面

> [中文第 2 卷 · §71 · 第 2 题 · 原书 PDF 第 226 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s71-problems.tex)

一个由带电粒子组成的体系正在作稳定的有界运动。求它因向外辐射而受到的总反冲力，采用高斯单位制，并保留电偶极场与电四极场、磁偶极场的干涉所给出的首项。

原题脚注指出，总反冲比洛伦兹辐射摩擦力高一个 $1/c$ 阶次。对于电中性体系，洛伦兹辐射摩擦力作用于各粒子的贡献之和为零。

## 解答

### 解题思路

沿 $\mathbf n$ 传播的辐射每带走一份能量，就带走该能量除以 $c$ 的动量。求净反冲时须将角分布乘以 $\mathbf n$ 再积分，纯电偶极项因前后对称而抵消，故应计算它和下一阶多极场的交叉项。

### 辐射场与动量通量

取半径为 $R$ 的大球，$\mathbf n$ 为外法线，远区场在推迟时间 $t-R/c$ 处计算。采用下列多极矩定义：

$$
\mathbf d=\sum_a e_a\mathbf r_a,\qquad
D_{ij}=\sum_a e_a(3x_{ai}x_{aj}-r_a^2\delta_{ij}),\qquad
\boldsymbol{\mathfrak m}=\frac1{2c}\sum_a e_a\mathbf r_a\times\mathbf v_a.
$$

记 $\mathbf a=\ddot{\mathbf d}$、$T_{ij}=\dddot D_{ij}$、$\mathbf b=\ddot{\boldsymbol{\mathfrak m}}$，并用 $\mathbf b_\perp=\mathbf b-\mathbf n(\mathbf n\cdot\mathbf b)$ 表示横向投影。高斯单位制下，远区磁场保留到所需阶次为

$$
\mathbf H=\frac{1}{c^2R}
\left[\mathbf a\times\mathbf n+
\frac{(T\mathbf n)\times\mathbf n}{6c}-\mathbf b_\perp\right].
$$

这些系数可从推迟矢势的一阶展开得到。写 $S_{ij}=\sum_a e_a v_{ai}x_{aj}$，它的对称部分等于 $\tfrac12\,\mathrm d(\sum_a e_a x_{ai}x_{aj})/\mathrm dt$，反对称部分与 $n_j$ 缩并后为 $c(\boldsymbol{\mathfrak m}\times\mathbf n)_i$。展开式中的一阶项是 $\dot S_{ij}n_j/(c^2R)$。再用远区关系 $\mathbf H=-\mathbf n\times\dot{\mathbf A}/c$，对称部分的迹被横向投影消去，无迹部分给出 $T\mathbf n/(6c)$ 对应的项，反对称部分给出 $-\mathbf b_\perp$。

横波的径向能流密度为 $cH^2/(4\pi)$，故辐射反冲为向外动量通量的负值

$$
\mathbf F=-\frac{R^2}{4\pi}\int H^2\mathbf n\,\mathrm d\Omega.
$$

这里求的是辐射带走动量所对应的反冲。若把它和体系粒子机械动量的变化率比较，还要计入近区束缚场动量的变化。稳定有界运动中，这一全时间导数在长期平均下为零，周期运动时也可直接取一周期平均。

### 两个干涉项的球面积分

纯电偶极项 $|\mathbf a\times\mathbf n|^2$ 在 $\mathbf n\to-\mathbf n$ 时为偶函数，乘以 $\mathbf n$ 后积分为零。保留电偶极场与其余两项的交叉项。利用

$$
\begin{aligned}
(\mathbf a\times\mathbf n)\cdot[(T\mathbf n)\times\mathbf n]
&=a_jT_{jk}n_k-(\mathbf a\cdot\mathbf n)(n_jT_{jk}n_k),\\
(\mathbf a\times\mathbf n)\cdot(-\mathbf b_\perp)
&=\mathbf n\cdot(\mathbf a\times\mathbf b),
\end{aligned}
$$

只需用到二阶和四阶的方向平均。令 $\langle\cdot\rangle_\Omega$ 表示除以 $4\pi$ 的球面平均，则

$$
\langle n_i n_j\rangle_\Omega=\frac{\delta_{ij}}{3},\qquad
\langle n_i n_j n_k n_l\rangle_\Omega
=\frac{\delta_{ij}\delta_{kl}+\delta_{ik}\delta_{jl}+\delta_{il}\delta_{jk}}{15}.
$$

$T$ 是对称无迹张量，因此电四极干涉项乘以 $n_i$ 后的平均为

$$
\frac{T_{ij}a_j}{3}-\frac{2T_{ij}a_j}{15}
=\frac{T_{ij}a_j}{5}.
$$

电偶极与磁偶极干涉项乘以 $n_i$ 后的平均为 $(\mathbf a\times\mathbf b)_i/3$。计入平方展开中的因子 $2$，得到

$$
\boxed{
F_i=-\frac{1}{c^4}
\left[
\frac{1}{15c}\dddot D_{ij}\ddot d_j
+\frac23(\ddot{\mathbf d}\times\ddot{\boldsymbol{\mathfrak m}})_i
\right].
}
$$

磁偶极矩的定义本身含 $1/c$，所以方括号里的两项处于同一近似阶次。洛伦兹辐射摩擦力的领先项在各粒子上与 $e_a\dddot{\mathbf d}$ 成正比，对电中性体系求和为零。上式的非零反冲来自两种干涉造成的辐射动量前后不对称。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解：要求的力 F 可以通过计算体系在单位时间内的动量损失获得，这个损失就是由体系辐射的电磁波所带走的动量流：

$$
F _ {\alpha} = \oint \sigma_ {\alpha \beta} \mathrm{d} f _ {\beta} = \int \sigma_ {\alpha \beta} n _ {\beta} R _ {0} ^ {2} \mathrm{d} o;
$$

积分对半径为 $R_0$ 的大球进行。应力张量由（33.3）式给定，场 $\pmb{E}$ 和 $\pmb{H}$ 由(71.4)给出。鉴于这些场是横场，积分化为

$$
\boldsymbol {F} = - \frac {1}{8 \pi} \int 2 H ^ {2} \boldsymbol {n} R _ {0} ^ {2} \mathrm{d} o.
$$

用本节第一个脚注中的公式对 n 的方向作平均（那里 n 的奇数分量的积为零）. 结果是： $^{①}$

$$
F _ {\alpha} = - \frac {1}{c ^ {4}} \left\{\frac {1}{1 5 c} \stackrel {\dots} {D} _ {\alpha \beta} \ddot {d} _ {\beta} + \frac {2}{3} (\ddot {\pmb {d}} \times \ddot {\mathfrak {m}}) _ {\alpha} \right\}.
$$

原书脚注

① 我们指出，这个力比洛伦兹摩擦力（§75）高 $1 / c$ 级。后者对总反冲力没有贡献：作用在电中性体系的粒子上的力（75.5）之和为零。

---
