## 题面

> [中文第 8 卷 · §96 · 第 1 题 · 原书 PDF 第 429 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s96-problems.tex) / [英文第 8 卷 · §96 · 第 1 题 · 原书 PDF 第 347 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch11-ex-s96-problems.tex)

设介质是非磁性的，$\mu_{ik}=\delta_{ik}$。记 $\eta_{\alpha\beta}\equiv(\varepsilon^{-1})_{\alpha\beta}$，其中 $\varepsilon^{-1}$ 是介电张量的逆，$\alpha,\beta=1,2$ 标记垂直于波法线的两个方向。假定该逆张量存在，试用 $\eta_{\alpha\beta}$ 的分量表示波阻抗张量 $\zeta_{\alpha\beta}$ 的分量。

## 解答

### 解题思路

对非磁性介质，横向波阻抗张量是横向逆介电张量的矩阵平方根。用二阶矩阵的凯莱–哈密顿定理，可把 $\zeta^2=\eta$ 化成关于 $\zeta$ 的一次关系，再用行列式和迹确定公式中的两个标量。

### 由平面波方程建立矩阵平方根关系

在高斯单位制下，设波矢为 $(\omega/c)N\boldsymbol n$，$N$ 为折射率，$\boldsymbol n$ 为波法线。用 $\boldsymbol F=\boldsymbol H\times\boldsymbol n$ 表示旋转到电场方向的横向磁场，并以 $\boldsymbol E_t=\zeta\boldsymbol F$ 定义波阻抗。对非磁性介质，平面波的麦克斯韦方程给出

$$
\boldsymbol H=N\boldsymbol n\times\boldsymbol E,
\qquad
\boldsymbol D=N\boldsymbol F.
$$

因此 $\boldsymbol F=N\boldsymbol E_t$。另一方面，$\boldsymbol D$ 为横向矢量，从 $\boldsymbol E=\varepsilon^{-1}\boldsymbol D$ 取横向分量，得 $\boldsymbol E_t=N\eta\boldsymbol F$。在每个传播本征模上，$\zeta$ 的本征值为 $1/N$，$\eta$ 的本征值为 $1/N^2$。相应的矩阵关系是

$$
\zeta_{\alpha\gamma}\zeta_{\gamma\beta}
=\eta_{\alpha\beta},
\qquad \gamma=1,2\ \text{求和}.
$$

### 用迹和行列式求各分量

设 $\xi=\operatorname{tr}\zeta$、$d=\det\zeta$，$\mathbf 1_2$ 为二维单位矩阵。凯莱–哈密顿定理给出

$$
\zeta^2-\xi\zeta+d\mathbf 1_2=0,
\qquad
\xi\zeta=\eta+d\mathbf 1_2.
$$

对 $\zeta^2=\eta$ 取行列式，对第二式取迹，分别得到

$$
d^2=\eta_{11}\eta_{22}-\eta_{12}\eta_{21},
\qquad
\xi^2=\eta_{11}+\eta_{22}+2d.
$$

于是当 $\xi\ne0$ 时，各分量为

$$
\boxed{
\begin{aligned}
\zeta_{11}&=\frac{\eta_{11}+d}{\xi},
&\qquad \zeta_{12}&=\frac{\eta_{12}}{\xi},\\
\zeta_{21}&=\frac{\eta_{21}}{\xi},
&\qquad \zeta_{22}&=\frac{\eta_{22}+d}{\xi},
\\[2pt]
d&=\pm\sqrt{\eta_{11}\eta_{22}-\eta_{12}\eta_{21}},
&\qquad \xi^2&=\eta_{11}+\eta_{22}+2d.
\end{aligned}}
$$

两个对角分量和 $\xi^2$ 使用同一个 $d$。可用 $\eta$ 自身的凯莱–哈密顿等式核对结果。因为 $\eta^2-(\operatorname{tr}\eta)\eta+d^2\mathbf 1_2=0$，所以 $(\eta+d\mathbf 1_2)^2=(\operatorname{tr}\eta+2d)\eta=\xi^2\eta$。推导允许 $\eta_{12}\ne\eta_{21}$，因而也适用于外磁场使介电张量失去对称性的情形。

### 物理支路与零迹情形

以 $e^{-i\omega t}$ 为时间约定，并取 $\boldsymbol n$ 指向介质内部。对被动介质，应选择使波向介质内部衰减的折射率支路，即有衰减时取 $\operatorname{Im}N>0$。对无耗的传播模，取能流指向介质内部的支路，也可由加入微小吸收后连续取极限得到。法向平均能流与 $\operatorname{Re}(\boldsymbol E_t\cdot\boldsymbol F^*)$ 成正比。以这些条件选出两模的阻抗本征值 $1/N$ 后，它们的和与积分别确定 $\xi$ 和 $d$。

若某一代数选择给出 $\xi=0$，应回到 $\xi\zeta=\eta+d\mathbf 1_2$。零迹平方根只可能出现在 $\eta=-d\mathbf 1_2$ 时。因此对非标量的 $\eta$，给出 $\xi=0$ 的符号选择不产生平方根。对标量情形 $\eta=\eta_0\mathbf 1_2$，两种偏振取同一物理支路时直接得到 $\zeta=\sqrt{\eta_0}\mathbf 1_2$，其中标量平方根按上述能流或衰减条件选取。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In an anisotropic medium, the equation $\zeta^2 = 1 / \varepsilon$ (87.2) becomes $\zeta_{\alpha \gamma}\zeta_{\gamma \beta} = \eta_{\alpha \beta}$ . In components this gives

$$
\begin{array}{r l r} & {\zeta_ {1 1} ^ {2} + \zeta_ {1 2} \zeta_ {2 1} = \eta_ {1 1},} & {\zeta_ {2 2} ^ {2} + \zeta_ {1 2} \zeta_ {2 1} = \eta_ {2 2},} \\ & {\zeta_ {1 2} (\zeta_ {1 1} + \zeta_ {2 2}) = \eta_ {1 2},} & {\zeta_ {2 1} (\zeta_ {1 1} + \zeta_ {2 2}) = \eta_ {2 1}.} \end{array}
$$

The solution of these equations is

$$
\begin{array}{r} \zeta_ {1 2} = \eta_ {1 2} / \xi , \qquad \zeta_ {2 1} = \eta_ {2 1} / \xi , \\ \zeta_ {1 1} = [ \eta_ {1 1} \pm \sqrt {(\eta_ {1 1} \eta_ {2 2} - \eta_ {1 2} \eta_ {2 1})} ] / \xi , \qquad \zeta_ {2 2} = [ \eta_ {2 2} \pm \sqrt {(\eta_ {1 1} \eta_ {2 2} - \eta_ {1 2} \eta_ {2 1})} ] / \xi , \\ \xi^ {2} = \eta_ {1 1} + \eta_ {2 2} \pm 2 \sqrt {(\eta_ {1 1} \eta_ {2 2} - \eta_ {1 2} \eta_ {2 1})}. \end{array}
$$

The choice of signs is determined by the condition that the absorption of energy must be positive. We do not assume $\zeta_{12} = \zeta_{21}$ , and thereby allow for the presence of an external magnetic field.

---
