## 题面

> [中文第 8 卷 · §34 · 第 6 题 · 原书 PDF 第 178 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex) / [英文第 8 卷 · §34 · 第 6 题 · 原书 PDF 第 139 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch04-ex-s34-problems.tex)

一个密绕柱形螺旋管的半径为 $b$，长度为 $h$，单位轴向长度上的匝数为 $n$，每匝电流为 $J$。采用高斯单位制，周围介质的磁导率为 $\mu_e=1$。当 $h\gg b$ 时，忽略端部场畸变的自感公式（34.3）为 $L_0=4\pi^2b^2n^2h$。求两端附近磁场的畸变对该公式的相对一阶修正。题面以 $l/h$ 表示这一阶数，其中 $l$ 指横向尺度，下文用 $b/h$ 表示。

## 解答

### 解题思路

将有限长螺旋管看作圆柱面上的环向面电流，用电流元之间的距离写出自感积分。改用两电流元的轴向间距 $\zeta$ 后，可先完成轴向积分，再从长管展开中找出比主项 $h$ 低一阶的项。

### 将自感写成轴向间距的积分

圆柱面上的面电流密度为 $\boldsymbol g=nJ\boldsymbol e_\varphi$。由面电流产生的矢势和磁能公式，有

$$
L=\frac{1}{J^2}\iint
\frac{\boldsymbol g_1\cdot\boldsymbol g_2}{R}\,
\mathrm df_1\,\mathrm df_2,
$$

其中 $R$ 为两个面元的距离。设它们的方位角差为 $\varphi$，轴向坐标为 $z_1,z_2$，则

$$
\boldsymbol g_1\cdot\boldsymbol g_2=n^2J^2\cos\varphi,
\qquad
R^2=(z_2-z_1)^2+4b^2\sin^2\frac{\varphi}{2}.
$$

面积元为 $b\,\mathrm d\varphi_i\,\mathrm dz_i$。整体方位角积分给出 $2\pi$，而方位角差的积分可由对称性化为 $[0,\pi]$ 上积分的两倍。再设 $\zeta=|z_2-z_1|$，对给定的 $\zeta$，较小的轴向坐标可在长度为 $h-\zeta$ 的区间内变化，两点的轴向次序有两种。故

$$
L=8\pi b^2n^2\int_0^\pi\cos\varphi\,\mathrm d\varphi
\int_0^h\frac{h-\zeta}{\sqrt{\zeta^2+4b^2\sin^2(\varphi/2)}}\,\mathrm d\zeta.
$$

### 长管展开与端部修正

记 $d=2b\sin(\varphi/2)$。先对 $\zeta$ 积分，在 $h\gg b$ 时展开，

$$
\begin{aligned}
\int_0^h\frac{h-\zeta}{\sqrt{\zeta^2+d^2}}\,\mathrm d\zeta
&=h\,\operatorname{arsinh}\frac{h}{d}-\sqrt{h^2+d^2}+d\\
&=h\ln\frac{2h}{d}-h+d+O\left(\frac{d^2}{h}\right).
\end{aligned}
$$

$\varphi=0$ 对应的对数奇点在角积分中可积。乘上 $\cos\varphi$ 后，与 $\varphi$ 无关的项积分为零。对余下的对数项分部积分，

$$
-\int_0^\pi\cos\varphi\ln\sin\frac{\varphi}{2}\,\mathrm d\varphi
=\frac12\int_0^\pi\sin\varphi\cot\frac{\varphi}{2}\,\mathrm d\varphi
=\frac{\pi}{2}.
$$

对线性项，令 $u=\cos(\varphi/2)$，得到

$$
\int_0^\pi\cos\varphi\sin\frac{\varphi}{2}\,\mathrm d\varphi
=2\int_0^1(2u^2-1)\,\mathrm du=-\frac23.
$$

代回自感积分，

$$
\boxed{
L=4\pi^2b^2n^2h
\left[1-\frac{8}{3\pi}\frac{b}{h}
+O\left(\frac{b^2}{h^2}\right)\right].
}
$$

所以两端畸变使自感减小，相对一阶修正为 $-8b/(3\pi h)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The self-inductance is calculated as a double integral over the surface of the solenoid:

$$
L = \frac {1}{J ^ {2}} \iint \frac {\mathbf {g} _ {1} \cdot \mathbf {g} _ {2}}{R} d f _ {1} d f _ {2},
$$

<!-- Source PDF p. 140 -->

where $\mathbf{g}$ is the surface current density ( $g = nJ$ ). In cylindrical polar coordinates

$$
\begin{array}{l} L = 2 \pi b ^ {2} n ^ {2} \int_ {0} ^ {h} \int_ {0} ^ {h} \int_ {0} ^ {2 \pi} \frac {\cos \phi d \phi d z _ {1} d z _ {2}}{\sqrt {[ (z _ {2} - z _ {1}) ^ {2} + 4 b ^ {2} \sin^ {2} \frac {1}{2} \phi ]}} \\ = 8 \pi b ^ {2} n ^ {2} \int_ {0} ^ {h} \int_ {0} ^ {\pi} \frac {(h - \zeta) \cos \phi d \phi d \zeta}{\sqrt {(\zeta^ {2} + 4 b ^ {2} \sin^ {2} \frac {1}{2} \phi)}}, \end{array}
$$

where $\phi$ is the angle between the diametral planes through $df_{1}$ and $df_{2}$ , and $\zeta = z_{2} - z_{1}$ . Effecting the integration with respect to $\zeta$ , we have for $h \gg b$

$$
L \cong 8 \pi b ^ {2} n ^ {2} \int_ {0} ^ {\pi} [ h \log \frac {h}{b \sin \frac {1}{2} \phi} - h + 2 b \sin \frac {1}{2} \phi ] \cos \phi d \phi ,
$$

and finally

$$
L = 4 \pi^ {2} b ^ {2} n ^ {2} [ h - 8 b / 3 \pi ].
$$

<!-- Source footnote, PDF p. 137 -->
$\dagger$ In Problems 1–6 we assume $\mu_{e}=1$ .

---
