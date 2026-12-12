## 题面

> [中文第 2 卷 · §69 · 第 1 题 · 原书 PDF 第 215 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s69-problems.tex) / [英文第 2 卷 · §69 · 第 1 题 · 原书 PDF 第 192 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s69-problems.tex)

一个电荷量为 $e$ 的粒子由静止被射出，远离发射区后以速度 $\mathbf v$ 运动。求它产生的总辐射能量按角频率的低频谱分布，即对所有辐射方向积分后的 $\mathrm d\mathcal E_\omega$。采用高斯单位制。

## 解答

### 解题思路

在低频极限，辐射振幅只需要粒子在加速前后的速度。初速为零，角分布只依赖于辐射方向与末速度的夹角，因此可将全立体角积分化为一个关于极角的积分。

### 低频谱的角积分

设 $\omega>0$ 为角频率，$\tau$ 为加速过程的特征时长，所求为 $\omega\tau\ll1$ 时的首项。记 $v=|\mathbf v|$、$\beta=v/c$，$\theta$ 为观测方向 $\mathbf n$ 与 $\mathbf v$ 的夹角。低频轫致辐射公式中的速度因子是两端点的 $\mathbf n\times\mathbf v/(1-\mathbf n\cdot\mathbf v/c)$ 之差。初端速度为零，故

$$
\mathrm d\mathcal E_\omega
=\frac{e^2v^2}{4\pi^2c^3}\,\mathrm d\omega\,
2\pi\int_0^\pi\frac{\sin^3\theta}{(1-\beta\cos\theta)^2}\,\mathrm d\theta.
$$

先令 $u=\cos\theta$，再令 $w=1-\beta u$。对 $0<\beta<1$，有

$$
\begin{aligned}
\int_{-1}^{1}\frac{1-u^2}{(1-\beta u)^2}\,\mathrm du
&=\frac{1}{\beta^3}\int_{1-\beta}^{1+\beta}
\left(-1+\frac{2}{w}+\frac{\beta^2-1}{w^2}\right)\mathrm dw\\
&=\frac{2}{\beta^3}\left(\ln\frac{1+\beta}{1-\beta}-2\beta\right).
\end{aligned}
$$

代回得低频谱

$$
\boxed{\mathrm d\mathcal E_\omega
=\frac{e^2}{\pi c}
\left(\frac{c}{v}\ln\frac{c+v}{c-v}-2\right)\mathrm d\omega.}
$$

### 非相对论极限

利用 $\ln[(1+\beta)/(1-\beta)]=2\beta+2\beta^3/3+O(\beta^5)$，得到 $v\ll c$ 时的首项

$$
\boxed{\mathrm d\mathcal E_\omega
\simeq\frac{2e^2v^2}{3\pi c^3}\,\mathrm d\omega.}
$$

谱密度在低频端趋于常数，并在 $v\to0$ 时趋于零。若只知道初末速度，加速过程的高频谱仍无法确定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: According to formula (69.4) (in which we set $\mathbf{v}_2 = \mathbf{v},\mathbf{v}_1 = 0$ ), we have:

$$
d \mathcal {E} _ {\omega} = d \omega \frac {e ^ {2} v ^ {2}}{4 \pi^ {2} c ^ {3}} \int_ {0} ^ {\pi} \frac {\sin^ {2} \theta}{\left(1 - \frac {v}{c} \cos \theta\right) ^ {2}} 2 \pi \sin \theta d \theta .
$$

Evaluation of the integral gives:§

$$
d \mathcal {E} _ {\omega} = \frac {e ^ {2}}{\pi c} \left(\frac {c}{v} \ln \frac {c + v}{c - v} - 2\right) d \omega .\tag{1}
$$

For $v \ll c$ , this formula goes over into

$$
d \mathcal {E} _ {\omega} = \frac {2 e ^ {2} v ^ {2}}{3 \pi c ^ {3}} d \omega ,
$$

which can also be obtained directly from (69.5).

[Source: The Classical Theory of Fields, §69, Problem 1, English PDF p. 192.]

---
