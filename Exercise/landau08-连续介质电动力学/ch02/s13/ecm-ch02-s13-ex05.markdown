## 题面

> [中文第 8 卷 · §13 · 第 5 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex) / [英文第 8 卷 · §13 · 第 5 题 · 原书 PDF 第 71 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s13-problems.tex)

半径为 $a$ 的各向异性介电球置于真空中的均匀外电场 $\mathbf E_0$ 内。介质无热释电性。求作用在球上的力矩。采用高斯单位制。

## 解答

### 解题思路

球的退极化场与均匀极化成正比，而各主轴方向上的极化响应可以不同。先求球的感应偶极矩 $\mathbf p$，再用 $\mathbf p\times\mathbf E_0$ 求力矩。

### 求球内场和感应偶极矩

均匀极化的球在内部产生退极化场 $-4\pi\mathbf P/3$。这可由球外偶极势 $\varphi=\mathbf p\cdot\mathbf r/r^3$ 在球面上的值看出：取 $\mathbf p=(4\pi a^3/3)\mathbf P$，与之连续的内部电势为 $(4\pi/3)\mathbf P\cdot\mathbf r$。这个内场与外部偶极场还给出法向电场跃变 $4\pi\mathbf P\cdot\mathbf n$，恰好对应球面的束缚电荷。

因此 $\mathbf E_{\mathrm{in}}=\mathbf E_0-4\pi\mathbf P/3$。取坐标轴沿介电张量的主轴，由 $4\pi P_i=(\varepsilon^{(i)}-1)E_{\mathrm{in},i}$ 得

$$
E_{\mathrm{in},i}=\frac{3E_{0i}}{\varepsilon^{(i)}+2},\qquad
p_i=\frac{4\pi a^3}{3}P_i
=a^3\frac{\varepsilon^{(i)}-1}{\varepsilon^{(i)}+2}E_{0i},
\qquad i=x,y,z.
$$

### 计算三个力矩分量

均匀外场对电荷分布的力矩为 $\mathbf K=\mathbf p\times\mathbf E_0$。例如，$K_z=p_xE_{0y}-p_yE_{0x}$，其中介电系数之差可化为

$$
\frac{\varepsilon^{(x)}-1}{\varepsilon^{(x)}+2}
-\frac{\varepsilon^{(y)}-1}{\varepsilon^{(y)}+2}
=\frac{3(\varepsilon^{(x)}-\varepsilon^{(y)})}
{(\varepsilon^{(x)}+2)(\varepsilon^{(y)}+2)}.
$$

三个分量为

$$
\boxed{
\begin{aligned}
K_x&=3a^3 E_{0y}E_{0z}
\frac{\varepsilon^{(y)}-\varepsilon^{(z)}}
     {(\varepsilon^{(y)}+2)(\varepsilon^{(z)}+2)},\\
K_y&=3a^3 E_{0z}E_{0x}
\frac{\varepsilon^{(z)}-\varepsilon^{(x)}}
     {(\varepsilon^{(z)}+2)(\varepsilon^{(x)}+2)},\\
K_z&=3a^3 E_{0x}E_{0y}
\frac{\varepsilon^{(x)}-\varepsilon^{(y)}}
     {(\varepsilon^{(x)}+2)(\varepsilon^{(y)}+2)} .
\end{aligned}
}
$$

外场沿任一主轴时，$\mathbf p$ 与 $\mathbf E_0$ 平行，力矩为零。各向同性时，任意方向的外场都给出零力矩。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to (8.2) we have for the field inside the sphere $E_{x} = 3\mathfrak{E}_{x} / (\varepsilon^{(x)} + 2)$ , and similarly for $E_{y}$ , $E_{z}$ . Here the axes of $x, y, z$ are taken to be the principal axes of the tensor $\varepsilon_{ik}$ . Hence the components of the dipole moment of the sphere are

$$
\mathcal {P} _ {x} = \frac {4}{3} \pi a ^ {3} P _ {x} = \frac {\varepsilon^ {(x)} - 1}{\varepsilon^ {(x)} + 2} a ^ {3} \mathfrak {E} _ {x}, \text { etc. }
$$

The components of the torque on the sphere are

$$
K _ {z} = (\mathcal {P} \times \mathfrak {E}) _ {z} = 3 a ^ {3} \mathfrak {E} _ {x} \mathfrak {E} _ {y} (\varepsilon^ {(x)} - \varepsilon^ {(y)}) / (\varepsilon^ {(x)} + 2) (\varepsilon^ {(y)} + 2),
$$

and similarly for $K_{x}, K_{y}$ .

<!-- Source footnote, PDF p. 70 -->
‡ In Problems 2–6 the anisotropic dielectric is assumed to be non-pyroelectric.

---
