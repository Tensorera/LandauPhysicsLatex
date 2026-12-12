## 题面

> [中文第 1 卷 · §32 · 第 4 题 · 原书 PDF 第 119 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 4 题 · 原书 PDF 第 130 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

试求图 39 所示系统的动能。$OA$ 和 $AB$ 是两根长度均为 $l$ 的均质细杆，在 $A$ 点铰接。杆 $OA$ 可在图示平面内绕固定点 $O$ 转动，杆 $AB$ 的端点 $B$ 沿 $Ox$ 轴滑动。

![原书图 39](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0119-1947.jpg>)

## 解答

### 解题思路

给定杆 $OA$ 的转角后，利用 $B$ 在 $Ox$ 轴上以及两杆等长求出 $B$ 的坐标。再由两杆中点的速度和各自的角速度计算动能。

### 两杆的运动与动能

令 $\varphi$ 为从 $Ox$ 正向量到 $OA$ 的有向角，设两杆的质量分别为 $\mu_1,\mu_2$。取 $A=(l\cos\varphi,l\sin\varphi)$、$B=(x_B,0)$，由 $AB=l$ 得

$$
(x_B-l\cos\varphi)^2=l^2\cos^2\varphi,
\qquad
x_B(x_B-2l\cos\varphi)=0.
$$

图 39 所取的滑动构型对应 $x_B=2l\cos\varphi$。在这支运动上，$\overrightarrow{AB}=l(\cos\varphi,-\sin\varphi)$，故两杆的有向角速度分别为 $\dot\varphi$ 和 $-\dot\varphi$。

杆 $OA$ 的质心距 $O$ 为 $l/2$，速率为 $l|\dot\varphi|/2$。杆 $AB$ 的质心是 $A$、$B$ 的中点，坐标及速率平方为

$$
X=\frac{3l}{2}\cos\varphi,\qquad
Y=\frac{l}{2}\sin\varphi,
$$

$$
\dot X^2+\dot Y^2
=\frac{l^2}{4}(9\sin^2\varphi+\cos^2\varphi)\dot\varphi^2
=\frac{l^2}{4}(1+8\sin^2\varphi)\dot\varphi^2.
$$

质量为 $\mu_i$ 的均质细杆对过中点且垂直于运动平面的轴的转动惯量为

$$
I_i=\frac{\mu_i}{l}\int_{-l/2}^{l/2}s^2\,\mathrm ds
=\frac{\mu_i l^2}{12},
$$

其中 $s$ 是沿杆从中点量起的坐标。将每根杆的质心平动动能与绕质心转动的动能相加，得到

$$
\begin{aligned}
T_{OA}&=\frac12\mu_1\frac{l^2}{4}\dot\varphi^2
+\frac12 I_1\dot\varphi^2
=\frac{\mu_1 l^2}{6}\dot\varphi^2,\\
T_{AB}&=\frac12\mu_2\frac{l^2}{4}(1+8\sin^2\varphi)\dot\varphi^2
+\frac12 I_2\dot\varphi^2
=\mu_2 l^2\left(\frac16+\sin^2\varphi\right)\dot\varphi^2.
\end{aligned}
$$

因此 $T=l^2\bigl((\mu_1+\mu_2)/6+\mu_2\sin^2\varphi\bigr)\dot\varphi^2$。按原解采用的等质量条件 $\mu_1=\mu_2=\mu$，有

$$
\boxed{T=\frac{\mu l^2}{3}(1+3\sin^2\varphi)\dot\varphi^2}.
$$

两杆各自均质只保证各自的线密度恒定，所以上式中的共同质量 $\mu$ 还用到了两杆等质量的条件。坐标约束的另一支 $x_B=0$ 表示 $B$ 始终与 $O$ 重合，两杆重叠着绕 $O$ 转动，此时 $T=(\mu_1+\mu_2)l^2\dot\varphi^2/6$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The velocity of the centre of mass of the rod OA (which is at the middle of the rod) is $\frac{1}{2}I\phi$ , where $\phi$ is the angle AOB. The kinetic energy of the rod OA is therefore $T_{1}=\frac{1}{8}\mu I^{2}\phi^{2}+\frac{1}{2}I\phi^{2}$ , where $\mu$ is the mass of each rod.

The Cartesian co-ordinates of the centre of mass of the rod $AB$ are $X = \frac{1}{2} I \cos \phi, Y = \frac{1}{4} I \sin \phi$ . Since the angular velocity of rotation of this rod is also $\phi$ , its kinetic energy is $T_{2} = \frac{1}{2} \mu (\dot{X}^{2} + \dot{Y}^{2}) + \frac{1}{2} I \dot{I}^{2} = \frac{1}{2} \mu I^{2}(1 + 8 \sin^{2} \phi) \phi^{2} + \frac{1}{2} I \dot{I}^{2}$ . The total kinetic energy of this system is therefore $T = \frac{1}{3} \mu I^{2}(1 + 3 \sin^{2} \phi) \phi^{2}$ , since $I = \frac{1}{2} \mu I^{2}$ (see Problem 2(a)).

[Source: Mechanics, §32, Problem 4, English PDF p. 130.]

---
