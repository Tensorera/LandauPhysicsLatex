## 题面

> [中文第 8 卷 · §43 · 第 1 题 · 原书 PDF 第 208 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex) / [英文第 8 卷 · §43 · 第 1 题 · 原书 PDF 第 164 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex)

立方铁磁体的易磁化方向沿立方体的三条棱，分别取为 $x,y,z$ 轴。壁两侧磁畴的磁化方向分别平行和反平行于 $z$ 轴。求下列两种畴壁的表面张力。

(a) 畴壁平行于 $(100)$ 面。

(b) 畴壁平行于 $(110)$ 面。

（E. M. 栗弗席兹，1944；L. 奈尔，1944。）

## 解答

### 解题思路

先根据壁面法向确定磁化可沿哪条路径转动而不产生退磁场。沿该路径把交换能和晶体各向异性能写成一个角度的函数，再利用一维变分的第一积分，把壁能化为对转角的积分。

### 自由能与表面张力的归一化

设 $\mathbf M=M\mathbf m$，$M$ 为常数，$\mathbf m$ 为单位矢量。以 $s$ 表示壁面法向坐标。忽略磁致伸缩能，采用交换能密度和立方各向异性能密度

$$
U_{\mathrm{ex}}=\frac{\alpha M^2}{2}
\left|\frac{\mathrm d\mathbf m}{\mathrm ds}\right|^2,
\qquad
U_{\mathrm{an}}=\frac{\beta M^2}{2}
\bigl(m_x^2m_y^2+m_x^2m_z^2+m_y^2m_z^2\bigr),
\qquad \alpha,\beta>0.
$$

给定材料里的能量密度带有 $M^2$，而所列 $\Delta$ 公式省去了这一因子。为明确归一化，以下用 $\sigma$ 表示单位面积的超额自由能，用 $\Delta=\sigma/M^2$ 对照题给的表面张力公式。

在两小问中，取 $\theta$ 为 $\mathbf M$ 与 $+z$ 轴的夹角。所用路径满足 $|\mathrm d\mathbf m/\mathrm ds|^2=\theta'^2$。记沿路径的各向异性能密度为 $W(\theta)$。由于自由能密度没有显式的 $s$ 依赖，欧拉方程有第一积分

$$
\frac{\alpha M^2}{2}\theta'^2-W(\theta)=\text{常数}=0.
$$

最后一个等号来自两侧均为均匀易磁化畴，即 $\theta'\to0$ 且 $W\to0$。于是交换能和各向异性能密度相等，沿单调路径积分得到

$$
\sigma=\int_{\theta_{\mathrm L}}^{\theta_{\mathrm R}}
\sqrt{2\alpha M^2W(\theta)}\,|\mathrm d\theta|.
$$

### (a) 平行于 $(100)$ 面的畴壁

壁平行于 $yz$ 平面，法向坐标为 $x$。取 $m_x=0$，则 $\nabla\cdot\mathbf M=\mathrm dM_x/\mathrm dx=0$。固定 $\theta$ 时，$m_x^2+m_y^2=\sin^2\theta$，各向异性能中的 $m_z^2(m_x^2+m_y^2)$ 固定，而 $m_x^2m_y^2\ge0$，故在 $yz$ 平面内转动同时使这部分各向异性能取到最低值。令 $\mathbf m=(0,\sin\theta,\cos\theta)$，得

$$
W(\theta)=\frac{\beta M^2}{2}\sin^2\theta\cos^2\theta.
$$

取 $\theta$ 随 $x$ 从 $0$ 增到 $\pi$，第一积分给出

$$
\theta'=\sqrt{\frac{\beta}{\alpha}}\sin\theta\,|\cos\theta|.
$$

在中间的易磁化方向 $\theta=\pi/2$，右端线性趋于零，故到达该方向所需的距离含有发散的积分 $\int \mathrm d\theta/|\theta-\pi/2|$。因此在这一近似下，单个 $180^\circ$ 壁没有有限宽度的平衡剖面。其能量下限由两个相距趋于无穷的 $90^\circ$ 壁给出，角度积分仍然有限：

$$
\boxed{
\Delta_{(100)}
=\sqrt{\alpha\beta}\int_0^\pi\sin\theta\,|\cos\theta|\,\mathrm d\theta
=2\sqrt{\alpha\beta}\int_0^{\pi/2}\sin\theta\cos\theta\,\mathrm d\theta
=\sqrt{\alpha\beta}.
}
$$

### (b) 平行于 $(110)$ 面的畴壁

对 $(110)$ 面，取面内横向单位矢量 $(\mathbf e_x-\mathbf e_y)/\sqrt2$。在磁静力能主导法向偏转代价的近似下，取磁化保持在壁面内：

$$
m_x=\frac{\sin\theta}{\sqrt2},\qquad
m_y=-\frac{\sin\theta}{\sqrt2},\qquad
m_z=\cos\theta.
$$

给定解答的 $m_x=m_y$ 对应立方对称等价的 $(1\bar 10)$ 面。这里的各向异性能只含分量的平方，两种取法给出相同的壁能。代入得

$$
\begin{aligned}
W(\theta)
&=\frac{\beta M^2}{2}
\left(\frac14\sin^4\theta+\sin^2\theta\cos^2\theta\right)\\
&=\frac{\beta M^2}{8}\sin^2\theta(1+3\cos^2\theta).
\end{aligned}
$$

取法向坐标 $\xi$ 从 $\theta=\pi$ 的一侧指向 $\theta=0$ 的一侧，并以 $\theta=\pi/2$ 处为原点。第一积分为

