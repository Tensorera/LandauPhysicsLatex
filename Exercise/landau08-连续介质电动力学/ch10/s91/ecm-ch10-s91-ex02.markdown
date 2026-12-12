## 题面

> [中文第 8 卷 · §91 · 第 2 题 · 原书 PDF 第 411 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s91-problems.tex) / [英文第 8 卷 · §91 · 第 2 题 · 原书 PDF 第 333 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s91-problems.tex)

对半径为 $a$ 的圆形截面波导，求各模式的横向波数 $\varkappa$ 和衰减系数。波导内为真空，模式按理想导体壁确定，衰减由器壁有限电导的一阶损耗给出。取 $z$ 轴沿波导，场具有共同因子 $\exp[i(k_z z-\omega t)]$。

## 解答

### 解题思路

在圆截面上分离纵向场的径向和角向变量，用贝塞尔函数的零点确定各模的截止。计算壁损耗时，贝塞尔方程可以把径向归一化积分化成壁面函数值，从而消去任意场振幅。

### 本征值与最低截止

令 $k=\omega/c$，$k_z=\sqrt{k^2-\varkappa^2}$。在极坐标 $(r,\varphi)$ 中，纵向场 $\psi$ 满足 $(\nabla_\perp^2+\varkappa^2)\psi=0$。取 $\psi=A R(r)F_n(\varphi)$，其中 $F_n$ 为 $\cos n\varphi$ 或 $\sin n\varphi$，$n$ 为非负整数，$n=0$ 时只保留常量。径向方程为

$$
r^2R''+rR'+(\varkappa^2r^2-n^2)R=0.
$$

轴线上场必须正则，故 $R(r)=J_n(\varkappa r)$，其中 $J_n$ 为第一类贝塞尔函数。对 $E$ 波，$\psi=E_z$，器壁上纵向电场为零。对 $H$ 波，$\psi=H_z$，切向电场为零要求 $\partial_r H_z(a)=0$。记 $x=\varkappa a$，得到

$$
\boxed{\begin{aligned}
E\text{ 波}:\quad &J_n(x)=0,\\
H\text{ 波}:\quad &J_n'(x)=0.
\end{aligned}}
$$

撇号表示对贝塞尔函数的自变量求导，取各方程的正根。圆截面和矩形截面一样是单连通的，不支持 $\varkappa=0$ 的传播模。

$H$ 波的 $n=1$ 第一正根为 $x\simeq1.841$。为核实它是最低根，对角阶 $n$ 的径向函数，横向算符的能量积分含有 $n^2|R|^2/r^2$，因而 $n\ge2$ 的本征值满足 $\varkappa^2\ge n^2/a^2$。$H$ 波的 $n=0$ 正根由 $J_0'=-J_1$ 给出，第一根约为 $3.832$。$E$ 波的最小根来自 $n=0$，因为在同一零值边界条件下，加入角向梯度项只能提高最低本征值，$J_0$ 的第一正根约为 $2.405$。所以整个圆波导的最低截止为

$$
\boxed{\displaystyle \varkappa_{\min}\simeq\frac{1.841}{a},
\qquad \omega_{\min}=c\varkappa_{\min}}.
$$

英文转录中额外出现的 $1.04/\alpha$ 与本征值条件不相容。截止横向波数由截面半径和边界条件决定，$\alpha$ 在本题中是下面计算的衰减系数。

### 功率公式与径向归一化

采用高斯单位制，对理想壁模式，轴向功率为 $P=(c/8\pi)(kk_z/\varkappa^2)\int|\psi|^2\,dA$。表面阻抗实部 $\zeta'$ 给出的每单位长度耗散为 $Q=(c/8\pi)\zeta'\oint|\mathbf H_t|^2dl$。以场振幅的衰减率定义 $\alpha$，则

