## 题面

> [中文第 8 卷 · §43 · 第 2 题 · 原书 PDF 第 209 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex) / [英文第 8 卷 · §43 · 第 2 题 · 原书 PDF 第 165 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex)

求平行于 $(100)$ 面的 $180^\circ$ 磁畴壁的结构。晶体为以立方体棱为易磁化轴的立方铁磁体，两侧磁畴分别沿 $+z$ 和 $-z$ 方向磁化。该壁在忽略磁致伸缩能时的表面张力已在第 1 题 (a) 中求出。本题须计入磁致伸缩能，以确定有限宽度的磁化剖面。（E. M. 栗弗席兹，1944。）

## 解答

### 解题思路

先求一维弹性平衡允许畴壁采用什么应变。壁面内的应变受两侧磁畴约束，无法跟随局部磁化自由改变。把这一约束代回磁弹性能，就能求出磁化经过 $\theta=\pi/2$ 时的额外能量，再用它积分得到壁的剖面。

### 相容性和力学平衡

取 $x$ 为法向坐标，$\mathbf M=M(0,\sin\theta,\cos\theta)$，其中 $M$ 为磁化强度的大小。记 $u_{ik}$ 为小应变，$m_i=M_i/M$。本题所用磁弹能和弹性能密度为

$$
\begin{aligned}
U_{\mathrm{m-el}}&=
b_1(u_{yy}m_y^2+u_{zz}m_z^2)+2b_2u_{yz}m_y m_z,\\
U_{\mathrm{el}}&=
\frac{\lambda_1}{2}(u_{xx}^2+u_{yy}^2+u_{zz}^2)
+\frac{\lambda_2}{2}(u_{xx}+u_{yy}+u_{zz})^2
+\lambda_3(u_{xy}^2+u_{xz}^2+u_{yz}^2).
\end{aligned}
$$

在平直的无限壁模型中，应变只依赖于 $x$。应变来自单值位移，因此对任意面内指标 $a,b\in\{y,z\}$，相容性要求

$$
\partial_x^2u_{ab}
=\partial_x\partial_a u_{xb}+\partial_x\partial_b u_{xa}
-\partial_a\partial_b u_{xx}=0.
$$

所以 $u_{yy},u_{zz},u_{yz}$ 至多随 $x$ 线性变化。它们在两侧远处均有有限极限，因而都是常数。

无体力时，力学平衡 $\partial_k\sigma_{ik}=0$ 化为 $\partial_x\sigma_{ix}=0$。远处磁畴可自由达到各自的平衡应变，应力为零，因此壁内处处有 $\sigma_{xx}=\sigma_{xy}=\sigma_{xz}=0$。这里远处为零的是应力。按所写自由能以同一个参考晶格定义 $u_{ik}$，远处仍可有自发磁致伸缩应变。由上述三个应力条件得

$$
u_{xy}=u_{xz}=0,\qquad
(\lambda_1+\lambda_2)u_{xx}+\lambda_2(u_{yy}+u_{zz})=0.
$$

故所有应变分量都是常数。远处 $m_y=0$、$m_z^2=1$。由 $\sigma_{yz}=0$ 得 $u_{yz}=0$，再由 $\sigma_{zz}-\sigma_{yy}=0$ 得

$$
\lambda_1(u_{zz}-u_{yy})+b_1=0,
\qquad
u_{yy}-u_{zz}=\frac{b_1}{\lambda_1}.
$$

壁内只要求三个法向牵引分量为零，面内应力可以随磁化方向变化。

### 磁化剖面

均匀应变下，纯弹性能在各处相同。以远处磁畴为能量零点，磁弹能的超额部分为

$$
b_1\bigl(u_{yy}\sin^2\theta+u_{zz}\cos^2\theta-u_{zz}\bigr)
=\frac{b_1^2}{\lambda_1}\sin^2\theta.
$$

记 $\alpha$ 为交换能系数，$\beta$ 为立方各向异性能系数。加上交换能和第 1 题 (a) 的各向异性能，单位体积的超额自由能为

$$
f=\frac{\alpha M^2}{2}\theta'^2+
\frac{\beta M^2}{2}\sin^2\theta\cos^2\theta+
\frac{b_1^2}{\lambda_1}\sin^2\theta.
$$

撇号表示对 $x$ 求导。由于 $f$ 不显含 $x$，且两侧 $\theta'\to0$、$\sin\theta\to0$，第一积分使交换能密度等于后两项之和：

$$
\theta'^2=A\sin^2\theta(\cos^2\theta+B),
\qquad
A=\frac{\beta}{\alpha},
\qquad
B=\frac{2b_1^2}{\lambda_1\beta M^2}.
$$

取 $\theta(-\infty)=\pi$、$\theta(+\infty)=0$，并令 $\theta(0)=\pi/2$。令 $q=\cot\theta$，则

$$
\frac{\mathrm dq}{\sqrt{B+(1+B)q^2}}=\sqrt A\,\mathrm dx.
$$

从壁中心积分，得到该能量模型中的剖面

$$
\boxed{
\cot\theta(x)=\sqrt{\frac{B}{1+B}}\,
\sinh\!\left(\sqrt{\frac{\beta}{\alpha}(1+B)}\,x\right).
}
$$

指定 $0<\theta<\pi$ 后，此式和 $\mathbf M=M(0,\sin\theta,\cos\theta)$ 唯一确定所取转向的磁化剖面。$B\ll1$ 时，在因子 $1+B$ 中取领先阶，得题给的近似形式

$$
\sinh\bigl(\sqrt{\beta/\alpha}\,x\bigr)
\simeq \sqrt{\frac{\lambda_1\beta M^2}{2b_1^2}}\,\cot\theta(x).
$$

