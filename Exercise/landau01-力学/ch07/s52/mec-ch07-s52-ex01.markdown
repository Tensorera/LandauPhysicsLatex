## 题面

> [中文第 1 卷 · §52 · 第 1 题 · 原书 PDF 第 185 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch07-ex-s52-problems.tex) / [英文第 1 卷 · §52 · 第 1 题 · 原书 PDF 第 194 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch07-ex-s52-problems.tex)

求质量为 $m$ 的质点在吸引势 $U=-\alpha/r$（$\alpha>0$）中作椭圆运动时的作用变量。

## 解答

### 解题思路

角动量恒定，方位角的作用积分可直接求出。径向作用积分的根式含有近心点和远心点两个根，把它因式分解后，可用三角代换求出积分。

### 方位角作用变量与径向作用积分

在轨道平面内取极坐标 $r,\varphi$，令 $\varphi$ 沿运动方向增加。设角动量大小为 $M>0$，则 $p_\varphi=M$，从而

$$
I_\varphi=\frac{1}{2\pi}\int_0^{2\pi}p_\varphi\,\mathrm d\varphi=M.
$$

椭圆轨道的能量 $E<0$，径向动量满足

$$
p_r^2=2m\left(E+\frac{\alpha}{r}\right)-\frac{M^2}{r^2}.
$$

令 $r_-,r_+$ 分别为近心距和远心距。由 $r^2p_r^2=2m|E|(r_+-r)(r-r_-)$，比较系数得

$$
r_++r_-=\frac{\alpha}{|E|},\qquad
r_+r_-=\frac{M^2}{2m|E|}.
$$

径向运动往返一次，两段上的 $p_r\,\mathrm dr$ 对作用积分的贡献相等。因此

$$
I_r=\frac{\sqrt{2m|E|}}{\pi}
\int_{r_-}^{r_+}\frac{\sqrt{(r_+-r)(r-r_-)}}{r}\,\mathrm dr.
$$

记 $A=(r_++r_-)/2$、$B=(r_+-r_-)/2$。令 $r=A+B\cos u$，并调转积分限，得到

$$
\begin{aligned}
\int_{r_-}^{r_+}\frac{\sqrt{(r_+-r)(r-r_-)}}{r}\,\mathrm dr
&=\int_0^\pi\frac{B^2\sin^2u}{A+B\cos u}\,\mathrm du\\
&=\int_0^\pi\left(A-B\cos u-\frac{A^2-B^2}{A+B\cos u}\right)\mathrm du\\
&=\pi\left(A-\sqrt{A^2-B^2}\right).
\end{aligned}
$$

末步所用的积分 $\int_0^\pi\mathrm du/(A+B\cos u)=\pi/\sqrt{A^2-B^2}$ 可由 $s=\tan(u/2)$ 化成 $\int_0^\infty 2\,\mathrm ds/[A+B+(A-B)s^2]$ 得到。代回 $A=\alpha/(2|E|)$ 和 $A^2-B^2=r_+r_-$，得

$$
I_r=\alpha\sqrt{\frac{m}{2|E|}}-M,\qquad I_\varphi=M.
$$

### 能量、频率与轨道参数

由作用变量的和解出能量

$$
E=-\frac{m\alpha^2}{2(I_r+I_\varphi)^2}.
$$

径向和方位角的两个基频分别为 $\partial E/\partial I_r$ 和 $\partial E/\partial I_\varphi$，两者均为 $m\alpha^2/(I_r+I_\varphi)^3$。两个基频相等，表明椭圆运动是简并的。

轨道的半通径 $p$ 和偏心率 $e$ 满足 $p=2r_+r_-/(r_++r_-)$、$e=(r_+-r_-)/(r_++r_-) $。代入两转向点的和与积得

$$
p=\frac{I_\varphi^2}{m\alpha},\qquad
e^2=1-\left(\frac{I_\varphi}{I_r+I_\varphi}\right)^2.
$$

圆轨道的两个转向点重合，此时 $I_r=0$、$e=0$。若 $\alpha$ 或 $m$ 缓慢变化并且运动保持在束缚轨道上，角动量因中心对称性而守恒，径向作用量在绝热近似下守恒。因此偏心率在该近似下保持不变，轨道的线性尺度按 $1/(m\alpha)$ 变化。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In polar co-ordinates r, $\phi$ in the plane of the motion we have

$$
I _ {\phi} = \frac {1}{2 \pi} \intop_ {0} ^ {2 \pi} p _ {q} \mathrm{d} \phi = M,
$$

$$
\begin{array}{l} I _ {r} = 2 \frac {1}{2 \pi} \int_ {r _ {\min}} ^ {r _ {\max}} \sqrt {\left[ 2 m \left(E + \frac {\alpha}{r}\right) - \frac {M ^ {2}}{r ^ {2}} \right]} \mathrm{d} r \\ = - M + \alpha \sqrt {(m / 2 | E |)}. \end{array}
$$

Hence the energy, expressed in terms of the action variables, is $E = -m\alpha^{2}/2(I_{r} + I_{\phi})^{2}$ . It depends only on the sum $I_{r} + I_{\phi}$ , and the motion is therefore degenerate; the two fundamental frequencies (in r and in $\phi$ ) coincide.

The parameters $p$ and $e$ of the orbit (see (15.4)) are related to $I_r$ and $I_\phi$ by

$$
p = \frac {I _ {\phi} ^ {2}}{m \alpha}, \quad e ^ {2} = 1 - \left(\frac {I _ {\phi}}{I _ {\phi} + I _ {r}}\right) ^ {2}.
$$

Since $I_r$ and $I_\phi$ are adiabatic invariants, when the coefficient $\alpha$ or the mass $m$ varies slowly the eccentricity of the orbit remains unchanged, while its dimensions vary in inverse proportion to $\alpha$ and to $m$ .

[Source: Mechanics, §52, Problem 1, English PDF p. 194.]

---