$$
\theta'^2=A\sin^2\theta(\cos^2\theta+B),
\qquad
A=\frac{3\beta}{4\alpha},\qquad B=\frac13,
$$

其中撇号表示对 $\xi$ 求导。令 $q=\cot\theta$，取 $\theta'<0$，则 $q'=\sqrt A\sqrt{B+(1+B)q^2}$。从 $q(0)=0$ 积分得

$$
\sinh\bigl(\sqrt{A(1+B)}\,\xi\bigr)
=\sqrt{\frac{1+B}{B}}\cot\theta,
\qquad
\sinh\bigl(\sqrt{\beta/\alpha}\,\xi\bigr)=2\cot\theta.
$$

此时 $\theta=\pi/2$ 处的各向异性能为正，磁化以有限的角度梯度通过壁中心。求壁能时令 $t=\cos\theta$，得到

$$
\begin{aligned}
\Delta_{(110)}
&=\alpha\sqrt A\int_0^\pi
\sin\theta\sqrt{\cos^2\theta+B}\,\mathrm d\theta\\
&=2\alpha\sqrt A\int_0^1\sqrt{t^2+B}\,\mathrm dt\\
&=\alpha\sqrt A\left[
\sqrt{1+B}+B\operatorname{arsinh}\frac1{\sqrt B}
\right].
\end{aligned}
$$

所以

$$
\boxed{
\Delta_{(110)}
=\sqrt{\alpha\beta}\left(1+\frac{\sqrt3}{6}\operatorname{arsinh}\sqrt3\right)
\simeq 1.38\sqrt{\alpha\beta}.
}
$$

两种壁的实际单位面积自由能均由 $\sigma_{(hkl)}=M^2\Delta_{(hkl)}$ 给出。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. (a) The domain wall is parallel to the yz-plane, all quantities in it depend only on the coordinate x, and the rotation of the vector M takes place in the yz-plane (as well as the argument in the text of §43 for uniaxial crystals, note that a departure of M from the yz-plane in this case would increase the anisotropy energy). Neglecting the magnetostriction energy, and using formula (43.2) for the non-uniformity energy and (40.7) for the anisotropy energy (with $K = \frac{1}{2}\beta M^{2}$ ). We find as the free energy of the wall

$$
\frac {1}{2} M ^ {2} \int_ {- \infty} ^ {\infty} (\alpha \theta^ {\prime 2} + \beta \sin^ {2} \theta \cos^ {2} \theta) \mathrm{d} x,
$$

where $\theta$ is the angle between M and the z-axis. The first integral of Euler's equation for the problem of minimizing this functional, which satisfies the boundary conditions (43.5), is of $\theta f^2 - \beta \sin^2\theta \cos^2\theta = 0$ , or $\theta' = \sqrt{(\theta / a)}\sin \theta$ [cos $\theta$ ]; by writing [cos $\theta$ ], we ensure that the angle $\theta$ varies monotonically in the transition layer. This equation has no solution that could describe the structure of a domain wall of finite width (which would demand an allowance for the magnetostriction energy; see Problem 2), but it is adequate for calculating the surface tension, which is not zero even with the above approximations:

$$
\Delta_ {(1 0 0)} = \sqrt {(\alpha \beta)}. 2 \int_ {0} ^ {\frac {1}{2} \pi} \sin \theta \cos \theta d \theta = \sqrt {(\alpha \beta)}.
$$

(b) The domain wall passes through the $z$ -axis at $45^{\circ}$ to the $x$ and $y$ axes. The need to avoid the presence of a considerable magnetic field again tends to keep the vector $\mathbf{M}$ in the wall plane. The magnetic anisotropy in this case, however, moves $\mathbf{M}$ slightly out of that plane. Nevertheless, since the anisotropy energy in a cubic crystal is assumed small, this deviation will be small and may with sufficient accuracy be neglected. Then $M_{z} = M_{y} = (M_{1}\sqrt{2})\sin \theta$ , $M_{z} = M\cos \theta$ , where $\theta$ is again the angle between $\mathbf{M}$ and the $z$ -axis, and the anisotropy energy is

$$
U _ {\mathrm{amiso}} = \frac {1}{8} \beta M ^ {2} \sin^ {2} \theta (3 \cos^ {2} \theta + 1).
$$

We can write down at once the first integral of Euler's equation for the variational problem:

$$
\theta^ {2} = A \sin^ {2} \theta (\cos^ {2} \theta + B),\tag{1}
$$

where $A = 3\beta$ $4\alpha, B = \frac{1}{3}$ , and the prime denotes differentiation with respect to the coordinate $(\xi, \text{say})$ normal to the wall plane. Hence, again using the conditions (43.5), we find the equation for the wall structure:

$$
\sinh \xi_ {\vee} ^ {'} [ A (1 + B) ] = \sqrt {\frac {1 + B}{B}} \cot \theta ,\tag{2}
$$

<!-- Source PDF p. 165 -->

i.e.

$$
\sinh \sqrt {(\beta / \alpha)} \xi = 2 \cot \theta .
$$

The surface tension is

$$
\Delta = \alpha \sqrt {A} \bigl \{\sqrt {(1 + B) + B \sinh^ {- 1} B ^ {- \frac {1}{2}}} \bigr \},\tag{3}
$$

or, with the above values of $A$ and $B$ ,

$$
\Delta_ {(1 1 0)} = 1. 3 8 \sqrt {(\alpha \beta)}.
$$

---
