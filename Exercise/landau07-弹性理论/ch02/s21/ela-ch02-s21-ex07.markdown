## 题面

> [中文第 7 卷 · §21 · 第 7 题 · 原书 PDF 第 111 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex) / [英文第 7 卷 · §21 · 第 7 题 · 原书 PDF 第 109 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s21-problems.tex)

一根均匀的铅垂弹性杆下端固支，上端自由。试确定它在自重作用下保持直线形状的稳定极限。

## 解答

### 解题思路

每个截面承受的是它上方那一段杆的重量，所以轴向压力沿杆长变化。先对横向平衡方程积分一次，利用自由端的剪力条件消去积分常数，再以杆的斜率为未知量求临界长度。

### 自重产生的轴力与端部条件

设杆长为 $l$，单位长度的重量为 $q$，杨氏模量为 $E$。坐标 $z$ 自固支端向上量起。以拉力为正，则截面的轴力为

$$
T(z)=-q(l-z).
$$

设 $I_1,I_2$ 为截面的两个主惯性矩，先取 $I_2\le I_1$，用 $X(z)$ 表示对应于抗弯刚度 $EI_2$ 的横向位移。重力没有沿固定横向坐标轴的分量，线性化的横向平衡方程为

$$
EI_2 X''''-(TX')'=0.
$$

这里的撇号表示对 $z$ 求导。轴力随 $z$ 变化，所以轴力项的导数同时包含 $TX''$ 和 $T'X'$。积分一次，得到

$$
EI_2 X'''-TX'=\text{常数}.
$$

左边在符号约定下给出横向内力。自由端没有外加横向力和力矩，因此该常数为零，并且 $X''(l)=0$。由于 $T(l)=0$，零横向内力还给出 $X'''(l)=0$。给定中文材料在积分方程后括注的条件应区分这两项。由该方程自动得到的是 $X'''(l)=0$，而 $X''(l)=0$ 来自自由端的零弯矩条件。

令 $u=X'$。固支端满足 $X(0)=X'(0)=0$，于是斜率的边值问题为

$$
u''+\frac{q}{EI_2}(l-z)u=0,
\qquad
u(0)=0,\qquad u'(l)=0.
$$

求得 $u$ 后，通过 $X(z)=\int_0^z u(\tilde z)\,\mathrm d\tilde z$ 即可满足固支端的位移条件。

### 求临界长度

令 $s=l-z$，并引入无量纲变量

$$
\eta=\frac23\sqrt{\frac{q}{EI_2}}\,s^{3/2}.
$$

由 $\mathrm d\eta/\mathrm ds=\sqrt{q/(EI_2)}\,s^{1/2}$，斜率方程化为

$$
u_{\eta\eta}+\frac{1}{3\eta}u_\eta+u=0.
$$

代入 $u=\eta^{1/3}v$，得到

$$
\eta^2v_{\eta\eta}+\eta v_\eta+
\left(\eta^2-\frac19\right)v=0.
$$

这是阶数为 $1/3$ 的贝塞尔方程，其通解给出

$$
u=\eta^{1/3}\left[aJ_{-1/3}(\eta)+bJ_{1/3}(\eta)\right].
$$

当 $s\to0$ 时，第一项趋于常数，下一项为 $O(s^3)$。第二项的首项正比于 $\eta^{2/3}$，即正比于 $s$。因此自由端条件 $\mathrm du/\mathrm ds=0$ 要求 $b=0$。固支端对应 $s=l$，非零解存在的条件是

$$
J_{-1/3}(\eta_0)=0,
\qquad
\eta_0=\frac23\sqrt{\frac{ql^3}{EI_2}}.
$$

变量变换同时确定了贝塞尔函数的阶数和 $\eta_0$ 的系数。给定英文材料中出现的其他阶数以及 $\eta_0$ 前的 $3/2$ 均与此方程不符。

取 $J_{-1/3}$ 的最小正零点 $j_{-1/3,1}\simeq1.866$，得到最先失稳的长度

$$
\boxed{
l_{\mathrm c}
=\left(\frac32j_{-1/3,1}\right)^{2/3}
\left(\frac{EI_2}{q}\right)^{1/3}
\simeq1.986\left(\frac{EI_2}{q}\right)^{1/3}.
}
$$

另一主平面满足同样的边值问题，其中刚度为 $EI_1$。临界长度随刚度增大而增大，因此一般应取 $I_1,I_2$ 中的较小值。量 $EI_2/q$ 的量纲是长度的三次方，与结果相符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If the longitudinal stress $F_{z} \equiv T$ varies along the rod, $dF_{z}/dl \neq 0$ in the first term of (20.1), and equations (20.14) are replaced by

$$
\begin{array}{l} I _ {2} E X ^ {(1 \mathrm{v})} - (T X ^ {\prime}) ^ {\prime} - K _ {x} = 0, \\ I _ {1} E Y ^ {(1 \mathrm{v})} - (T Y ^ {\prime}) ^ {\prime} - K _ {y} = 0. \end{array}
$$

In the case considered, there are no transverse bending forces anywhere in the rod, and $T = -q(l-z)$ , where q is the weight of the rod per unit length and z is measured from the lower end. Assuming that $I_{2} < I_{1}$ , we consider the equation

$$
I _ {2} E X ^ {\prime \prime \prime} = T X ^ {\prime} = - q (l - z) X ^ {\prime};
$$

for $z = l$ , $X''' = 0$ automatically. The general integral of this equation for the function $u = X'$ is

$$
u = \eta^ {\frac {1}{2}} [ a J _ {- \frac {1}{2}} (\eta) + b J _ {\frac {1}{2}} (\eta) ],
$$

where

$$
\eta = \frac {2}{3} \sqrt {[ q (l - z) ^ {3} / E I _ {2} ]}.
$$

The boundary conditions $X' = 0$ for $z = 0$ and $X'' = 0$ for $z = l$ give for the function $u(\eta)$ the conditions $u = 0$ for $\eta = \eta_0 \equiv \frac{3}{2} \sqrt{(ql^3 / EI_2)}$ , $u' \eta^{1/3} = 0$ for $\eta = 0$ . In order to satisfy these conditions we must put $b = 0$ and $J_{-\frac{1}{4}}(\eta_0) = 0$ . The smallest root of this equation is $\eta_0 = 1 \cdot 87$ , and so the critical length is $l_{\mathrm{cr}} = 1 \cdot 98(EI_2 / q)^{1/3}$ .

---