$$
\alpha=\frac{Q}{2P}
=\frac{\zeta'\varkappa^2}{2kk_z}
\frac{\oint|\mathbf H_t|^2\,dl}{\int|\psi|^2\,dA}.
$$

令 $C_n=\int_0^{2\pi}|F_n|^2\,d\varphi$。贝塞尔方程给出

$$
\frac{d}{du}\left[\frac{u^2}{2}J_n'(u)^2+
\frac{u^2-n^2}{2}J_n(u)^2\right]=uJ_n(u)^2.
$$

方括号在 $u=0$ 处为零。取 $u=\varkappa r$ 积分，便有

$$
\int|\psi|^2\,dA=
\frac{|A|^2 C_n a^2}{2}
\left[J_n'(x)^2+\left(1-\frac{n^2}{x^2}\right)J_n(x)^2\right].
$$

### $E$ 波的衰减

对 $E$ 波，$\mathbf H_\perp=(ik/\varkappa^2)\hat{\mathbf z}\times\nabla_\perp E_z$。在壁上只留下由径向导数产生的切向磁场，故

$$
\oint|\mathbf H_t|^2dl
=\frac{k^2}{\varkappa^4}\,|A|^2 C_n\,a\varkappa^2 J_n'(x)^2.
$$

用 $J_n(x)=0$ 化简截面积分，壁面与截面积分之比为 $2k^2/(a\varkappa^2)$。因此

$$
\boxed{\displaystyle \alpha_E=\frac{\omega\zeta'}{c a k_z}}.
$$

### $H$ 波的衰减

对 $H$ 波，$\mathbf H_\perp=(ik_z/\varkappa^2)\nabla_\perp H_z$。壁面切向磁场包含 $H_z$ 以及由 $a^{-1}\partial_\varphi H_z$ 产生的方位分量。利用 $\int_0^{2\pi}|F_n'|^2d\varphi=n^2 C_n$，得到

$$
\oint|\mathbf H_t|^2dl
=|A|^2 C_n a J_n(x)^2
\left(1+\frac{k_z^2 n^2}{\varkappa^4 a^2}\right).
$$

此时 $J_n'(x)=0$，所以把壁面积分除以截面积分后，

$$
\alpha_H=\frac{\zeta'\varkappa^2}{kk_z a}
\frac{1+k_z^2 n^2/(\varkappa^4 a^2)}{1-n^2/x^2}
=\boxed{\displaystyle
\frac{c\varkappa^2\zeta'}{\omega k_z a}
\left[1+\frac{n^2\omega^2}
{c^2\varkappa^2(a^2\varkappa^2-n^2)}\right]}.
$$

最后一步用了 $x^2=a^2\varkappa^2$ 和 $k_z^2+\varkappa^2=k^2$。当 $n=0$ 时方位导数为零，方括号化为 $1$，只剩纵向磁场产生的壁面损耗。两条衰减公式均适用于 $k_z>0$ 的弱损耗传播模。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Solving the wave equation in polar coordinates $r, \phi$ , we have for $E$ waves

$$
E _ {z} = \mathrm{constant} \times J _ {n} (\kappa r) \underset {\cos} {\overset {\sin} {\longrightarrow}} n \phi
$$

with the condition $J_{n}(\kappa a) = 0$ , which gives the values of $\kappa$ . In $H$ waves the value of $H_{z}$ is given by the same formula, but $\kappa$ is determined by the condition $J_{n}'(\kappa a) = 0$ . The smallest value of $\kappa$ occurs for the $H_{1}$ wave, and is $\kappa_{\min} = 1.84 / a$ .

$\kappa_{\min} = 1.04/\alpha$ . The damping coefficient is calculated from formulae (91.12)–(91.14). For E waves it is $\alpha = \omega\zeta'/cak_{z}$ , and for H waves

$$
\alpha = \frac {c _ {\mathrm{s}} ^ {r} \kappa^ {2}}{\omega k _ {z} a} \left[ 1 + \frac {n ^ {2} \omega^ {2}}{c ^ {2} \kappa^ {2} (a ^ {2} \kappa^ {2} - n ^ {2})} \right].
$$

---
