## 题面

> [中文第 8 卷 · §90 · 第 1 题 · 原书 PDF 第 403 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex) / [英文第 8 卷 · §90 · 第 1 题 · 原书 PDF 第 326 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s90-problems.tex)

试确定具有理想导体壁的长方体空腔共振器的本征频率。空腔内为真空。

## 解答

### 解题思路

每个电场分量在与它平行的四面壁上都必须为零，因此沿那两个方向取正弦。沿剩下的方向由无源条件确定余弦边界条件，再用 $\nabla\cdot\mathbf E=0$ 筛出真正的电磁模式。

### 边界条件与频率谱

沿三个棱取坐标轴，棱长分别为 $a_1,a_2,a_3$，坐标范围为 $0\le x\le a_1$、$0\le y\le a_2$、$0\le z\le a_3$。以下采用高斯单位制，略去共同的时间因子 $e^{-i\omega t}$。空腔内没有电荷和电流，所以

$$
\nabla\cdot\mathbf E=0,\qquad
\nabla^2\mathbf E+\frac{\omega^2}{c^2}\mathbf E=0.
$$

理想导体壁上 $\mathbf E_t=0$。例如，在 $y$ 壁和 $z$ 壁上，$E_x$ 是切向分量，因而为零。在 $x$ 壁上，$E_y,E_z$ 沿壁恒为零，它们的切向导数 $\partial_y E_y,\partial_z E_z$ 也为零，由散度条件得 $\partial_x E_x=0$。对三个分量分别作变量分离，得到

$$
\begin{aligned}
E_x&=A_1\cos k_xx\,\sin k_yy\,\sin k_zz,\\
E_y&=A_2\sin k_xx\,\cos k_yy\,\sin k_zz,\\
E_z&=A_3\sin k_xx\,\sin k_yy\,\cos k_zz,
\end{aligned}
\qquad
(k_x,k_y,k_z)=\pi\left(\frac{n_1}{a_1},\frac{n_2}{a_2},\frac{n_3}{a_3}\right).
$$

这里 $n_1,n_2,n_3$ 为非负整数。把各分量代入亥姆霍兹方程，每作一次二阶微分就给出对应的 $-k_j^2$，因此非零场的本征角频率为

$$
\boxed{\displaystyle
\omega_{n_1n_2n_3}
=\pi c\sqrt{\frac{n_1^2}{a_1^2}+\frac{n_2^2}{a_2^2}+\frac{n_3^2}{a_3^2}}}.
$$

磁场由 $\mathbf H=(c/i\omega)\nabla\times\mathbf E$ 唯一确定。例如 $H_x=-(ic/\omega)(A_3k_y-A_2k_z)\sin k_xx\,\cos k_yy\,\cos k_zz$。

### 零指标、最低频率与简并

当三个指标均为正时，散度为 $-(k_xA_1+k_yA_2+k_zA_3)\sin k_xx\,\sin k_yy\,\sin k_zz$，所以三个振幅只受一个线性约束。每组这样的指标给出两个独立模式。

若恰有一个指标为零，例如 $n_1=0$，则只有 $E_x=A_1\sin k_yy\,\sin k_zz$ 可以非零，且 $\partial_xE_x=0$，所以这组指标给出一个模式。若至少两个指标为零，每个电场分量都含有一个恒为零的正弦因子，因而没有非零的振荡模式。原解中“正整数”的表述应结合后文读作允许一个零指标。其简并度结论也应理解为对固定的一组指标计数。不同指标组仍可能有相同频率，例如立方腔中的 $(0,1,1)$、$(1,0,1)$ 和 $(1,1,0)$。

设 $a_{\rm L}$、$a_{\rm M}$ 为最长和次长的棱。令这两个方向上的指标为 $1$，其余方向的指标为 $0$，便使允许指标中的平方和最小。因此

$$
\boxed{\displaystyle \omega_{\min}=\pi c\sqrt{a_{\rm L}^{-2}+a_{\rm M}^{-2}}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take the axes of $x, y, z$ along three concurrent edges of the cuboid; let the lengths of these edges be $a_1, a_2, a_3$ . The solutions of equations (90.3) and (90.4) which satisfy the boundary condition $E_r = 0$ are

$$
E _ {x} = A _ {1} \cos k _ {x} x \sin k _ {y} y \sin k _ {z} z \cdot e ^ {- i \omega t}\tag{1}
$$

and similarly for $E_{y}, E_{z}$ , where

$$
k _ {x} = n _ {1} \pi / a _ {1}, \qquad k _ {y} = n _ {2} \pi / a _ {2}, \qquad k _ {z} = n _ {3} \pi / a _ {3}\tag{2}
$$

$(n_{1}, n_{2}, n_{3} \text{ being positive integers}).$ The constants $A_{1}, A_{2}, A_{3}$ are related by

$$
A _ {1} k _ {x} + A _ {2} k _ {y} + A _ {3} k _ {z} = 0,\tag{3}
$$

and the eigenfrequencies are $\omega^2 = c^2 (k_x^2 + k_y^2 + k_z^2)$ .

The magnetic field is calculated from (1):

$$
H _ {x} = - (i c / \omega) (A _ {3} k _ {y} - A _ {2} k _ {z}) \sin k _ {x} x \cos k, y \cos k _ {z} z \cdot e ^ {- i \omega t},
$$

and similarly for $H_y, H_z$ . If two or all of the numbers $n_1, n_2, n_3$ are zero, $E = 0$ . Hence the lowest frequency corresponds to an oscillation in which one of these numbers is 0 and the other two are 1.

Since the relation (3) holds, the solution (1) (with given non-zero $n_1, n_2, n_3$ ) involves only two independent arbitrary constants, i.e. each eigenfrequency is doubly degenerate. The frequencies for which one of $n_1, n_2, n_3$ is zero are not degenerate.

---
