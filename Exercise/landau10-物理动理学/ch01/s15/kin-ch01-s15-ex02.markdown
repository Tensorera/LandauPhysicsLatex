## 题面

> [中文第 10 卷 · §15 · 第 2 题 · 原书 PDF 第 69 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 2 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

一个半径为 $R$ 的球在原先静止的高度稀薄气体中以速度 $\boldsymbol V$ 运动。用本节自由分子近似下的线性表面力系数 $\delta$ 和 $\theta$，求作用在球上的总阻力。球面条件均匀，$R$ 远小于气体的平均自由程，$|\boldsymbol V|$ 远小于分子热速率。$\delta$ 和 $\theta$ 分别给出单位面积上由法向和切向相对速度引起的力。

## 解答

### 解题思路

先在每个球面元上把 $\boldsymbol V$ 分解为法向和切向分量，再对两种阻力分别积分。由于球面对任意方向都等价，法向投影只需计算一个球面平均。

### 对球面积分

设 $\boldsymbol n$ 为球面的外法向，$\mathrm dS$ 为面积元。在球的参考系中，来流速度为 $-\boldsymbol V$，故局部速度引起的力为

$$
\mathrm d\boldsymbol F
=-\left\{\delta(\boldsymbol V\cdot\boldsymbol n)\boldsymbol n
+\theta\left[\boldsymbol V-(\boldsymbol V\cdot\boldsymbol n)\boldsymbol n\right]\right\}\mathrm dS.
$$

均匀的静压以及均匀温差造成的法向力都正比于 $\boldsymbol n\,\mathrm dS$，在整个球面上的积分为零。由旋转对称性，$\int n_i n_j\,\mathrm dS$ 的非对角元为零，三个对角元相等，其和为 $\int|\boldsymbol n|^2\,\mathrm dS=4\pi R^2$。于是

$$
\int(\boldsymbol V\cdot\boldsymbol n)\boldsymbol n\,\mathrm dS
=\frac{4\pi R^2}{3}\boldsymbol V,
\qquad
\int\!\left[\boldsymbol V-(\boldsymbol V\cdot\boldsymbol n)\boldsymbol n\right]\mathrm dS
=\frac{8\pi R^2}{3}\boldsymbol V.
$$

总阻力为

$$
\boxed{\boldsymbol F=-\frac{4\pi R^2}{3}(\delta+2\theta)\boldsymbol V.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The total resistance to the motion of the sphere is

$$
\mathbf {F} = - (4 \pi / 3) \mathbf {V} R ^ {2} (\delta + 2 \theta).
$$

---
