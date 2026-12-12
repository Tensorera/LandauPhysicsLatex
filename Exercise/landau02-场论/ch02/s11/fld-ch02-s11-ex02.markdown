## 题面

> [中文第 2 卷 · §11 · 第 2 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex) / [英文第 2 卷 · §11 · 第 2 题 · 原书 PDF 第 44 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch02-ex-s11-problems.tex)

沿用第 1 题的两体衰变。母粒子在实验室系（$L$ 系）中以速率 $V$ 运动，在其静止系（$C$ 系）中，子粒子的出射方向各向同性。求每类衰变粒子在 $L$ 系中的归一化能量分布。取 $c=1$。

## 解答

### 解题思路

在 $C$ 系中，等宽的 $\cos\theta_0$ 区间具有相同的概率。洛伦兹变换使 $L$ 系能量成为 $\cos\theta_0$ 的一次函数，因此只需求出变量变换的系数和能量端点。

### 从立体角概率换算能量概率

对任一类子粒子，记它在 $C$ 系中的固定能量和动量大小为 $\mathcal E_0$、$p_0$，出射极角 $\theta_0$ 从母粒子的运动方向量起。各向同性意味着，在方位角上积分后，

$$
\mathrm{d}N
=\frac{2\pi\sin\theta_0\,\mathrm{d}\theta_0}{4\pi}
=\frac12\left|\mathrm{d}(\cos\theta_0)\right|.
$$

绝对值作用于整个微分，因为随 $\theta_0$ 增加，$\cos\theta_0$ 在整个区间上递减。记 $\gamma=(1-V^2)^{-1/2}$，能量变换给出

$$
\mathcal E=\gamma(\mathcal E_0+Vp_0\cos\theta_0),
\qquad
\mathcal E_\pm=\gamma(\mathcal E_0\pm Vp_0).
$$

若 $Vp_0>0$，则 $\mathrm{d}\mathcal E=\gamma Vp_0\,\mathrm{d}(\cos\theta_0)$，故归一化能谱为

$$
\boxed{
\frac{\mathrm{d}N}{\mathrm{d}\mathcal E}=
\begin{cases}
\dfrac{\sqrt{1-V^2}}{2Vp_0},&\mathcal E_-\le\mathcal E\le\mathcal E_+,\\[4pt]
0,&\text{其余能量}.
\end{cases}}
$$

能带宽度为 $2\gamma Vp_0$，乘以带内的常数密度恰为 $1$。两个子粒子在 $C$ 系中的 $p_0$ 相同，各自的 $\mathcal E_0$ 决定能带中心。若 $Vp_0=0$，能量集中在 $\gamma\mathcal E_0$，概率密度为 $\delta(\mathcal E-\gamma\mathcal E_0)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: In the $C$ -system the decay particles are distributed isotropically in direction, i.e. the number of particles within the element of solid angle $do_0 = 2\pi \sin \theta_0 \mathrm{d}\theta_0$ is

$$
d N = \frac {1}{4 \pi} d o _ {0} = \frac {1}{2} d | \cos \theta_ {0} |.\tag{1}
$$

The energy in the L-system is given in terms of quantities referring to the C-system by

$$
\mathcal {E} = \frac {\mathcal {E} _ {0} + p _ {0} V \cos \theta_ {0}}{\sqrt {1 - V ^ {2}}}
$$

and runs through the range of values from

$$
\frac {\mathcal {E} _ {0} - V p _ {0}}{\sqrt {1 - V ^ {2}}} \quad \text { to } \quad \frac {\mathcal {E} _ {0} + V p _ {0}}{\sqrt {1 - V ^ {2}}}.
$$

Expressing $d|\cos \theta_0|$ in terms of $d\mathcal{E}$ , we obtain the normalized energy distribution (for each of the two types of decay particles):

$$
d N = \frac {1}{2 V p _ {0}} \sqrt {1 - V ^ {2}} d \mathcal {E}.
$$

[Source: The Classical Theory of Fields, §11, Problem 2, English PDF p. 44.]

---
