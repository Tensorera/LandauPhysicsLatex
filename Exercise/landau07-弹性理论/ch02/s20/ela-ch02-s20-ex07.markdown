## 题面

> [中文第 7 卷 · §20 · 第 7 题 · 原书 PDF 第 106 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex) / [英文第 7 卷 · §20 · 第 7 题 · 原书 PDF 第 105 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s20-problems.tex)

一根无限长的圆截面杆放在弹性基础上。杆弯曲时，基础在单位长度的杆上施加与挠度成正比的恢复力 $K=-\alpha\zeta$，其中 $\alpha>0$。求杆受到一个横向集中力 $f$ 时的形状。

## 解答

### 解题思路

集中力只作用在一个点，作用点两侧都满足均匀弹性基础上的弯曲方程。先选出远处衰减的解，再用对称性和作用点处的剪力跳变确定振幅。

### 衰减解与集中力处的匹配

取力的作用点为 $z=0$，沿 $f$ 的方向计正挠度。设 $E$ 为杨氏模量，$I$ 为截面面积惯性矩，剪力取为 $F=-EI\zeta'''$。无集中力处的横向力平衡为 $F'=-K$，所以

$$
EI\zeta^{(4)}+\alpha\zeta=0,\qquad z\ne 0.
$$

分布力对应剪力的一阶导数，即挠度的四阶导数。中文材料在这里少写了一撇，英文的四阶方程与力平衡一致。

令 $\beta=(\alpha/4EI)^{1/4}$。特征方程为 $r^4=-4\beta^4$，在 $z>0$ 一侧满足 $\zeta(+\infty)=0$ 的两个根是 $-\beta\pm i\beta$，故

$$
\zeta(z)=e^{-\beta z}\bigl(A\cos\beta z+B\sin\beta z\bigr),
\qquad z\ge 0.
$$

载荷和基础关于 $z=0$ 对称，因此挠度是偶函数。杆在作用点保持连续，且没有集中力偶，斜率和弯矩也连续。于是 $\zeta'(0)=0$，由 $\zeta'(0^+)=\beta(B-A)$ 得 $B=A$。偶延拓也保证了 $\zeta''$ 连续。

对作用点两侧的一小段杆做横向力平衡。该段缩到零长时，基础反力的积分趋于零，故

$$
F(0^-)-F(0^+)=f,
\qquad
EI\bigl[\zeta'''(0^+)-\zeta'''(0^-)\bigr]=f.
$$

令 $B=A$ 后，$\zeta'(z)=-2A\beta e^{-\beta z}\sin\beta z$，从而 $\zeta'''(0^+)=4A\beta^3$。三阶导数在两侧互为相反数，所以 $8EI A\beta^3=f$。全杆形状为

$$
\boxed{
\zeta(z)=\frac{f}{8EI\beta^3}\,
e^{-\beta|z|}\bigl(\cos\beta|z|+\sin\beta|z|\bigr),
\qquad
\beta=\left(\frac{\alpha}{4EI}\right)^{1/4}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the origin at the point where the force $f$ is applied. The equation $EI\zeta^{(1v)} = -\alpha \zeta$ holds everywhere except at $z = 0$ . The solution must satisfy the condition $\zeta = 0$ at $z = \pm \infty$ , and at $z = 0 \zeta'$ and $\zeta''$ must be continuous; the difference between the shearing forces $F = -EI\zeta'''$ for $z \to 0+$ and $z \to 0-$ must be $f$ . The required solution is

$$
\zeta = \frac {f}{8 \beta^ {3} E I} e ^ {- \beta | z |} [ \cos \beta | z | + \sin \beta | z | ], \quad \beta = \left(\frac {\alpha}{4 E I}\right) ^ {1 / 4}.
$$

---
