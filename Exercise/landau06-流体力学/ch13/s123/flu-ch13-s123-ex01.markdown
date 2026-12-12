## 题面

> [中文第 6 卷 · §123 · 第 1 题 · 原书 PDF 第 541 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch13-ex-s123-problems.tex) / [英文第 6 卷 · §123 · 第 1 题 · 原书 PDF 第 485 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch13-ex-s123-problems.tex)

在细长体超声速流动近似下，求体积 $V$ 和长度 $l$ 均给定时，所受波阻最小的细长旋转体的形状。

## 解答

### 解题思路

用轴向截面积 $S(x)$ 描述旋转体，波阻由截面积沿轴向的变化决定。把 $S'(x)$ 展成适合两个端点的正弦级数后，固定体积只会固定一个系数，因而可以直接找出使波阻最小的截面分布。

### 将波阻写成各阶系数的平方和

从物体前端沿来流方向量取 $x$，设 $f(x)=S'(x)$，并令

$$
x=\frac{l}{2}(1-\cos\theta),\qquad
f(x)=l\sum_{n=1}^{\infty}A_n\sin n\theta,\qquad
0\le\theta\le\pi.
$$

这里取正号，使正的 $A_2$ 对应前半段面积增大。所给中英文材料的级数前都带负号，随后却给出正比于 $A_2$ 的面积和体积。若保留级数的负号，后面两式也须相应变号。

设来流密度、速率为 $\rho_\infty,v_\infty$。以 $\rho_\infty v_\infty^2l^2/2$ 归一化波阻，细长体声学比拟给出的阻力系数为

$$
C_x=-\frac{1}{2\pi l^2}\int_0^l\!\int_0^l
f'(x)f'(\xi)\ln\frac{|x-\xi|}{l}\,\mathrm d\xi\,\mathrm dx.
$$

在角变量中，$f'(x)\mathrm dx=l\sum_n n A_n\cos n\theta\,\mathrm d\theta$。若 $\xi=l(1-\cos\psi)/2$，对数核可展开为

$$
-\ln\frac{|x-\xi|}{l}
=2\ln 2+2\sum_{n=1}^{\infty}
\frac{\cos n\theta\cos n\psi}{n}.
$$

常数项与各余弦项正交，而 $\int_0^\pi\cos^2 n\theta\,\mathrm d\theta=\pi/2$。代入波阻积分便得到

$$
C_x=\frac{\pi}{4}\sum_{n=1}^{\infty}nA_n^2.
$$

### 端点和体积约束

由于两端的截面积均为零，

$$
0=S(l)-S(0)=\int_0^l f(x)\,\mathrm dx
=\frac{l^2}{2}\sum_n A_n\int_0^\pi\sin n\theta\sin\theta\,\mathrm d\theta
=\frac{\pi l^2}{4}A_1.
$$

故 $A_1=0$。再由 $S(0)=0$ 对体积积分作分部积分，

$$
\begin{aligned}
V&=\int_0^l S(x)\,\mathrm dx
=\int_0^l(l-x)f(x)\,\mathrm dx\\
&=\frac{l^3}{4}\sum_{n\ge 2} A_n
\int_0^\pi(1+\cos\theta)\sin\theta\,\sin n\theta\,\mathrm d\theta
=\frac{\pi l^3}{16}A_2.
\end{aligned}
$$

最后一步用到 $\cos\theta\sin\theta=\frac12\sin 2\theta$。体积由此固定 $A_2=16V/(\pi l^3)$，各阶 $n\ge 3$ 的系数只会增加波阻，因此最小值在这些系数全为零时取得。

### 最优截面积与半径

此时 $f=lA_2\sin 2\theta$，所以

$$
S(x)=l^2A_2\int_0^\theta\sin^2 u\cos u\,\mathrm du
=\frac{l^2A_2}{3}\sin^3\theta
=\frac{16V}{3\pi l}
\left(\frac{4x(l-x)}{l^2}\right)^{3/2}.
$$

这条截面积曲线在两端为零，在内部为正，可以构成旋转体。用 $S=\pi R^2$ 得到半径

$$
\boxed{
R(x)=\frac{4}{\pi}\sqrt{\frac{V}{3l}}
\left(\frac{4x(l-x)}{l^2}\right)^{3/4}
}.
$$

括号内为无量纲量，前面的系数具有长度量纲。英文材料给出的半径式按字面读取，外层根号会使其量纲成为长度的平方根。由截面积开平方可确定上式的根号范围和幂次。

最优形状关于 $x=l/2$ 对称，最大截面积为 $S_{\max}=16V/(3\pi l)$。对应的最小阻力系数是

$$
\boxed{
C_{x,\min}=\frac{128}{\pi}\left(\frac{V}{l^3}\right)^2
=\frac{9\pi}{2}\left(\frac{S_{\max}}{l^2}\right)^2.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. On account of the analogy mentioned in the text, we introduce a variable $\theta$ such that $x = \frac{1}{2} l(1 - \cos \theta)$ ( $0 \leqslant \theta \leqslant \pi$ ; the origin of $x$ is at the leading end of the body); and write the function $f(x) = S'(x)$ as

$$
f = - l \sum_ {n = 2} ^ {\infty} A _ {n} \sin n \theta ;
$$

the condition $S = 0$ for $x = 0$ and $l$ means that only terms with $n \geqslant 2$ can appear in the sum. The drag coefficient is then

$$
C _ {x} = \frac {1}{4} \pi \sum_ {n = 2} ^ {\infty} n A _ {n} ^ {2}.
$$

The area $S(x)$ and the total volume V of the body are calculated from the function $f(x)$ as

$$
S = \int_ {0} ^ {x} f (x) \mathrm{d} x, \quad V = \int_ {0} ^ {l} S (x) \mathrm{d} x.
$$

<!-- Source PDF p. 486 -->

A simple calculation gives $V = \pi l^3 A_2 / 16$ , i.e. the volume is determined by the coefficient $A_2$ alone. The minimum $F_x$ is therefore reached if $A_n = 0$ for $n \geqslant 3$ . The result is

$$
C _ {x, \min} = (1 2 8 / \pi) (V / l ^ {3}) ^ {2} = (9 \pi / 2) (S _ {\max} / l ^ {2}) ^ {2}.
$$

The cross-sectional area of the body is $S = \frac{1}{3}l^{2}A_{2}\sin^{3}\theta$ , and the radius as a function of x is therefore $R(x) = \sqrt{2(8/\pi)(V/3l^{4})^{1/2}[x(l-x)]^{3/4}}$ . The body is symmetrical about the plane $x = \frac{1}{2}l$ .

---
