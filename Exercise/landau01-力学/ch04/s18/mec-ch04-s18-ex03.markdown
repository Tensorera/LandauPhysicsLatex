## 题面

> [中文第 1 卷 · §18 · 第 3 题 · 原书 PDF 第 65 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex) / [英文第 1 卷 · §18 · 第 3 题 · 原书 PDF 第 78 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch04-ex-s18-problems.tex)

质点在幂律势场 $U(r)\sim r^{-n}$ 中散射。求有效截面对质点在无穷远处的入射速率 $v_\infty$ 的依赖关系。

## 解答

### 解题思路

固定势场的强度，找出入射动能改变时相似轨道的长度怎样缩放。相似轨道具有相同的散射角，而相应的瞄准平面面积按长度的平方缩放。

### 幂律势场的尺度变换

写 $U(r)=C/r^n$，其中 $n>0$、$C\ne0$。设质点质量为 $m$，入射能量为 $E=mv_\infty^2/2$。取长度尺度

$$
\ell=\left(\frac{|C|}{E}\right)^{1/n}.
$$

用 $r=\ell y$、$\rho=\ell b$ 表示径向距离和瞄准距离。由能量与角动量守恒，径向运动满足

$$
\frac{\dot r^2}{v_\infty^2}
=1-\frac{\rho^2}{r^2}-\frac{U(r)}{E}
=1-\frac{b^2}{y^2}-\frac{\operatorname{sgn}C}{y^n}.
$$

轨道的角度积分也仅含 $b$、$n$ 及 $C$ 的符号。因此在固定散射角 $\chi$ 时，每条对应的散射分支都满足 $\rho=\ell b(\chi)$。对这些分支的瞄准圆环面积求和，得

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=\ell^2\sum_{\text{分支}}
\frac{b}{\sin\chi}\left|\frac{\mathrm db}{\mathrm d\chi}\right|
\propto v_\infty^{-4/n}.
$$

所以在固定角度或固定角域内，截面的速度因子为 $v_\infty^{-4/n}$。若对全部角度的积分有限，总截面也按这一幂律缩放。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (10.3), if the potential energy is a homogeneous function of order $k = -n$ , then similar paths are such that $\rho \sim v^{-2/n}$ , or $\rho = v_{\infty}^{-2/n}f(\chi)$ , the angles of deflection $\chi$ being equal for similar paths. Substitution in (18.6) gives $d\sigma \sim v_{\infty}^{-4/n} d_0$ .

[Source: Mechanics, §18, Problem 3, English PDF p. 78.]

---
