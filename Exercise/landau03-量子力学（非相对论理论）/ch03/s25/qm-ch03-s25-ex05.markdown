## 题面

> [中文第 3 卷 · §25 · 第 5 题 · 原书 PDF 第 88 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex) / [英文第 3 卷 · §25 · 第 5 题 · 原书 PDF 第 95 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch03-ex-s25-problems.tex)

设一维势能 $U(x)$ 在 $|x|\gg a$ 时迅速衰减至零，其中 $a$ 是相互作用区域的特征尺度。求粒子能量 $E\to0^+$ 时透射系数趋于零的规律。

## 解答

### 解题思路

低能时，势场的尺度 $a$ 与波长尺度 $1/k$ 之间有一段重叠区域。把外侧的入射、反射和透射平面波展开到一次项，再用零能薛定谔方程联系左右两侧的截距和斜率，就能看出透射振幅中最低次的 $k$。

### 零能解与低能匹配

令 $k=\sqrt{2mE}/\hbar$，取左侧入射振幅为 $1$，反射和透射振幅分别记为 $B$ 和 $A$。远离势场时，

$$
\psi_{\mathrm L}=e^{ikx}+Be^{-ikx},\qquad
\psi_{\mathrm R}=Ae^{ikx}.
$$

对 $ka\ll1$，可以选取 $a\ll |x|\ll 1/k$。在相互作用区内用零能方程 $-\hbar^2\psi''/(2m)+U\psi=0$ 求最低阶匹配关系。延伸到势能已可忽略的外侧时，零能解在左右分别具有线性渐近式 $a_1+b_1x$ 和 $a_2+b_2x$。由于方程是实的二阶线性方程，可写成

$$
\begin{pmatrix}a_1\\ b_1\end{pmatrix}
=
\begin{pmatrix}\rho&\mu\\ \nu&\tau\end{pmatrix}
\begin{pmatrix}a_2\\ b_2\end{pmatrix}.
$$

这四个系数由零能方程决定。方程不含一阶导数，两独立解的朗斯基行列式守恒。在线性渐近区域，朗斯基行列式就是两组截距和斜率构成的行列式，因此 $\rho\tau-\mu\nu=1$。

把平面波展开到一次项，得到

$$
a_1=1+B,\qquad b_1=ik(1-B),\qquad
a_2=A,\qquad b_2=ikA.
$$

将它们代入匹配关系，得

$$
1+B=(\rho+ik\mu)A,\qquad
ik(1-B)=(\nu+ik\tau)A.
$$

第一式乘以 $ik$ 后与第二式相加，消去 $B$。在零能匹配近似中，

$$
2ik=\bigl[\nu+ik(\rho+\tau)-k^2\mu\bigr]A.
$$

一般情形下 $\nu\ne0$，零能匹配已足以给出首项。两侧波数相同，故

$$
\boxed{
A\sim\frac{2ik}{\nu},\qquad
D=|A|^2\sim \frac{4k^2}{\nu^2}
=\frac{8m}{\hbar^2\nu^2}E
\qquad (E\to0^+).
}
$$

$\nu$ 的量纲为长度的倒数，因而 $4k^2/\nu^2$ 无量纲。

### 零能共振的例外

题面所说的「趋于零」隐含了 $\nu\ne0$。如果 $\nu=0$，取右端零能数据 $(a_2,b_2)=(1,0)$，左端就有 $(a_1,b_1)=(\rho,0)$。这个零能解在两端都趋于常数，称为零能共振。

为求此时的极限，可在有限 $k$ 时用自由基底 $\cos(kx)$ 和 $\sin(kx)/k$ 定义两侧的匹配矩阵。这两种基函数在 $k=0$ 时分别趋于 $1$ 和 $x$。对有限程势，矩阵元在 $k=0$ 附近是 $k^2$ 的解析函数，因为基函数及有限区间内的薛定谔方程都解析地依赖 $k^2$。指数衰减势也可取同样的极限，将自由基底中的系数穿过势尾时，其变化由势能乘以基函数的乘积控制，积分在 $k=0$ 的一个邻域内收敛。因此在这些速降情形下，传递矩阵各元素与零能值的差为 $O(k^2)$，上式分母的一次项足以决定共振极限。由 $\rho\tau=1$ 得

$$
\boxed{
D\longrightarrow \frac{4}{(\rho+\tau)^2}
=\frac{4\rho^2}{(1+\rho^2)^2}>0.
}
$$

例如，上一题给出的无反射势阱属于这一例外，其透射系数恒为 $1$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For distances $k|x| \ll 1$ , $E$ can be neglected in Schrodinger's equation. If also $|x| \gg a$ , the potential energy can also be neglected. and the equation becomes $-(\hbar^2 / 2m)\mathrm{d}^2\psi /\mathrm{d}x^2 = 0$ ; the solution of this may be written as

$$
\psi = a _ {1} + b _ {1} x \quad \mathrm{for} x <   0, \qquad \psi = a _ {2} + b _ {2} x \quad \mathrm{for} x > 0.
$$

The relation between $a_1, b_1$ and $a_2, b_2$ can be found by solving the equation at distances $|x| \sim a$ . It is linear:

$$
a _ {1} = \rho a _ {2} + \mu b _ {2}, \quad b _ {1} = v a _ {2} + \tau b _ {2}.\tag{2}
$$

The coefficients $\rho, \mu, \nu$ and $\tau$ are real and independent of the energy, which does not appear in the equation.\* The solution 1 must be the same as the first two terms in the expansion of (25.1) and 25.2' in powers of $\tau$ , so that

$$
a _ {1} = 1 + B, \quad b _ {1} = i k _ {1} 1 - B \quad a _ {2} = A, \quad b _ {2} = i k A.
$$

Substituting these in .2) and solving for .4, we get, for small $k$ , $A \approx 2ik / v$ , whence $D \approx 4k^2 / v^2 \sim E$ . The transmission coefficient thus tends to zero in proportion to the particle energy. This is of course true for the examples in Problems 2 and 4.

Original footnotes

† Since the flux is constant, $\rho\tau - \mu\nu = 1$ .

[Source: Quantum Mechanics, §25, Problem 5, English PDF p. 95.]

---