### 宽度与弱磁致伸缩极限

畴壁剖面以渐近尾部接到两侧均匀磁畴。可用 $\theta=3\pi/4$ 和 $\theta=\pi/4$ 两点的间距定义特征宽度。这两点分别有 $q=-1$ 和 $q=1$，于是

$$
\delta=\frac{2}{\sqrt{A(1+B)}}\,
\operatorname{arsinh}\sqrt{\frac{1+B}{B}}.
$$

当 $B\ll1$ 时，$\operatorname{arsinh}z\simeq\ln(2z)$，因此在对数领先阶

$$
\boxed{
\delta\sim \sqrt{\frac{\alpha}{\beta}}\ln\frac1B
\sim \sqrt{\frac{\alpha}{\beta}}
\ln\frac{\lambda_1\beta M^2}{b_1^2}.
}
$$

例如，室温下铁的 $B\approx2\times10^{-3}$。当 $b_1\to0$，中间区域的磁化趋于 $\theta=\pi/2$，两段主要转动区域之间的距离趋于无穷，$180^\circ$ 壁分解为两个彼此远离的 $90^\circ$ 壁。此时角度积分中的 $\sqrt{\cos^2\theta+B}$ 趋于 $|\cos\theta|$，故单位面积自由能趋于第 1 题 (a) 的 $M^2\sqrt{\alpha\beta}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As already mentioned, a non-zero width of this wall occurs only when the magnetostriction energy is taken into account. The structure of the wall is determined by the condition for the free energy $\tilde{\mathcal{F}}$ to be a minimum; the free energy density $\tilde{F}$ is to be expressed in terms of $u_{\mathrm{ik}}$ (cf. the fourth footnote to §43). The corresponding expressions for the magnetoelastic and elastic energies are analogous to (42.2) and (42.3) with different coefficients:

$$
\begin{array}{r} U _ {\mathrm{m-el}} = b _ {1} (u _ {y y} m _ {y} ^ {2} + u _ {z z} m _ {z} ^ {2}) + 2 b _ {2} u _ {y z} m _ {y} m _ {z}, \\ U _ {\mathrm{el}} = \frac {1}{2} \lambda_ {1} (u _ {x x} ^ {2} + u _ {y y} ^ {2} + u _ {z z} ^ {2}) + \frac {1}{2} \lambda_ {2} (u _ {x x} + u _ {y y} + u _ {z z}) ^ {2} + \lambda_ {3} (u _ {x y} ^ {2} + u _ {x z} ^ {2} + u _ {y z} ^ {2}); \end{array}
$$

here we have put $m_{x}=0$ .

Not only the magnetization distribution but also the strain in the transition layer must be a function of x only. It follows that the y and z components of the displacement vector u must have the form $u_{y} = constant \times y$ , $u_{y} = constant \times z$ ; if the constants here were replaced by functions of x, then $u_{y}$ and $u_{z}$ would depend on y or z. Thus $u_{y}, u_{z}$ and $u_{z}$ are constants. From the general equations of elastic equilibrium, $\partial_{\sigma_{y}}/u_{x} = 0$ , it follows that $\sigma_{y} = 0$ ; at x = $\pm \infty$ , where the strain is zero, we must have $\sigma_{a} = 0$ , and therefore $\sigma_{z} = \sigma_{yz} - \sigma_{yz} = 0$ everywhere. Calculating these components of the stress tensor as the derivatives $\sigma_{a} = e^{j2}/\partial u_{a}$ , we find that $u_{y} = u_{z} = 0$ , $u_{x} = constant$ . Thus all the $u_{y}$ are in fact constant. It is therefore sufficient to calculate their values at infinity, where all the $\sigma_{a} = 0$ , $m_{y} = 0$ , $m_{z} = \pm 1$ . The equations $\sigma_{yz} = 0$ , $\sigma_{xz} = \sigma_{yz} = 0$ give

$$
u _ {y z} = 0, u _ {y y} - u _ {z z} = b _ {1} / \lambda_ {1}.
$$

Omitting the constant terms from $U_{\mathrm{m - ef}}$ and $U_{\mathrm{ef}}$ , we find that the further term $U_{\mathrm{m - ef}} = (b_1^2 / \lambda_1)\sin^2\theta$ is to be added to $U_{\mathrm{non - u}} + U_{\mathrm{ariso}}$ . The determination of $\theta (\alpha)$ thus amounts to solving equation (1) with $A = \beta /\alpha$ , $B = 2b_1^2 /\lambda_1\beta M^2$ . The constant $B$ , which represents the ratio of the magnetostriction and anisotropy energies, is small. Putting $B = 0$ in (3), we obtain the value of $\Delta_{1(100)}$ already found in Problem 1(a). From (2) we find as the distribution of magnetization in the wall

$$
\sinh \sqrt {(\beta / \alpha) x} = \sqrt {(\lambda_ {1} \beta M ^ {2} / 2 b _ {1} ^ {2}) \cot \theta}.
$$

The width of this distribution,

$$
\delta \sim \sqrt {(\alpha / \beta) \log (\lambda_ {1} \beta M ^ {2} / b _ {1} {} ^ {2})},
$$

depends considerably on the magnetostriction constant.‡

<!-- Source footnote, PDF p. 165 -->
$^{\dagger}$ For example, in iron at room temperature $B \sim 2 \times 10^{-3}$ .

<!-- Source footnote, PDF p. 165 -->
‡ As $b_{1} \to 0$ , this 180-degree wall (as regards the angle of rotation of the vector M in it) decays, as it were, into two 90-degree walls, separated by a region with $\theta = \frac{1}{2}\pi$ which tends to infinity.

---
