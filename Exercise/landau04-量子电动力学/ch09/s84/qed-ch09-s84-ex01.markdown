## 题面

> [中文第 4 卷 · §84 · 第 1 题 · 原书 PDF 第 360 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s84-problems.tex) / [英文第 4 卷 · §84 · 第 1 题 · 原书 PDF 第 360 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s84-problems.tex)

求仲态电子偶素能级的精细结构（В. Б. Берестецкий，1949）。仲态电子偶素的总自旋为 $S=0$，所以总角动量 $j=l$，对给定主量子数 $n$ 有 $l=0,1,\ldots,n-1$。计算时采用原子单位较方便。

题附注指出，正态电子偶素的精细结构见 А. А. Соколов、В. Н. Цытович，ЖЭТФ 第 24 卷，第 253 页（1953）。

## 解答

### 解题思路

把相对论动能、轨道相互作用和接触相互作用视为微扰，用未微扰的库仑波函数取平均。$\mathbf p^4$ 的期望值可借助薛定谔方程化成径向平均值，而轨道相互作用中的径向二阶导数会在 $l=0$ 时产生一个必须保留的原点边界项。

### 未微扰态与精细结构算符

取长度单位 $a_0=\hbar^2/(me^2)$ 和能量单位 $E_{\rm H}=me^4/\hbar^2$，其中 $m$ 是电子质量，$\alpha=e^2/(\hbar c)$。电子和正电子的约化质量为 $m/2$，所以相对运动的哈密顿量在原子单位下为
$$
H_0=\mathbf p^2-\frac1r,\qquad
E_0=-\frac{1}{4n^2},\qquad
\mathbf p^2\psi=\left(E_0+\frac1r\right)\psi.
$$
在自旋单态中，含总自旋的自旋–轨道项以及自旋张量项的平均值为零，单光子虚湮没接触项也为零。相关的无量纲微扰可写成
$$
\delta H=\alpha^2\left[
-\frac{\mathbf p^4}{4}
-\frac12 p_i\left(\frac{\delta_{ij}}r+\frac{r_ir_j}{r^3}\right)p_j
-\pi\delta^3(\mathbf r)
\right],
$$
其中重复的空间指标求和。第一项来自两个粒子的相对论动能展开。接触项中，两个达尔文项合计为 $+\pi\alpha^2\delta^3(\mathbf r)$，磁接触项为 $(8\pi/3)\alpha^2(\mathbf S_e\cdot\mathbf S_p)\delta^3(\mathbf r)$。自旋算符以 $\hbar$ 为单位，单态的 $\mathbf S_e\cdot\mathbf S_p=-3/4$，两项相加得到上式的接触系数。

### 动能与轨道项的期望值

记 $\langle\cdot\rangle$ 为在归一化库仑态 $\psi$ 中的期望值。由 $\mathbf p^2$ 的厄米性，
$$
\langle\mathbf p^4\rangle
=\int|\mathbf p^2\psi|^2\,\mathrm d^3r
=E_0^2+2E_0\langle r^{-1}\rangle+\langle r^{-2}\rangle.
$$
若直接用乘积法则展开 $\mathbf p^4\psi$，也可得到这一结果。由于 $\mathbf p^2=-\nabla^2$，交叉微分项为 $-2\nabla(1/r)\cdot\nabla\psi=2r^{-2}\partial_r\psi$，其平均值与 $\nabla^2(1/r)=-4\pi\delta^3(\mathbf r)$ 产生的贡献正好相消。

令 $F_{ij}=\delta_{ij}/r+r_ir_j/r^3$。因 $\partial_i F_{ij}=0$，轨道项中有
$$
p_iF_{ij}p_j\psi=\frac{1}{r}\mathbf p^2\psi-\frac1r\partial_r^2\psi.
$$
库仑径向方程给出
$$
-\frac1r\partial_r^2\psi
=\left(\frac{E_0}{r}+\frac1{r^2}\right)\psi
+\frac{2}{r^2}\partial_r\psi-\frac{l(l+1)}{r^3}\psi.
$$
对定态，径向波函数可取为实函数，因此径向一阶导数项的平均值为
$$
\int_0^\infty\!\mathrm dr\int\!\mathrm d\Omega\;\partial_r|\psi|^2
=-4\pi|\psi(0)|^2.
$$
当 $l>0$ 时原点波函数为零；当 $l=0$ 时角动量项在取平均以前就为零。于是令 $R_k=\langle r^{-k}\rangle$，有
$$
\langle p_iF_{ij}p_j\rangle
=2(E_0R_1+R_2)-4\pi|\psi(0)|^2-l(l+1)R_3,
$$
其中 $l(l+1)R_3$ 只在 $l>0$ 时计算。

### 代入库仑矩并恢复能量单位

