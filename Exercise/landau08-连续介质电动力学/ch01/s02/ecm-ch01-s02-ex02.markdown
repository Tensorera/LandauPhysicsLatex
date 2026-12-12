## 题面

> [中文第 8 卷 · §2 · 第 2 题 · 原书 PDF 第 25 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex) / [英文第 8 卷 · §2 · 第 2 题 · 原书 PDF 第 21 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s02-problems.tex)

点电荷 $e$ 位于一组接地导体附近的 $O$ 点，在第 $a$ 个导体上感生的总电荷为 $e_a$。移去点电荷，只把第 $a$ 个导体的电势设为 $\varphi_a'\ne 0$，其余导体仍接地。设此时 $O$ 点的电势为 $\varphi_0'$。用 $\varphi_a'$ 和 $\varphi_0'$ 表示 $e_a$。

## 解答

### 解题思路

实际问题只要求第 $a$ 个导体上的总电荷。把实际场与题设的辅助场配对，利用静电互易关系，辅助场中其余导体的零电势就会消去它们对应的未知电荷。

### 用静电互易关系求总感应电荷

对同一组导体的两种静电状态，分别用 $(e_i,\varphi_i)$ 和 $(e_i',\varphi_i')$ 表示各导体的电荷和电势。由 $e_i=\sum_j C_{ij}\varphi_j$ 和 $C_{ij}=C_{ji}$，

$$
\sum_i\varphi_i e_i'
=\sum_{i,j}\varphi_i C_{ij}\varphi_j'
=\sum_i\varphi_i'e_i.
$$

为把点电荷纳入同一关系，先用以 $O$ 为中心的一颗极小导体球代替它。实际状态中，小球带电 $e$，其余导体的电势均为零。辅助状态中，小球的总电荷为零，原有导体中只有第 $a$ 个的电势非零。于是上式左边为零，右边只有小球和第 $a$ 个导体的两项。让球半径趋于零，辅助状态中小球的电势趋于 $\varphi_0'$，所以

$$
e\varphi_0'+e_a\varphi_a'=0,
\qquad
\boxed{e_a=-e\,\frac{\varphi_0'}{\varphi_a'}}.
$$

### 接地球与接地同心球

若点电荷距半径为 $a$ 的接地球球心 $r>a$，辅助场具有球对称性。球外电势满足球面上为 $\varphi_a'$、无穷远处为零，故 $\varphi_0'=\varphi_a'a/r$，从而

$$
e_a=-e\,\frac{a}{r}.
$$

若点电荷在半径为 $a,b$ 的两个接地同心球之间，且 $a<r<b$，辅助电势在两球之间具有 $A+B/r$ 的形式。求内球感应电荷时，取内球电势为 $\varphi_a'$、外球为零。求外球感应电荷时，取内球为零、外球电势为 $\varphi_b'$。分别代入两端的边界值，有

$$
\frac{\varphi_0'}{\varphi_a'}=\frac{1/r-1/b}{1/a-1/b}
\quad\text{和}\quad
\frac{\varphi_0'}{\varphi_b'}=\frac{1/a-1/r}{1/a-1/b}.
$$

因此两球上的感应电荷分别为

$$
e_a=-e\,\frac{a(b-r)}{r(b-a)},
\qquad
e_b=-e\,\frac{b(r-a)}{r(b-a)}.
$$

二者之和为 $-e$，与在外球壳金属内部取闭合高斯面所得的结果一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. If charges $e_a$ on the conductors give them potentials $\phi_a$ , and similarly for $e_a'$ and $\phi_a'$ , it follows from (2.3) that

$$
\sum_ {a} \phi_ {a} e _ {a} ^ {\prime} = \sum_ {a, b} \phi_ {a} C _ {a b} \phi_ {b} ^ {\prime} = \sum_ {a} \phi_ {a} ^ {\prime} e _ {a}.
$$

We apply this relation to two states of the system formed by all the conductors and the charge $e$ (regarding the latter as a very small conductor). In one state the charge $e$ is present, the charges on the conductors are $e_a$ , and their potentials are zero. In the other state the charge $e$ is zero, and one of the conductors has a potential $\phi'_a \neq 0$ . Then we have $e\phi'_0 + e_a\phi'_a = 0$ , whence $e_a = -e\phi'_0 / \phi'_a$ .

For example, if a charge $e$ is at a distance $r$ from the centre of an earthed conducting sphere with radius $a (< r)$ , then $\phi_0' = \phi_a' a / r$ , and the charge induced on the sphere is $e_a = -ea / r$ .

As a second example, let us consider a charge $e$ placed between two concentric conducting spheres with radii $a$ and $b$ , at a distance $r$ from the centre such that $a < r < b$ . If the outer sphere is earthed and the inner one is charged to potential $\phi'_a$ , the potential at distance $r$ is

$$
\phi_ {0} ^ {\prime} = \phi_ {a} ^ {\prime} \frac {1 / r - 1 / b}{1 / a - 1 / b}.
$$

Hence the charge induced on the inner sphere by the charge $e$ is $e_a = -ea(b - r) / r(b - a)$ . Similarly the charge induced on the outer sphere is $e_b = -eb(r - a) / r(b - a)$ .

---
