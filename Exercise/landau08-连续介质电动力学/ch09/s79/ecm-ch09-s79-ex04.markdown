## 题面

> [中文第 8 卷 · §79 · 第 4 题 · 原书 PDF 第 354 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex) / [英文第 8 卷 · §79 · 第 4 题 · 原书 PDF 第 285 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s79-problems.tex)

一块沿板面无限延伸的平行平板由单轴易磁化轴型铁磁体制成，板面垂直于易磁化轴。沿易磁化轴施加均匀外磁场 $\mathfrak H$。求平板中的非均匀共振频率。

与本节第 2、3 题一样，采用无耗散磁导率张量 (1) 和高斯单位制。设平板厚度为 $2L$，平衡磁化强度为 $M$，各向异性参数为 $\beta$，旋磁比的大小为 $\gamma$。

## 解答

### 解题思路

先固定沿板面的波数。板外的静磁势必须向远处衰减，因此它在板面上的法向导数与势本身成正比。把这一条件用在板内的偶解和奇解上，就能确定允许的法向波数，再由磁导率的频率依赖求出共振频率。

### 板内方程与表面条件

取易磁化轴为 $z$ 轴，平板占据 $-L<z<L$。平板沿法线方向的退磁因子为 $1$，所以平衡内场和相应的进动角频率为

$$
H_0=\mathfrak H-4\pi M,\qquad
\Omega=\gamma(M\beta+H_0)
=\gamma(M\beta+\mathfrak H-4\pi M).
$$

以下取沿 $+z$ 方向均匀磁化的稳定状态，即 $\Omega>0$。由给定的磁导率张量，横向对角元和法向对角元为

$$
\mu(\omega)=1-\frac{4\pi\gamma M\Omega}{\omega^2-\Omega^2},
\qquad
\mu_{zz}=1.
$$

在静磁近似下，动态磁场可写成 $\mathbf h=-\nabla\psi$。将其代入板内的 $\nabla\cdot\mathbf b=0$，其中 $b_i=\sum_j\mu_{ij}h_j$。因为 $\mu_{xy}=-\mu_{yx}$，两个混合偏导项相消，于是

$$
\mu(\omega)(\partial_x^2+\partial_y^2)\psi^{(i)}
+\partial_z^2\psi^{(i)}=0,
\qquad
\Delta\psi^{(e)}=0.
$$

上标 $(i)$、$(e)$ 分别表示板内和板外。无自由面电流时，切向 $\mathbf h$ 连续，法向 $\mathbf b$ 也连续。取非零的板面波数，并利用板内 $\mu_{zz}=1$、$\mu_{zx}=\mu_{zy}=0$，可将条件写成

$$
\psi^{(i)}=\psi^{(e)},\qquad
\partial_z\psi^{(i)}=\partial_z\psi^{(e)}
\quad(z=\pm L),
\qquad
\psi^{(e)}\longrightarrow 0\quad(|z|\to\infty).
$$

### 偶模和奇模的法向波数

取 $x$ 轴沿板面波矢，写 $\psi=f(z)e^{iqx}$，其中 $q=|k_x|>0$，并略去共同的时间因子。板外的衰减解在上表面满足 $f'(L)=-qf(L)$，在下表面满足 $f'(-L)=qf(-L)$。板内方程变成

$$
f''+k_z^2f=0,\qquad k_z^2=-\mu(\omega)q^2.
$$

将板内方程乘以 $f^*$ 后沿厚度积分，再利用两侧边界条件，可得

$$
k_z^2\int_{-L}^L |f|^2\,\mathrm dz
=\int_{-L}^L |f'|^2\,\mathrm dz
+q\bigl(|f(L)|^2+|f(-L)|^2\bigr).
$$

因此非零模态的 $k_z^2>0$，可取 $k_z>0$。平板关于 $z=0$ 对称，模态可按奇偶性选取，只需在 $z=L$ 匹配。

- **偶模**取 $f(z)=A\cos(k_z z)$。上表面条件为 $-k_z\sin(k_z L)=-q\cos(k_z L)$，故
  $$
  \tan(k_z L)=\frac{q}{k_z}.
  $$
- **奇模**取 $f(z)=A\sin(k_z z)$。上表面条件为 $k_z\cos(k_z L)=-q\sin(k_z L)$，故
  $$
  \tan(k_z L)=-\frac{k_z}{q}.
  $$

对每个 $q>0$，偶模在 $j\pi<k_zL<j\pi+\pi/2$ 内各有一个根，奇模在 $j\pi+\pi/2<k_zL<(j+1)\pi$ 内各有一个根，其中 $j=0,1,2,\ldots$。

