## 题面

> [中文第 3 卷 · §36 · 第 3 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex) / [英文第 3 卷 · §36 · 第 3 题 · 原书 PDF 第 141 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch05-ex-s36-problems.tex)

质量为 $m$ 的粒子在有心力场中运动，势能为

$$
U(r)=\frac{A}{r^2}-\frac{B}{r}.
$$

试求其能级（图 11）。

## 解答

### 解题思路

$A/r^2$ 与离心势有相同的径向依赖，可以合并成一个有效角动量项。负能量束缚态在无穷远衰减，先提出这一衰减因子和原点的幂次，再由剩余级数的截断条件确定能量。

### 径向方程与边界条件

原解的束缚态公式对应 $B>0$ 的吸引库仑尾部，以及原点处取较大径向指数的边界条件。$A\ge0$ 时，这是通常的正则解。势能在无穷远趋于零，$E>0$ 对应连续谱，下面求 $E<0$ 的离散能级。

写 $\psi=R(r)Y_{l m_l}$，其中 $l=0,1,2,\ldots$。记 $g=l(l+1)+2mA/\hbar^2$，径向方程为

$$
\frac{d^2R}{dr^2}+\frac{2}{r}\frac{dR}{dr}
+\left(\frac{2mE}{\hbar^2}+\frac{2mB}{\hbar^2r}-\frac{g}{r^2}\right)R=0.
$$

在原点附近令 $R\propto r^s$，得到 $s(s+1)=g$。取较大的根

$$
s=\frac{-1+\sqrt{(2l+1)^2+8mA/\hbar^2}}{2}.
$$

原解所说的“正根”具体指这个分支，例如 $A=0$、$l=0$ 时它等于零。若考虑吸引的逆平方项，且 $-1/4<g<3/4$，原点附近的两支解都局部平方可积，单凭归一化无法确定边界条件，以下公式采用较大指数分支。$g=-1/4$ 时相应地取无对数分支。若 $g<-1/4$，径向指数为复数，原解的常规束缚态量子化条件不再适用，短距离行为需要另行规定。

### 化为合流超几何方程并量子化

对 $E<0$，定义

$$
\kappa=\frac{\sqrt{-2mE}}{\hbar},
\qquad
\rho=2\kappa r,
\qquad
\eta=\frac{mB}{\hbar^2\kappa}
=\frac{B}{\hbar}\sqrt{\frac{m}{-2E}}.
$$

$\kappa$ 的量纲为长度的倒数，$\rho$ 为无量纲变量。以撇号表示对 $\rho$ 求导，径向方程成为

$$
R''+\frac{2}{\rho}R'
+\left(-\frac14+\frac{\eta}{\rho}-\frac{s(s+1)}{\rho^2}\right)R=0.
$$

在原点提出 $\rho^s$，在无穷远提出衰减指数，令 $R=\rho^s e^{-\rho/2}f(\rho)$。代入后，$\rho^{-2}$ 项和常数项消去，余下

$$
\rho f''+(2s+2-\rho)f'+(\eta-s-1)f=0.
$$

与所选原点行为相符的解为 ${}_1F_1(s+1-\eta;2s+2;\rho)$。沿正实轴，其通常含有随 $e^\rho$ 增长的项，乘回 $e^{-\rho/2}$ 后会破坏归一化。增长项的系数正比于 $1/\Gamma(s+1-\eta)$，所以必须令 $s+1-\eta=-p$，其中 $p=0,1,2,\ldots$ 是径向量子数。此时级数截断为多项式。

由 $\eta=p+s+1$ 得

$$
E_{pl}
=-\frac{mB^2}{2\hbar^2(p+s+1)^2}
=-\frac{2mB^2}{\hbar^2}
\left[2p+1+\sqrt{(2l+1)^2+\frac{8mA}{\hbar^2}}\right]^{-2}.
$$

当 $A=0$ 时，$s=l$，主量子数为 $p+l+1$，能谱还原为通常的吸引库仑能谱。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The spectrum of positive energy levels is continuous, while that of negative levels is discrete; we shall consider the latter. Schrödinger's equation for the radial function is

$$
\frac {\mathrm{d} ^ {2} R}{\mathrm{d} r ^ {2}} + \frac {2}{r} \frac {\mathrm{d} R}{\mathrm{d} r} + \frac {2 m}{h ^ {2}} \left(E - \frac {h ^ {2}}{2 m} l (l + 1) \frac {1}{r ^ {2}} - \frac {A}{r ^ {2}} + \frac {B}{r}\right) R = 0.\tag{1}
$$

We introduce the new variable

$$
\rho = 2 \sqrt {(- 2 m E) r / \hbar},
$$

and the notation

$$
2 m A / h ^ {2} + l (l + 1) = s (s + 1),\tag{2}
$$

$$
B \setminus^ {\prime} (m / - 2 E): h = n.\tag{3}
$$

Then equation (1) takes the form

$$
R ^ {\prime \prime} + \frac {2}{\rho} R ^ {\prime} + \left(- \frac {1}{4} + \frac {n}{\rho} - \frac {s (s + 1)}{\rho^ {2}}\right) R = 0,
$$

which is formally identical with (36.4). Hence we can at once conclude that the solution satisfying the necessary conditions is

$$
R = \rho^ {s} e ^ {- s / 2} F (- n + s + 1, 2 s + 2, \rho),
$$

where n-s-1 = p must be a positive integer (or zero), and s must be taken as the positive root of equation (2). From the definition (3) we consequently obtain the energy levels

$$
- E _ {p} = \frac {2 B ^ {2} m}{\hbar^ {2}} [ 2 p + 1 + \sqrt {(2 l + 1) ^ {2} + 8 m A / \hbar^ {2}} ] ^ {- 2}
$$

[Source: Quantum Mechanics, §36, Problem 3, English PDF pp. 141–142.]

---
