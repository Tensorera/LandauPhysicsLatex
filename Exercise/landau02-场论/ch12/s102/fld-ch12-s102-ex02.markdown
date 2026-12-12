## 题面

> [中文第 2 卷 · §102 · 第 2 题 · 原书 PDF 第 364 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s102-problems.tex) / [英文第 2 卷 · §100 · 第 2 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s100-problems.tex)

在上一题的史瓦西场中，求从无穷远入射的粒子被黑洞引力俘获的截面。

a) 粒子在无穷远处的速度 $v_\infty$ 为非相对论速度。

b) 粒子在无穷远处为极端相对论粒子，也包括光线的情形。

黑洞的引力半径记为 $r_{\mathrm g}=2km'/c^2$。（Ya. B. Zel'dovich 和 I. D. Novikov，1964）

## 解答

### 解题思路

在无穷远处固定入射能量，逐渐增大碰撞参量 $\rho$，相当于增大角动量。俘获与散射的分界发生在径向方程恰好出现二重根时。求出这个临界碰撞参量，俘获截面就是入射平面上相应圆盘的面积。

### a) 非相对论入射

设粒子在无穷远处的动量为 $p_\infty$，则 $M=p_\infty\rho$。从无穷远向内运动时，若径向有效势达到入射能量并在更内侧超过它，粒子便会在最外侧的转折点折返。临界情况满足 $\mathcal E_0=U(r)$ 和 $U'(r)=0$，对应题1图21中的不稳定圆轨道。

当 $v_\infty\ll c$ 时，$\mathcal E_0/(mc^2)=1+O(v_\infty^2/c^2)$。为求领先阶截面，在临界条件中先取 $\mathcal E_0=mc^2$。令 $x=r/r_{\mathrm g}$，用题1的圆轨道能量式得

$$
\left(1-\frac1x\right)^2=1-\frac{3}{2x}
\quad\Longrightarrow\quad x=2.
$$

于是 $\ell^2=x^2/(2x-3)=4$，临界角动量的领先阶为 $2mcr_{\mathrm g}$。在任一固定半径上，$U(r)$ 随 $M^2$ 增大而增大，因此临界值以下的入射粒子可以越过势垒。用 $p_\infty\simeq mv_\infty$ 得

$$
\rho_{\mathrm c}\simeq \frac{2cr_{\mathrm g}}{v_\infty},
\qquad
\boxed{\sigma\simeq 4\pi r_{\mathrm g}^2
\left(\frac{c}{v_\infty}\right)^2
\quad (v_\infty\ll c).}
$$

### b) 极端相对论入射

在极端相对论极限，$p_\infty\simeq \mathcal E_0/c$，故 $\rho=cM/\mathcal E_0$。在径向方程中取 $mc^2/\mathcal E_0\to0$，入射段满足

$$
\frac{1}{1-r_{\mathrm g}/r}\frac{\mathrm dr}{c\,\mathrm dt}
=-\sqrt{1-\rho^2 H(r)},
\qquad
H(r)=\frac{1-r_{\mathrm g}/r}{r^2}.
$$

负号表示半径正在减小。转折点曲线满足 $\rho=1/\sqrt{H(r)}$，其最小值出现在 $H$ 的最大值处。由于

$$
H'(r)=\frac{3r_{\mathrm g}-2r}{r^4},
\qquad
H\left(\frac32 r_{\mathrm g}\right)=\frac{4}{27r_{\mathrm g}^2},
$$

图23所示转折点曲线的最低点为

$$
r=\frac32 r_{\mathrm g},
\qquad
\rho_{\mathrm c}=\frac{3\sqrt3}{2}r_{\mathrm g}.
$$

当 $\rho>\rho_{\mathrm c}$ 时，从无穷远入射的粒子在外侧转折点折返。当 $\rho=\rho_{\mathrm c}$ 时，粒子渐近趋向不稳定圆轨道。当 $\rho<\rho_{\mathrm c}$ 时，径向方程在视界外没有转折点，粒子被俘获。故极端相对论极限的截面为

$$
\boxed{\sigma=\frac{27}{4}\pi r_{\mathrm g}^2.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: (a) For a nonrelativistic velocity $v_{\infty}$ (at infinity) the energy of the particle is $E \approx mc^{2}$ . From Fig. 21 we see that the line $E = mc^{2}$ lies above all the potential curves with angular momenta $M < 2mcr_{g}$ , i.e. all those with impact parameters $\varrho < 2cr_{g}/v_{\infty}$ . All particles with such values of $\varrho$ undergo gravitational capture: they reach the Schwarzschild sphere (asymptotically, as $t \to \infty$ ) and do not emerge again to infinity. The capture cross-section is

$$
\sigma = 4 \pi r _ {g} ^ {2} \left(\frac {c}{v _ {\infty}}\right) ^ {2}.
$$

(b) In equation (1) of problem 1 the transition to the ultrarelativistic particle (or to a light ray) is achieved by the substitution $m \to 0$ . Also introducing the impact parameter $\varrho = cM / \mathcal{E}$ , we get:

$$
\frac {1}{1 - \frac {r _ {g}}{r}} \frac {d r}{c d t} = \sqrt {1 - \frac {q ^ {2}}{r ^ {2}} + \frac {q ^ {2} r _ {g}}{r ^ {3}}}.
$$

Setting the integrand equal to zero, we get the closest distance to the center, $r_{min}$ , which the orbit reaches. This quantity attains its smallest value ( $r_{min} = 3r_{g}/2$ ) for $\varrho = 3\sqrt{3}r_{g}/2$ ; for smaller values of $\varrho$ the particle moves to the Schwarzschild sphere. Thus we get for the capture cross-section

$$
\sigma = \frac {2 7}{4} \pi r _ {g} ^ {2}.
$$

[Source: The Classical Theory of Fields, §100, Problem 2, English PDF p. 312.]

---