### 共振频率与均匀极限

将 $\mu(\omega)=-k_z^2/q^2$ 代入磁导率公式，得到

$$
\omega^2-\Omega^2
=4\pi\gamma M\Omega\,\frac{q^2}{q^2+k_z^2}.
$$

设 $\theta$ 为板内平面波分量的波矢与 $z$ 轴的夹角，则 $\sin^2\theta=q^2/(q^2+k_z^2)$。因而每个允许的 $(q,k_z)$ 都给出一个正频率，其平方为

$$
\boxed{
\omega^2=\gamma^2
(M\beta+\mathfrak H-4\pi M)
(M\beta+\mathfrak H-4\pi M\cos^2\theta).
}
$$

频率只通过比值 $q/k_z$ 依赖于波数。全部频率的上下界为

$$
\gamma(M\beta+\mathfrak H-4\pi M)
\leq\omega\leq
\gamma\sqrt{(M\beta+\mathfrak H-4\pi M)(M\beta+\mathfrak H)}.
$$

对有限的 $q>0$ 和 $k_z>0$，两端均为严格不等式。只有最低偶模允许 $k_zL\to0$。由偶模方程，

$$
qL=(k_zL)\tan(k_zL)\sim(k_zL)^2.
$$

因此 $q/k_z\to0$，即 $\theta\to0$，其频率趋于 $\Omega$，恰好等于垂直磁化平板的均匀共振频率。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. It is necessary to solve equation (2) for the potential $\psi^{(0)}$ within the slab, and the equation $\lambda \psi^{(e)} = 0$ for the potential outside the slab, with the boundary conditions

$$
\begin{array}{r}\psi^ {(i)} = \psi^ {(e)}, \partial \psi^ {(i)} / \partial z = \partial \psi^ {(e)} / \partial z \mathrm{for} z = \pm L,\\\psi^ {(e)} \rightarrow 0 \mathrm{as} | z | \rightarrow \infty ;\end{array}
$$

the z-axis is perpendicular to the slab surface, the plane z = 0 bisects the slab, and 2L is the slab thickness. Such a

<!-- Source PDF p. 286 -->

solution may be an even or odd function of z. In the first case,

$$
\psi^ {(i)} = A \cos k _ {z} z e ^ {i k _ {x} x}, \quad \psi^ {(e)} = B e ^ {- k _ {x} | z |} e ^ {i k _ {x} x},
$$

with $\mu k_{x}^{2} = -k_{z}^{2}$ (the wave vector is in the xz-plane); the boundary conditions give the relation.

$$
\tan k _ {z} L = k _ {x} / k _ {z}.\tag{3}
$$

In the second case,

$$
\psi^ {(i)} = A \sin k _ {z} z e ^ {i k _ {x} x}, \quad \psi^ {(e)} = \pm B e ^ {- k _ {x} | z |} e ^ {i k _ {x} x},
$$

and the boundary conditions give

$$
\tan k _ {z} L = - k _ {z} / k _ {x}.\tag{4}
$$

The demagnetizing factor of the slab is $n^{(s)} = 1$ , and the demagnetizing field is therefore $-4\pi M$ . With $\mu (\omega)$ from (1), we find the oscillation frequency

$$
\omega^ {2} = \gamma^ {2} (M \beta + \mathfrak {H} - 4 \pi M) (M \beta + \mathfrak {H} - 4 \pi M \cos^ {2} \theta),\tag{5}
$$

where $\theta$ is the angle between k and the z-axis. For any value of $k_{x}$ there is a discrete infinity of $k_{z}$ values given by the conditions (3) and (4). The corresponding frequencies are given by (5), and depend only on the ratio $k_{x}/k_{z}$ . All possible frequency values lie in the range

$$
\gamma (M \beta + \mathfrak {H} - 4 \pi M) \leqslant \omega \leqslant \gamma [ (M \beta + \mathfrak {H} - 4 \pi M) (M \beta + \mathfrak {H}) ] ^ {\frac {1}{2}}.
$$

As $k_z \to 0$ , only symmetrical oscillations are possible, and from (3) $k_x L \sim (k_z L)^2$ , i.e. is a second-order small quantity. Accordingly, we put $\theta = 0$ in (5) and obtain a frequency equal to the homogeneous resonance frequency, as it should be.

<!-- Source footnote, PDF p. 285 -->
† In Problems 2–4 the permeability of the substance is assumed to be given by the equations (1).

---
