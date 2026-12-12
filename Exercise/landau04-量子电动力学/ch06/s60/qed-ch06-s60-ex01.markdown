## 题面

> [中文第 4 卷 · §60 · 第 1 题 · 原书 PDF 第 250 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex) / [英文第 4 卷 · §60 · 第 1 题 · 原书 PDF 第 248 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex)

求线偏振光被自由取向的系统散射时的角分布和退偏振度。分别考虑散射张量的标量、对称无迹和反对称三种分量。

## 解答

### 解题思路

先把散射振幅中的偏振张量分解成三个旋转分量。对随机取向求平均后，各分量的强度由相应投影的平方决定，再把散射光的偏振分别取在观察平面内和垂直于该平面的方向上。

### 取向平均后的偏振强度

设 $\mathbf e$、$\mathbf e'$ 是归一化的入射、出射偏振矢量，散射振幅含有 $e_i'^*T_{ij}e_j$。由于系统取向均匀，取向平均后的二次型在每个不可约张量分量上正比于该分量的平方范数。定义

$$
X_{ij}=e_i'^* e_j,\qquad
u=|\mathbf e'^*\cdot\mathbf e|^2,\qquad
q=|\mathbf e'\cdot\mathbf e|^2.
$$

$X$ 的平方范数为 $1$，与其转置的内积为 $q$，迹的模平方为 $u$。因此它的标量、对称无迹和反对称投影的平方范数分别为 $u/3$、$(1+q)/2-u/3$ 和 $(1-q)/2$。各型的公共强度因子会在归一化或取偏振强度比时消去，可分别使用以下角权重：

$$
F_0=u,\qquad F_s=1+q-\frac23u,\qquad F_a=1-q.
$$

### 角分布与退偏振度

令 $\theta$ 为散射方向 $\mathbf n'$ 与入射线偏振方向 $\mathbf e$ 的夹角。出射偏振基底取为 $\mathbf n',\mathbf e$ 平面内的横向偏振以及垂直于该平面的偏振，对应强度 $I_1$、$I_2$。第一个偏振沿着 $\mathbf e$ 在垂直于 $\mathbf n'$ 的平面上的投影，所以两基底对应的 $u=q$ 分别为 $\sin^2\theta$ 和 $0$。代入得

| 散射类型 | $I_1$ 的相对权重 | $I_2$ 的相对权重 |
|---|---:|---:|
| 标量 | $\sin^2\theta$ | $0$ |
| 对称无迹 | $1+\sin^2\theta/3$ | $1$ |
| 反对称 | $\cos^2\theta$ | $1$ |

定义总强度 $I=I_1+I_2$ 的方向平均为 $1$。用 $\langle\cos^2\theta\rangle=1/3$、$\langle\sin^2\theta\rangle=2/3$，得到

$$
\begin{array}{c|c|c}
\text{散射类型}&I(\theta)&I_2/I_1\\ \hline
\text{标量}&\dfrac32\sin^2\theta&0\\[3pt]
\text{对称无迹}&\dfrac{3}{20}(6+\sin^2\theta)&
\dfrac{3}{3+\sin^2\theta}\\[5pt]
\text{反对称}&\dfrac34(1+\cos^2\theta)&
\dfrac{1}{\cos^2\theta}
\end{array}
$$

标量散射在 $\theta=0,\pi$ 处强度为零，表中的退偏振度适用于有散射光的方向。反对称散射在 $\theta=\pi/2$ 时只有垂直分量。沿入射偏振轴观察时，偏振基底可以任选一对正交横向方向。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $\theta$ be the angle between the direction of scattering $\mathbf{n}'$ and the direction of polarization $\mathbf{e}$ of the incident radiation. The scattered radiation has two independent components, polarized one in the plane of $\mathbf{n}'$ and $\mathbf{e}$ (intensity $I_1$ ) and one perpendicularly to this plane (intensity $I_2$ ); the degree of depolarization is $I_2 / I_1$ . The intensities $I_1$ and $I_2$ are given by (60.7) with the appropriate directions of $\mathbf{e}'$ .

In scalar scattering, the radiation remains completely polarized in the same plane $(I_2 = 0)$ , and the angular distribution of intensity is

$$
I = \frac {3}{2} \sin^ {2} \theta .
$$

Here and below, the expressions for $I = I_{1} + I_{2}$ are normalized so as to give unity on averaging over directions.

In symmetric scattering

$$
I = \frac {3}{2 0} (6 + \sin^ {2} \theta), \quad I _ {2} / I _ {1} = 3 / (3 + \sin^ {2} \theta).
$$

In antisymmetric scattering

$$
I = \frac {3}{4} (1 + \cos^ {2} \theta), \quad I _ {2} / I _ {1} = 1 / \cos^ {2} \theta .
$$

---