把氢样径向积分中的玻尔半径换成电子偶素的 $2a_0$，在所用原子单位下得到
$$
R_1=\frac1{2n^2},\qquad
R_2=\frac1{2n^3(2l+1)},\qquad
R_3=\frac1{4n^3l(l+1)(2l+1)}\quad(l>0),\qquad
|\psi(0)|^2=\frac{\delta_{l0}}{8\pi n^3}.
$$
将这些期望值代入微扰，
$$
\frac{\langle\delta H\rangle}{\alpha^2}
=-\frac{E_0^2}{4}-\frac32E_0 R_1-\frac54R_2
+\frac12 l(l+1)R_3+\pi|\psi(0)|^2.
$$
前两项合为 $11/(64n^4)$。当 $l>0$ 时，$R_2$ 和 $R_3$ 项合为 $-1/[2n^3(2l+1)]$。当 $l=0$ 时，$R_2$ 项与接触项合为 $-5/(8n^3)+1/(8n^3)=-1/(2n^3)$。故两种情形可以写成同一个式子。以自由电子和正电子的静能之和为能量零点，
$$
\boxed{
E_{nl}=\frac{me^4}{\hbar^2}
\left[
-\frac1{4n^2}
-\frac{\alpha^2}{2n^3}
\left(\frac1{2l+1}-\frac{11}{32n}\right)
\right],
\qquad l=0,\ldots,n-1.}
$$
题给中英文末式把无量纲的库仑能与带能量单位的精细结构项直接相加。用原子单位表示时应整体除以 $E_{\rm H}$，用有量纲能量表示时则应像上式一样给两项都乘上 $E_{\rm H}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The required level splitting energy is given by the mean values of the correction terms in the Hamiltonian (84.1), calculated by means of the wave functions of the unperturbed states with different values of $j = l$ ( $= 0, 1, \ldots, n - 1$ ). When $S = 0$ , the only non-zero contributions come from $\hat{V}_1$ and the second term in $\hat{V}_3$ .

The unperturbed wave functions, which we denote by $\psi$ , satisfy Schrödinger's equation‡

$$
\hat {\mathbf {p}} ^ {2} \psi = - \triangle \psi = \left(E + \frac {1}{r}\right) \psi , \quad E = - 1 / 4 n ^ {2}.
$$

Hence

$$
\begin{array}{r} \hat {\mathbf {p}} ^ {4} \psi = \hat {\mathbf {p}} ^ {2} \left(E + \frac {1}{r}\right) \psi = \left(E + \frac {1}{r}\right) ^ {2} \psi - \psi \triangleq \frac {1}{r} + 2 \left(\nabla \frac {1}{r}\right) \cdot (\nabla \psi) \\ = \left(E + \frac {1}{r}\right) ^ {2} \psi + 4 \pi \delta (\mathbf {r}) \psi + \frac {2}{r ^ {2}} \frac {\partial \psi}{\partial r}. \end{array}
$$

The mean value is

$$
\overline {{{{\mathbf {p}}}}} ^ {4} = \overline {{\left(E + \frac {1}{r}\right) ^ {2}}} + 4 \pi | \psi (0) | ^ {2} + \int_ {0} ^ {\infty} \int_ {0} ^ {\infty} \frac {\partial | \psi | ^ {2}}{\partial r} d r d o.
$$

The integral is equal to $-\int |\psi(0)|^2 do$ ; since $\psi(0) = 0$ except when $l = 0$ , and the wave functions of $S$ states are spherically symmetric, the integral is $-4\pi |\psi(0)|^2$ and cancels with the second term.

Using the orbital angular momentum operator $\hat{\mathbf{l}} = \mathbf{r} \times \hat{\mathbf{p}}$ , we can write

$$
- \hat {\mathbf {p}} ^ {2} \psi = \frac {\partial^ {2} \psi}{\partial r ^ {2}} + \frac {2}{r} \frac {\partial \psi}{\partial r} - \frac {\tilde {\mathbf {l}} ^ {2} \psi}{r ^ {2}} = - \left(E + \frac {1}{r}\right) \psi .
$$

The other required mean value is therefore

$$
\begin{array}{l} \int \psi^ {*} \frac {\mathbf {r}}{r ^ {3}} \cdot (\mathbf {r} \cdot \hat {\mathbf {p}}) \hat {\mathbf {p}} \psi d ^ {3} x = - \int \psi^ {*} \frac {1}{r} \frac {\partial^ {2} \psi}{\partial r ^ {2}} d ^ {3} x \\ = \frac {1}{r} \left(E + \frac {1}{r}\right) - 4 \pi | \psi (0) | ^ {2} - (+ 1) \overline {{r ^ {- 3}}}; \end{array}
$$

if $l = 0$ , the last term does not appear.

According to the familiar formulae in the theory of the hydrogen atom (QM (36.14), (36.16)), with the electron mass m replaced by $\frac{1}{2}m$ , we have

$$
\begin{array}{c c} \left| \psi (0) \right| ^ {2} = \frac {1}{8 \pi n ^ {3}} \delta_ {1 0}, & \overline {{r ^ {- 1}}} = \frac {1}{2 n ^ {2}}, \\ \overline {{r ^ {- 3}}} = \frac {1}{4 n ^ {3} l (l + 1) (2 l + 1)} & (l \neq 0). \end{array}
$$

From these formulae, we find the required energy levels of parapositronium:

$$
E _ {n l} = - \frac {1}{4 n ^ {2}} - \alpha^ {2} \frac {m e ^ {4}}{\hbar^ {2}} \frac {1}{2 n ^ {3}} \left(\frac {1}{2 l + 1} - \frac {1 1}{3 2 n}\right).
$$

† The fine structure of orthopositronium has been discussed by A. A. Sokolov and V. N. Tsytovich, Zhurnal eksperimental'noř i teoreticheskoř fiziki 24, 253, 1953.

‡ In the calculation it is convenient to use atomic units.

---
