## 题面

> [中文第 4 卷 · §13 · 第 1 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch02-ex-s13-problems.tex) / [英文第 4 卷 · §13 · 第 1 题 · 原书 PDF 第 63 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch02-ex-s13-problems.tex)

一个自旋为零的粒子与其反粒子组成二粒子系统。已知两者相对运动的轨道角动量为 $l$，求系统的电荷宇称和空间宇称。

## 解答

### 解题思路

在质心系中，以粒子到反粒子的相对坐标描述轨道波函数。电荷共轭之后将两个粒子重新排回原来的标记顺序，相对坐标会反号；空间反演也使它反号，同时还要乘上两个粒子的内禀宇称。

### 电荷宇称

以 $a^\dagger(\mathbf p)$ 和 $b^\dagger(-\mathbf p)$ 分别产生粒子和反粒子。质心系中，定轨道角动量态可写成

$$
|lm\rangle=\int \mathrm d^3p\,
f_l(p)Y_{lm}(\widehat{\mathbf p})\,
a^\dagger(\mathbf p)b^\dagger(-\mathbf p)|0\rangle,
$$

其中 $f_l$ 是径向动量波函数。电荷共轭交换 $a^\dagger$ 和 $b^\dagger$，两个互换相位的乘积为 $1$。两个玻色产生算符可交换，因此变换后的乘积可排成 $a^\dagger(-\mathbf p)b^\dagger(\mathbf p)$，符号保持为正。令积分变量反号，再用

$$
Y_{lm}(-\widehat{\mathbf p})=(-1)^lY_{lm}(\widehat{\mathbf p}),
$$

便得到 $C=(-1)^l$。

### 空间宇称

空间反演把相对坐标 $\mathbf r$ 变为 $-\mathbf r$，给出轨道因子 $(-1)^l$。自旋为零的粒子与反粒子的内禀空间宇称相同，二者的乘积为 $+1$。所以

$$
\boxed{C=(-1)^l,\qquad P=(-1)^l.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Interchanging the coordinates of the particles is equivalent to inversion (about their centre of mass), and therefore multiplies the orbital function by $(-1)^{l}$ ; interchanging the charge variables is equivalent to charge conjugation, and multiplies the “charge” factor in the wave function by the required parity C. The condition $C(-1)^{l}=1$ gives

$$
C = (- 1) ^ {l}.
$$

The spatial parity $P$ of the system is the product of the orbital parity and the internal parities of the two particles. Since the particle and the antiparticle have the same internal parity, in this case $P$ is equal to the orbital parity:

$$
P = (- 1) ^ {l}.
$$

---
