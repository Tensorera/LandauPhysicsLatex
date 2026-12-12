## 题面

> [中文第 7 卷 · §16 · 第 1 题 · 原书 PDF 第 85 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex) / [英文第 7 卷 · §16 · 第 1 题 · 原书 PDF 第 84 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s16-problems.tex)

求半径为 $R$ 的实心圆截面杆的扭转刚度。

## 解答

### 解题思路

扭转刚度是扭矩与单位长度扭角之比。先构造满足圆周自由边界条件的应力函数，由其梯度得到剪应力，再对截面积分求扭矩。

### 应力函数、扭矩与截面翘曲

取杆轴为 $z$ 轴，截面中心为原点，设 $\tau$ 为单位长度扭角，$\mu$ 为剪切模量。在线性均匀扭转中，采用位移和应力函数约定

$$
\begin{aligned}
&u_x=-\tau zy,\qquad u_y=\tau zx,\qquad u_z=\tau\psi(x,y),\\
&\sigma_{xz}=\mu\tau(\psi_x-y)=2\mu\tau\chi_y,\qquad
\sigma_{yz}=\mu\tau(\psi_y+x)=-2\mu\tau\chi_x.
\end{aligned}
$$

下标 $x,y$ 表示偏导。用 $\psi_{xy}=\psi_{yx}$ 消去翘曲函数 $\psi$，得到 $\nabla^2\chi=-1$。自由侧面上 $\sigma_{xz}n_x+\sigma_{yz}n_y=0$，即 $\chi$ 沿截面边界为常数。对实心圆截面可取该常数为零。满足方程与边界条件的解为

$$
\chi=\frac{R^2-x^2-y^2}{4}.
$$

因此 $\sigma_{xz}=-\mu\tau y$、$\sigma_{yz}=\mu\tau x$。以 $M$ 表示绕杆轴的扭矩，则

$$
M=\int_A(x\sigma_{yz}-y\sigma_{xz})\,\mathrm dA
=\mu\tau\,2\pi\int_0^Rr^3\,\mathrm dr.
$$

故扭转刚度为

$$
\boxed{C=\frac{M}{\tau}=\frac{\pi\mu R^4}{2}.}
$$

代回剪应力与位移的关系可得 $\psi_x=\psi_y=0$。常数 $\psi$ 只产生整体轴向平移，可以取为零，因此圆截面扭转后仍保持平面。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The solutions of Problems 1–4 are formally identical with those of problems of the motion of a viscous fluid in a pipe of corresponding cross-section (see the last footnote to this section). The discharge Q is here represented by C.

For a rod of circular cross-section we have, taking the origin at the centre of the circle, $\chi = \frac{1}{4}(R^{2} - x^{2} - y^{2})$ , and the torsional rigidity is $C = \frac{1}{2}\mu\pi R^{4}$ . For the function $\psi$ we have, from (16.10), $\psi = constant$ . A constant $\psi$ , however, corresponds by (16.4) to a simple displacement of the whole rod along the z-axis, and so we can suppose that $\psi = 0$ . Thus the transverse sections of a circular rod undergoing torsion remain plane.

---
