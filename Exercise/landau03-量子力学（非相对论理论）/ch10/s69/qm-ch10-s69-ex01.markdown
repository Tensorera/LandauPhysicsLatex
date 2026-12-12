## 题面

> [中文第 3 卷 · §69 · 第 1 题 · 原书 PDF 第 252 页 · TeX](../../../../ConvertedLatex%28CN%29/03Quantum%20Mechanics/chapters/ch10-ex-s69-problems.tex) / [英文第 3 卷 · §69 · 第 1 题 · 原书 PDF 第 273 页 · TeX](../../../../ConvertedLatex%28EN%29/03Quantum%20Mechanics/chapters/ch10-ex-s69-problems.tex)

氦原子和类氦离子都有两个电子，核电荷为 $+Ze$，其中氦原子对应 $Z=2$。在固定核近似下，采用原子单位，把电子间相互作用视为微扰，求基态能量的一级近似值。

## 解答

### 解题思路

先关掉电子间排斥，两个电子都可占据核电荷为 $Z$ 的 $1s$ 轨道。一级修正是 $1/r_{12}$ 在这个乘积态中的平均值，利用 $1s$ 密度的球对称性，可以先做角积分，再只积分其中一个电子离核较近的区域。

### 未受微扰的基态

记 $r_i$ 为第 $i$ 个电子到核的距离，$r_{12}=|\mathbf r_1-\mathbf r_2|$。哈密顿量为

$$
\hat H=\hat H_0+\hat V,\qquad
\hat H_0=\sum_{i=1}^{2}\left(-\frac12\nabla_i^2-\frac Z{r_i}\right),
\qquad
\hat V=\frac1{r_{12}}.
$$

单电子的归一化 $1s$ 函数为 $\phi_Z(r)=(Z^3/\pi)^{1/2}e^{-Zr}$，其能量为 $-Z^2/2$。两个电子可取自旋单态，使对称的空间乘积满足电子的总反对称性。因此

$$
E^{(0)}=-Z^2,\qquad
\Psi_0(\mathbf r_1,\mathbf r_2)=\phi_Z(r_1)\phi_Z(r_2)
=\frac{Z^3}{\pi}e^{-Z(r_1+r_2)}.
\tag{1}
$$

### 电子间排斥的一级修正

在固定的 $r_1,r_2$ 下，记两电子位置矢量的夹角为 $\theta$。库仑核对相对方向的平均值为

$$
\frac12\int_{-1}^{1}
\frac{\mathrm dt}{\sqrt{r_1^2+r_2^2-2r_1r_2t}}
=\frac{r_1+r_2-|r_1-r_2|}{2r_1r_2}
=\frac1{\max(r_1,r_2)},
\qquad t=\cos\theta.
$$

单电子的径向概率元是 $4Z^3 r^2e^{-2Zr}\mathrm dr$。利用两个电子的交换对称性，将 $r_1<r_2$ 区域的贡献乘以 $2$，有

$$
E^{(1)}=
32Z^6\int_0^\infty \mathrm dr_2\,r_2e^{-2Zr_2}
\int_0^{r_2}\mathrm dr_1\,r_1^2e^{-2Zr_1}.
$$

内层积分的上限是外层变量 $r_2$。交换积分次序，利用

$$
\int_{r_1}^\infty r_2e^{-2Zr_2}\,\mathrm dr_2
=e^{-2Zr_1}\left(\frac{r_1}{2Z}+\frac1{4Z^2}\right),
$$

得到

$$
\begin{aligned}
E^{(1)}
&=32Z^6\int_0^\infty
e^{-4Zr_1}\left(\frac{r_1^3}{2Z}+\frac{r_1^2}{4Z^2}\right)\mathrm dr_1\\
&=32Z^6\left(\frac{3!}{2Z(4Z)^4}+\frac{2!}{4Z^2(4Z)^3}\right)
=\frac{5Z}{8}.
\end{aligned}
$$

故基态能量的一级近似为

$$
\boxed{E\simeq -Z^2+\frac58Z.}
$$

排斥修正为正，使总能量升高。氦原子给出 $E\simeq-11/4=-2.75$ 原子单位，题给实际能量约为 $-2.90$ 原子单位，即 $-78.9\,\mathrm{eV}$。英文材料末式的 $Z/2$ 与一级修正及氦原子的数值均不相容，计算所得系数为 $5/8$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the ground state of the ion, both electrons are in s states. The unperturbed value of the energy is twice the ground level of a hydrogen-like ion (because of the two electrons):

$$
E ^ {(0)} = 2 (- \frac {1}{2} Z ^ {2}) = - Z ^ {2}.
$$

The correction in the first approximation is given by the mean value of the electron interaction energy in a state with wave function

$$
\psi = \psi_ {1} (r _ {1}) \psi_ {2} (r _ {2}) = \frac {Z ^ {3}}{\pi} e ^ {- Z (r _ {1} + r _ {2})}\tag{1}
$$

(the product of two hydrogen functions with $l = 0$ ). The integral

$$
E ^ {(1)} = \int \int \psi^ {2} \frac {1}{r _ {1 2}} \mathrm{d} V _ {1} \mathrm{d} V _ {2}
$$

is most simply calculated as

$$
\begin{array}{r l} E ^ {(1)} = 2 \int_ {0} ^ {\infty} \mathrm{d} V _ {2} \cdot \rho_ {2} \frac {1}{r _ {2}} \int_ {0} ^ {r _ {1}} \rho_ {1} \mathrm{d} V _ {1}, & \mathrm{d} V _ {1} = 4 \pi r _ {1} ^ {2} \mathrm{d} r _ {1}, \\ & \mathrm{d} V _ {2} = 4 \pi r _ {2} ^ {2} \mathrm{d} r _ {2}, \end{array}
$$

the energy of the charge distribution $\rho_{2}=|\psi_{2}|^{2}$ in the field of the spherically symmetric distribution $\rho_{1}=|\psi_{1}|^{2}$ ; the integrand with $dV_{2}$ is the energy of the charge $\rho_{2}(r_{2})$ in the field of the sphere $r_{1}<r_{2}$ , and the factor 2 takes account of the contribution from configurations in which $r_{1}>r_{2}$ . Thus we find $E^{(1)}=5Z/8$ , and finally

$$
E = E ^ {(0)} + E ^ {(1)} = - Z ^ {2} + \frac {1}{2} Z.
$$

For the helium atom $(Z = 2)$ this gives $-E = 11/4 = 2.75$ ; the actual value of the ground-state energy of this atom is $-E = 2.90$ atomic units = 78.9 eV

[Source: Quantum Mechanics, §69, Problem 1, English PDF pp. 273–274.]

---
