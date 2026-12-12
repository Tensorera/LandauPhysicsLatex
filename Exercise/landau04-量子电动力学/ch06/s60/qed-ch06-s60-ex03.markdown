## 题面

> [中文第 4 卷 · §60 · 第 3 题 · 原书 PDF 第 251 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex) / [英文第 4 卷 · §60 · 第 3 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex)

求圆偏振光被自由取向的系统散射时的反转因子，即出射光中相反螺旋度分量与原螺旋度分量的强度之比。分别考虑标量、对称无迹和反对称散射。入射和出射光的螺旋度各自相对于其传播方向定义。

## 解答

### 解题思路

用随传播方向转动的横向基底表示出射圆偏振。对相反和相同两种螺旋度，分别计算 $|\mathbf e'^*\cdot\mathbf e|^2$ 和 $|\mathbf e'\cdot\mathbf e|^2$，因为两个量对复偏振矢量一般给出不同结果。

### 圆偏振矢量与偏振投影

取入射方向为 $z$ 轴，散射平面为 $xz$ 平面。令 $\theta$ 为散射角，并记 $C=\cos\theta$。入射偏振和出射方向为

$$
\mathbf e=\frac{1}{\sqrt2}(1,i,0),
\qquad
\mathbf n'=(\sin\theta,0,\cos\theta).
$$

散射平面内的出射横向单位矢量为 $\mathbf a=(\cos\theta,0,-\sin\theta)$，平面外为 $\mathbf b=(0,1,0)$。由于 $\mathbf a\times\mathbf b=\mathbf n'$，原螺旋度和反转螺旋度的出射偏振依次是

$$
\mathbf e'_+=\frac{\mathbf a+i\mathbf b}{\sqrt2},
\qquad
\mathbf e'_-=\frac{\mathbf a-i\mathbf b}{\sqrt2}.
$$

直接做点积，取 $u=|\mathbf e'^*\cdot\mathbf e|^2$、$q=|\mathbf e'\cdot\mathbf e|^2$，有

$$
u_+=\frac{(1+C)^2}{4},\qquad
u_-=\frac{(1-C)^2}{4},\qquad
q_+=u_-,\qquad q_-=u_+.
$$

若以实线偏振作为出射分析基底，圆偏振入射的散射平面内外投影分别给出 $u=q=C^2/2$ 和 $u=q=1/2$。因此总角分布和两种线偏振分析强度之比与自然光入射时相同。

### 三种散射的反转因子

按定义 $P=I_-/I_+$。标量散射的权重是 $u$，故

$$
\boxed{P^0=\frac{(1-C)^2}{(1+C)^2}=\tan^4\frac{\theta}{2}.}
$$

对称无迹散射的权重为 $1+q-2u/3$，所以

$$
\begin{aligned}
F_s^-&=1+\frac{(1+C)^2}{4}-\frac{(1-C)^2}{6}
=\frac{13+C^2+10C}{12},\\
F_s^+&=1+\frac{(1-C)^2}{4}-\frac{(1+C)^2}{6}
=\frac{13+C^2-10C}{12}.
\end{aligned}
$$

因此

$$
\boxed{P^s=\frac{13+\cos^2\theta+10\cos\theta}
{13+\cos^2\theta-10\cos\theta}.}
$$

反对称散射的权重为 $1-q$。利用 $q_-=\cos^4(\theta/2)$ 和 $q_+=\sin^4(\theta/2)$，得

$$
\boxed{P^a=\frac{1-\cos^4(\theta/2)}{1-\sin^4(\theta/2)}.}
$$

在 $\theta=\pi/2$ 时，三种散射的两种螺旋度分量均等强。正向散射时，标量和反对称散射的反转分量消失。反向散射时，这两类散射的原螺旋度分量消失，比值发散。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For circularly polarized incident radiation, the angular distribution and the degree of depolarization $(I_{\parallel} / I_{\perp})$ are the same as in the scattering of natural light.

Let the vector e of the incident radiation have components $(1/\sqrt{2})(1, i, 0)$ in coordinates such that the xz-plane is the scattering plane and the z-axis is along n. Then the polarization vectors for the reverse and original circularly polarized components of the scattered radiation are

$$
\mathbf {e} ^ {\prime} = \frac {1}{\sqrt {2}} (\cos \vartheta , - i, - \sin \vartheta) \quad \text { and } \quad \mathbf {e} ^ {\prime} = \frac {1}{\sqrt {2}} (\cos \vartheta , i, - \sin \vartheta).
$$

Calculation of the intensity by means of (60.7) gives the reversal factors $P$ for the three types of scattering:

$$
P ^ {0} = \tan^ {4} \frac {1}{2} \vartheta , \quad P ^ {s} = \frac {1 3 + \cos^ {2} \vartheta + 1 0 \cos \vartheta}{1 3 + \cos^ {2} \vartheta - 1 0 \cos \vartheta}, \quad P ^ {a} = \frac {1 - \cos^ {4} \frac {1}{2} \vartheta}{1 - \sin^ {4} \frac {1}{2} \vartheta},
$$

where $\vartheta$ is the scattering angle.

---
