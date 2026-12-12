## 题面

> [中文第 7 卷 · §15 · 第 4 题 · 原书 PDF 第 79 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex) / [英文第 7 卷 · §15 · 第 4 题 · 原书 PDF 第 77 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s15-problems.tex)

如图 12，一个球冠形薄壳的自由边缘支放在固定支台上。求壳在自身重量 $Q$ 作用下的竖直挠度。设球面的半径为 $R$，壳厚为 $h$，从球冠对称轴到边缘量得的半张角为 $\alpha$。

![原书图 12](<../../../../ConvertedLatex(CN)/07Theory of Elasticity/images/p0079-1377.jpg>)

## 解答

### 解题思路

支台沿边缘传递支承力，边缘附近的法向位移既改变球壳的环向周长，也使壳面沿经向弯曲。把这一区域近似为沿支承线展开的窄条，用拉伸能与弯曲能建立方程，再由自由转动和支反力确定边缘位移。

### 边缘区域的能量与方程

设 $x$ 为从支承线沿壳面向球冠内部量取的距离，$\zeta(x)$ 为相对球冠内部整体平移的外法向位移。记支承线长为 $L_e=2\pi R\sin\alpha$，杨氏模量为 $E$，泊松比为 $\nu$，弯曲刚度为

$$
D=\frac{Eh^3}{12(1-\nu^2)}.
$$

在边缘变形的衰减距离远小于球冠的经向跨度及支承圈半径时，可把支承线长度视为常数，并将积分上限延至无穷远。边缘修正的环向应变约为 $\zeta/R$。经向切向位移虽小，它的梯度仍可使经向膜力的修正在首阶近似下消失。因此，按单向应力计入的拉伸能密度为 $E(\zeta/R)^2/2$。经向曲率修正以 $\zeta''$ 为主，其中撇号表示对 $x$ 求导。两项弹性能分别为

$$
U_s=\frac{L_e Eh}{2R^2}\int_0^\infty\zeta^2\,\mathrm dx,\qquad
U_b=\frac{L_e D}{2}\int_0^\infty(\zeta'')^2\,\mathrm dx.
$$

整个支台承担重量 $Q$，支承力在边缘外法线上的总投影为 $Q\cos\alpha$。在这里求的是局部边缘修正，壳面上平滑分布的自重主要由球冠内部的膜应力平衡。对边缘修正的势能 $U_s+U_b-Q\cos\alpha\,\zeta(0)$ 取变分，将弯曲项分部积分两次，得到

$$
\delta\Pi
=L_e\int_0^\infty
\left(D\zeta''''+\frac{Eh}{R^2}\zeta\right)\delta\zeta\,\mathrm dx
+L_e\left[D\zeta''\delta\zeta'-D\zeta'''\delta\zeta\right]_0^\infty
-Q\cos\alpha\,\delta\zeta(0).
$$

于是边缘区域的方程和边界条件为

$$
\begin{aligned}
&\zeta''''+\frac{12(1-\nu^2)}{h^2R^2}\zeta=0,
\qquad \zeta(x)\longrightarrow0\quad(x\to\infty),\\
&\zeta''(0)=0,\qquad L_eD\zeta'''(0)=Q\cos\alpha.
\end{aligned}
$$

第二行的两个条件分别表示支台不施加弯矩，以及边缘弯曲剪力与支反力的法向分量相平衡。

### 衰减解与竖直挠度

令 $\kappa=[3(1-\nu^2)/(h^2R^2)]^{1/4}$，方程的衰减解为

$$
\zeta=e^{-\kappa x}(A\cos\kappa x+B\sin\kappa x).
$$

由 $\zeta''(0)=-2\kappa^2B=0$ 得 $B=0$。此时 $\zeta'''(0)=2\kappa^3A$，再用 $4D\kappa^4=Eh/R^2$ 化简，得到

$$
A=\frac{Q\cos\alpha}{2L_eD\kappa^3}
=\frac{Q\cot\alpha}{\pi Eh}\,R\kappa.
$$

边缘高度由支台固定。边缘相对球冠内部的升高量为 $A\cos\alpha$，所以在这一近似下，球冠内部的竖直下沉量为

$$
\boxed{
d=A\cos\alpha
=\frac{Q\cos\alpha\,\cot\alpha}{\pi Eh}
\left[\frac{3(1-\nu^2)R^2}{h^2}\right]^{1/4}.
}
$$

所给中英文解答的振幅根式中都出现了 $8\pi$。按同一材料给出的支承线长度和剪力边界条件，振幅应为上面的 $Q R\kappa\cot\alpha/(\pi Eh)$。若把 $1/\pi$ 收入四次根，分母应为 $\pi^4$。当 $Q\cos\alpha=0$ 时，这一边缘弯曲项消失，该式只给出边缘弯曲对挠度的贡献。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The main deformation occurs near the edge, which is bent as shown by the dashed line in Fig. 12. The displacement $u_{\theta}$ is small compared with the radial displacement $u_r \equiv \zeta$ . Since $\zeta$ decreases rapidly as we move away from the supported edge, the deformation can be regarded as that of a long flat plate (of length $2\pi R\sin \alpha$ ). This deformation is composed of a bending and a stretching of the plate. The relative extension at each point is $\zeta / R$ ( $R$ being the radius of the shell), and therefore the stretching energy is $E\zeta^2 / 2R^2$ per unit volume. Using as the independent variable the distance $x$ from the line of support, we have for the total stretching energy

$$
F _ {1, \mathrm{pl}} = 2 \pi R \sin \alpha \frac {E h}{2 R ^ {2}} \int \zeta^ {2} \mathrm{d} x.
$$

The bending energy is

$$
F _ {2, \mathrm{pl}} = 2 \pi R \sin \alpha \frac {E h ^ {3}}{2 4 (1 - \sigma^ {2})} \int \left(\frac {\mathrm{d} ^ {2} \zeta}{\mathrm{d} x ^ {2}}\right) ^ {2} \mathrm{d} x.
$$

Varying the sum $F_{\mathrm{pl}} = F_{1,\mathrm{pl}} + F_{2,\mathrm{pl}}$ with respect to $\zeta$ , we obtain

$$
\frac {\mathrm{d} ^ {4} \zeta}{\mathrm{d} x ^ {4}} + \frac {1 2 (1 - \sigma^ {2})}{h ^ {2} R ^ {2}} \zeta = 0.
$$

For $x \to \infty$ , $\zeta$ must tend to zero, and for x = 0 we must have the boundary conditions of zero moment of the forces ( $\zeta'' = 0$ ) and equality of the normal force and the corresponding component of the force of gravity:

$$
2 \pi R \sin \alpha \frac {E h ^ {3}}{1 2 (1 - \sigma^ {2})} \zeta^ {\prime \prime \prime} = Q \cos \alpha .
$$

The solution which satisfies these conditions is $\zeta = Ae^{-\kappa x}\cos \kappa x$ , where

$$
\kappa = \left[ \frac {3 (1 - \sigma^ {2})}{h ^ {2} R ^ {2}} \right] ^ {1 / 4}, \quad A = \frac {Q \cot \alpha}{E h} \left[ \frac {3 R ^ {2} (1 - \sigma^ {2})}{8 \pi h ^ {2}} \right] ^ {1 / 4}.
$$

The bending of the shell is

$$
d = \zeta (0) \cos \alpha = A \cos \alpha .
$$

---
