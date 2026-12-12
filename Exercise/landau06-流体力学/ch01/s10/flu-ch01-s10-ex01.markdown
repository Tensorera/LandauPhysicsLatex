## 题面

> [中文第 6 卷 · §10 · 第 1 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex) / [英文第 6 卷 · §10 · 第 1 题 · 原书 PDF 第 33 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch01-ex-s10-problems.tex)

圆柱形容器以恒定角速度 $\Omega$ 绕竖直轴转动。容器内有受重力作用的不可压缩液体，液体相对于容器静止。求液体自由面的形状。

## 解答

### 解题思路

液体随容器一起转动，所以在惯性系中每个微元都有指向转轴的向心加速度。先用欧拉方程求压强分布，再从中取出与均匀外压相等的曲面。

### 压强分布与自由面

取圆柱轴为 $z$ 轴，向上为正，令 $r=\sqrt{x^2+y^2}$。液体以角速度 $\Omega$ 作刚体转动，速度为 $\mathbf v=(-\Omega y,\Omega x,0)$，其散度为零。流动在惯性系中是定常的，物质加速度为

$$
(\mathbf v\cdot\nabla)\mathbf v=-\Omega^2(x,y,0).
$$

设液体密度为 $\rho$，重力加速度大小为 $g$。将上式代入欧拉方程 $\rho D\mathbf v/Dt=-\nabla p-\rho g\mathbf e_z$，可得

$$
\frac{\partial p}{\partial x}=\rho\Omega^2x,\qquad
\frac{\partial p}{\partial y}=\rho\Omega^2y,\qquad
\frac{\partial p}{\partial z}=-\rho g.
$$

积分得 $p/\rho=\Omega^2r^2/2-gz+C$，其中 $C$ 为常数。按均匀外压下的自由面条件，令 $p=p_{\mathrm{外}}$，于是自由面满足

$$
z=z_0+\frac{\Omega^2r^2}{2g},
\qquad
z_0=\frac{C-p_{\mathrm{外}}/\rho}{g}.
$$

这是一张以圆柱轴为对称轴、开口向上的旋转抛物面。若自由面到达转轴，取其轴上最低点为坐标原点，就有 $z_0=0$。当 $\Omega=0$ 时，自由面恢复为水平面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let us take the axis of the cylinder as the z-axis. Then $v_{x} = -y\Omega$ , $v_{y} = x\Omega$ , $v_{z} = 0$ . The equation of continuity is satisfied identically, and Euler's equation (10.1) gives

$$
x \Omega^ {2} = \frac {1}{\rho} \frac {\partial p}{\partial x}, \quad y \Omega^ {2} = \frac {1}{\rho} \frac {\partial p}{\partial y}, \quad \frac {1}{\rho} \frac {\partial p}{\partial z} + g = 0.
$$

The general integral of these equations is

$$
p / \rho = \frac {1}{2} \Omega^ {2} (x ^ {2} + y ^ {2}) - g z + \text { constant }.
$$

At the free surface $p =$ constant, so that the surface is a paraboloid:

$$
z = \frac {1}{2} \Omega^ {2} (x ^ {2} + y ^ {2}) / g,
$$

the origin being taken at the lowest point of the surface.

---
