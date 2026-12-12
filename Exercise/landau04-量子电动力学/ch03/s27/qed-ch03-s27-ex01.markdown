## 题面

> [中文第 4 卷 · §27 · 第 1 题 · 原书 PDF 第 121 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s27-problems.tex) / [英文第 4 卷 · §27 · 第 1 题 · 原书 PDF 第 115 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch03-ex-s27-problems.tex)

求电子偶素的电荷宇称。电子偶素是由电子与正电子组成的类氢系统。

## 解答

### 解题思路

电荷共轭把电子和正电子互换。将变换后的态恢复为电子在前、正电子在后的顺序时，要同时计入相对轨道、自旋耦合以及费米产生算符换序的符号。

### 计算三个交换因子

设相对轨道角动量为 $l$，总自旋为 $S=0$ 或 $1$。用 $a^\dagger_s(\mathbf p)$ 和 $b^\dagger_t(-\mathbf p)$ 分别产生电子与正电子，取二粒子态中的算符顺序为 $a^\dagger_s(\mathbf p)b^\dagger_t(-\mathbf p)$。在电荷共轭下，两个产生算符互换粒子种类，互换相位的乘积为 $1$。将它们排回原来的种类顺序，得到

$$
b^\dagger_s(\mathbf p)a^\dagger_t(-\mathbf p)
=-a^\dagger_t(-\mathbf p)b^\dagger_s(\mathbf p).
$$

因此有一个费米负号。与此同时，相对动量反号，轨道态得到因子 $(-1)^l$。交换两个自旋标记时，单态 $(|\uparrow\downarrow\rangle-|\downarrow\uparrow\rangle)/\sqrt2$ 变号，三重态的三个分量均保持原符号，故自旋因子为 $(-1)^{1+S}$。三项相乘给出

$$
\boxed{C=(-1)\,(-1)^l\,(-1)^{1+S}=(-1)^{l+S}.}
$$

例如，$l=0$ 的自旋单态有 $C=+1$，自旋三重态有 $C=-1$。电子和正电子的内禀空间宇称相反，因此同一态的空间宇称和组合宇称分别为 $P=(-1)^{l+1}$ 和 $CP=(-1)^{S+1}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The wave function of two fermions must be antisymmetric with respect to simultaneous interchange of coordinates, spins and charge variables of the particles (cf. §13, Problem). The interchange of the coordinates multiplies the function by $(-1)^{l}$ , that of the spins by $(-1)^{1 + S}$ , where $S (= 0$ or $1$ ) is the total spin of the system, and that of the charge variables by the required parity $C$ . The condition

$$
(- 1) ^ {l} (- 1) ^ {1 + S} C = - 1
$$

gives $C = (-1)^{l + S}$ . Since the internal parities of the electron and the positron are opposite, the spatial parity of the system is $P = (-1)^{l + 1}$ . The combined parity $CP = (-1)^{S + 1}$ .

---
