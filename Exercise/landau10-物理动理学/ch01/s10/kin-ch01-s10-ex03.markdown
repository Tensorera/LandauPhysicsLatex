## 题面

> [中文第 10 卷 · §10 · 第 3 题 · 原书 PDF 第 45 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex) / [英文第 10 卷 · §10 · 第 3 题 · 原书 PDF 第 44 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s10-problems.tex)

把原子视为直径为 $d$ 的弹性硬球。在前两题的首项近似下，求稀薄单原子气体的热导率和剪切黏度。

## 解答

### 解题思路

两硬球接触时球心相距 $d$。先在相对运动中求出硬球微分截面，再代入第1题的碰撞积分，并用第2题的关系求黏度。

### 硬球微分截面

相对运动等效为点粒子被半径为 $d$ 的不可穿透球散射。设 $b$ 为碰撞参数，$\theta$ 为相对速度的偏转角。接触时速度法向分量反向，切向分量保持，几何关系为 $b=d\cos(\theta/2)$。入射的环带面积 $2\pi b\,|db|$ 对应立体角 $d\Omega=2\pi\sin\theta\,d\theta$，所以
$$
\frac{d\sigma}{d\Omega}
=\frac{b}{\sin\theta}\left|\frac{db}{d\theta}\right|
=\frac{d^2}{4},
\qquad
\frac{d\sigma}{d\theta}=\frac{\pi d^2}{2}\sin\theta.
$$
对全立体角积分得到总截面 $\pi d^2$。

### 热导率与剪切黏度

取 $k_{\mathrm B}=1$、$\beta=m/(2T)$，记 $g$ 为相对速率。第1题的碰撞积分中，角度与速率积分分别为
$$
\begin{aligned}
\int_0^\pi\sin^2\theta\,\frac{d\sigma}{d\theta}\,d\theta
&=\frac{\pi d^2}{2}\int_0^\pi\sin^3\theta\,d\theta
=\frac{2\pi d^2}{3},\\
\int_0^\infty e^{-\beta g^2/2}g^7\,dg
&=\frac12\left(\frac2\beta\right)^4\Gamma(4)
=\frac{48}{\beta^4}.
\end{aligned}
$$
因此
$$
a_{11}
=\frac{\beta^4}{4}\sqrt{\frac{\beta}{2\pi}}\,
\frac{48}{\beta^4}\,\frac{2\pi d^2}{3}
=4\sqrt{\pi}\,d^2\sqrt{\frac{m}{T}}.
$$
代入 $\kappa=75/(16a_{11})$ 和 $\eta=4m\kappa/15$，
$$
\boxed{
\kappa=\frac{75}{64\sqrt{\pi}\,d^2}\sqrt{\frac{T}{m}}
\simeq \frac{0.66}{d^2}\sqrt{\frac{T}{m}}
},
$$
$$
\boxed{
\eta=\frac{5}{16\sqrt{\pi}\,d^2}\sqrt{mT}
\simeq \frac{0.18}{d^2}\sqrt{mT}
}.
$$
展开式（10.7）和（10.13）再纳入第二项和第三项时，热导率与剪切黏度的首项结果分别乘以 $(1+0.015+0.001)$ 和 $(1+0.023+0.002)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The scattering of one sphere by another is equivalent to that of a point particle by an impenetrable sphere of radius $d$ : the cross-section is therefore $d\sigma = (1d)^2 do$ . Calculation of the integral (1) gives the results‡

$$
\kappa = \frac {7 5}{6 4 \sqrt {\pi d ^ {2}}} \sqrt {\frac {T}{m}} = \frac {0 . 6 6}{d ^ {2}} \sqrt {\frac {T}{m}},\tag{5}
$$

$$
\eta = \frac {5}{1 6 \sqrt {\pi d ^ {2}}} \sqrt {(m T)} = 0. 1 8 \frac {\sqrt {(m T)}}{d ^ {2}}.\tag{6}
$$

$^{\dagger}$ For a gas with the interaction law $U = \alpha / r^{4}$ , formulae (1)–(4) become exact, and lead to the values

$$
\kappa = 3. 0 4 T (m \alpha) ^ {1 / 2}, \quad \eta = 0. 8 1 T (m / \alpha) ^ {1 / 2}.
$$

To illustrate the rapidity with which successive approximations converge, it may be mentioned that the inclusion of the second and third terms in the expansions (10.7) and (10.13) multiplies the expressions (5) and (6) by $(1 + 0.015 + 0.001)$ and $(1 + 0.023 + 0.002)$ respectively.

<!-- Source footnote, PDF p. 44 -->
‡ To illustrate the rapidity with which successive approximations converge, it may be mentioned that the inclusion of the second and third terms in the expansions (10.7) and (10.13) multiplies the expressions (5) and (6) by (1 + 0.015 + 0.001) and (1 + 0.023 + 0.002) respectively.

---
