## 题面

> [中文第 6 卷 · §38 · 第 2 题 · 原书 PDF 第 186 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex) / [英文第 6 卷 · §38 · 第 2 题 · 原书 PDF 第 167 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch03-ex-s38-problems.tex)

求流体横向绕过无穷长物体时，远处尾迹之外的平均流动。均匀来流速度为 $U$，不可压缩流体的密度为 $\rho$，物体单位长度所受的阻力和升力分别为 $f_x$ 和 $f_y$。

## 解答

### 解题思路

把均匀来流扣除后，尾迹外的扰动流可用二维速度势表示。阻力决定外区势流补偿尾迹速度亏损所需的净通量，升力决定绕物体一周的环量。这两个条件分别确定对数项和角度项。

### 阻力确定径向流动

取 $x$ 轴沿来流，$z$ 轴沿物体的长度方向，$y$ 轴为横向。用 $(r,\varphi)$ 表示 $xy$ 平面内的极坐标，$\varphi$ 从正 $x$ 轴朝正 $y$ 轴增加。尾迹外的总速度写作 $U\boldsymbol e_x+\boldsymbol u$，其中

$$
\boldsymbol u=\nabla\Phi,
\qquad
\Delta\Phi=0.
$$

设远尾迹中的总轴向速度为 $V_x$。由轴向动量平衡，在远处速度亏损较小、尾迹压强已近似恢复时，

$$
f_x\simeq\rho\int_{\text{尾迹}}V_x(U-V_x)\,\mathrm dy
\simeq\rho U\int_{\text{尾迹}}(U-V_x)\,\mathrm dy.
$$

在 $xy$ 平面内取一个大圆作为控制轮廓。实际扰动速度通过整个轮廓的净通量为零，穿过下游尾迹的那段圆弧提供约为 $-\int_{\text{尾迹}}(U-V_x)\,\mathrm dy$ 的通量。其余外区圆弧的向外通量须补偿这个亏损。在将远处的窄尾迹压缩成一条割线的近似下，外区势流在大圆上的净通量为 $f_x/(\rho U)$。对应的柱面轴线沿物体的长度方向 $z$，此时径向通量才是每单位物体长度的通量。

二维拉普拉斯方程的轴对称径向解为 $\Phi_{\mathrm d}=C_{\mathrm d}\ln(r/r_0)$，其中 $r_0$ 是任意参考长度。由 $\partial_r\Phi_{\mathrm d}=C_{\mathrm d}/r$，大圆通量为 $2\pi C_{\mathrm d}$，故

$$
C_{\mathrm d}=\frac{f_x}{2\pi\rho U}.
$$

### 升力确定环量并给出外区速度

取下游尾迹为角坐标的割线，按第 1 侧 $\varphi_1=0^+$、第 2 侧 $\varphi_2=2\pi^-$ 编号。按这一约定，茹科夫斯基关系为

$$
f_y=\rho U(\Phi_1-\Phi_2).
$$

角度项 $\Phi_{\mathrm l}=C_{\mathrm l}\varphi$ 在割线外满足拉普拉斯方程，对应速度为 $(C_{\mathrm l}/r)\boldsymbol e_\varphi$，其势在割线两侧的差为 $\Phi_2-\Phi_1=2\pi C_{\mathrm l}$。于是 $C_{\mathrm l}=-f_y/(2\pi\rho U)$。

合并两项，远处尾迹外的主导扰动势和速度为

$$
\Phi=\frac{f_x\ln(r/r_0)-f_y\varphi}{2\pi\rho U},
$$

$$
u_r=\frac{f_x}{2\pi\rho U r},
\qquad
u_\varphi=-\frac{f_y}{2\pi\rho U r},
\qquad
u_z=0.
$$

这两项分别给出净通量和环量。与物体形状有关的高阶势流项，其速度在远处衰减得更快。若 $f_x>0$，从径向朝 $\varphi$ 增大的方向量取的扰动速度有向夹角为 $-\arctan(f_y/f_x)$。总速度还须加上均匀来流 $U\boldsymbol e_x$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Outside the wake we have potential flow; we shall denote the potential by $\Phi$ to distinguish it from the angle $\phi$ in the system of cylindrical polar coordinates which we take, with the z-axis along the length of the body. As in (21.16), we conclude that we must have

$$
\oint \mathbf {u} \cdot \mathrm{d} \mathbf {f} = \oint \operatorname{grad} \Phi \cdot \mathrm{d} \mathbf {f} = f _ {x} / \rho U,
$$

where now the integration is over the surface of a cylinder with large radius and unit length with its axis in the x-direction, and $f_{x}$ is the drag per unit length of the body. The solution of the two-dimensional Laplace's equation $\Delta\Phi = 0$ that satisfies this condition is $\Phi = (f_{x}/2\pi\rho U)\log r$ . Next, we have for the lift, by formula (38.2), $f_{y} = \rho U (\Phi_{1} - \Phi_{2})$ . The solution of Laplace's equation that diminishes least rapidly with increasing distance and has a discontinuity of the plane $\phi = 0$ is $\Phi = \text{constant} \times \phi = -\phi f_y / 2\pi\rho U$ , the constant being determined by $\phi_2 - \phi_1 = 2\pi$ . The flow is given by the sum of these two solutions, i.e.

<!-- Source PDF p. 168 -->

$$
\Phi = \frac {1}{2 \pi \rho U} (f _ {x} \log r - \phi f _ {y}).\tag{2}
$$

The cylindrical components of the velocity u are

$$
u _ {r} = \partial \Phi / \partial r = f _ {x} / 2 \pi \rho U r, \quad u _ {\phi} = (1 / r) \partial \Phi / \partial \phi = - f _ {y} / 2 \pi \rho U r.\tag{3}
$$

The velocity u is at a constant angle $\tan^{-1}(f_{y}/f_{x})$ to the r-direction.

---
