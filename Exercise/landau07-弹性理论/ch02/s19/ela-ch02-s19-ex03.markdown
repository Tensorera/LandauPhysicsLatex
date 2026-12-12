## 题面

> [中文第 7 卷 · §19 · 第 3 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex) / [英文第 7 卷 · §19 · 第 3 题 · 原书 PDF 第 96 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch02-ex-s19-problems.tex)

一根等截面圆杆一端固支，另一端自由，杆长为 $L$。在自由端施加大小为 $f$ 的集中力，力平行于未变形杆的轴线。求杆在平面内发生大挠度弯曲时的形状。图 16 所示为轴向压力的情形。

## 解答

### 解题思路

以杆的切线转角为未知量。自由端没有外加力偶，因而自由端曲率为零，可以用这个条件确定转角方程的第一积分，再由杆长确定自由端转角。

### 转角方程与杆形

取固支端为原点，$y$ 轴沿未变形的杆从固支端指向自由端，$x$ 轴沿横向。以 $l$ 表示从固支端量起的弧长，$\theta$ 表示切线从 $+y$ 向 $+x$ 转过的角。杆的伸长忽略，故

$$
\frac{dx}{dl}=\sin\theta,\qquad
\frac{dy}{dl}=\cos\theta.
$$

设 $E$ 为杨氏模量，$I$ 为截面对弯曲轴的截面二次矩。截面弯矩以 $\theta$ 增大的方向为正，故 $M=EI\,d\theta/dl$。截面内力为 $-f\mathbf e_y$，其与单位切线的叉积给出弯矩沿弧长的变化率，于是

$$
EI\,\theta''=-f\sin\theta,\qquad
\theta(0)=0,\qquad \theta'(L)=0,
$$

其中撇号表示对 $l$ 求导。令 $\theta_0=\theta(L)$。将方程乘以 $\theta'$，并在自由端代入 $\theta'(L)=0$，得到

$$
\frac{EI}{2}(\theta')^2=f(\cos\theta-\cos\theta_0).
$$

先取向 $+x$ 弯曲、从固支端到自由端转角单调增加的分支，故 $0<\theta_0<\pi$，并取 $\theta'$ 的正根。由此得到

$$
l(\theta)=\sqrt{\frac{EI}{2f}}
\int_0^\theta\frac{du}{\sqrt{\cos u-\cos\theta_0}},
\qquad L=l(\theta_0).
$$

将 $dl/d\theta$ 代入坐标积分。横向坐标的积分可用 $d(\cos u-\cos\theta_0)=-\sin u\,du$ 直接算出，因而杆形为

$$
\begin{aligned}
x(\theta)
&=\sqrt{\frac{2EI}{f}}
\left(\sqrt{1-\cos\theta_0}-\sqrt{\cos\theta-\cos\theta_0}\right),\\
y(\theta)
&=\sqrt{\frac{EI}{2f}}
\int_0^\theta\frac{\cos u\,du}{\sqrt{\cos u-\cos\theta_0}},
\qquad 0\leq\theta\leq\theta_0 .
\end{aligned}
$$

取 $x$ 的相反数即得向另一侧弯曲的杆形。

### 屈曲临界力与其他平衡分支

当 $\theta_0$ 很小时，$\cos u-\cos\theta_0\simeq(\theta_0^2-u^2)/2$，于是

$$
L\simeq \sqrt{\frac{EI}{f}}\int_0^{\theta_0}
\frac{du}{\sqrt{\theta_0^2-u^2}}
=\frac{\pi}{2}\sqrt{\frac{EI}{f}}.
$$

要判定非零挠度在哪一侧出现，令 $k=\sin(\theta_0/2)$，并在精确长度积分中作代换 $\sin(u/2)=k\sin v$。得到

$$
L=\sqrt{\frac{EI}{f}}K(k),\qquad
K(k)=\int_0^{\pi/2}\frac{dv}{\sqrt{1-k^2\sin^2 v}}.
$$

$K(k)$ 从 $K(0)=\pi/2$ 严格递增，并在 $k\to1$ 时发散。因此，给定 $L$ 时，这一非零挠度分支在

$$
f>f_{\mathrm{cr}}=\frac{\pi^2 EI}{4L^2}
$$

时存在。等号对应振幅趋于零、弯曲分支与直杆分支相接。直杆对任意 $f$ 都满足平衡条件，但其势能对小转角扰动的二次项为 $\tfrac12\int_0^L(EI\,\theta'^2-f\theta^2)\,dl$。固支端转角为零、自由端弯矩为零的最低模态是 $\sin(\pi l/(2L))$，其二次项在 $f=f_{\mathrm{cr}}$ 时变为零，超过该值后为负。

若计入转角在两个转折值 $\pm\theta_{\mathrm m}$ 之间往返的高阶平衡形状，每次过零到最近转折点的弧长都是 $\sqrt{EI/f}\,K(\sin(\theta_{\mathrm m}/2))$。固支端从零转角出发，自由端须停在转折点，故全长是这一弧长的 $2n+1$ 倍，其中 $n=0,1,2,\ldots$。各段由同一第一积分在转折点换号接续，相应的临界力是 $(2n+1)^2f_{\mathrm{cr}}$。

若端力沿轴线向外拉，第一积分改为 $EI(\theta')^2/2=f(\cos\theta_0-\cos\theta)$。在固支端 $\theta=0$，右边至多为零，故必有 $\theta'(0)=0$，从而只有直杆解。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We have $\mathbf{F} = -\mathbf{f}$ ; the co-ordinate axes are taken as shown in Fig. 16. The boundary conditions are $\theta = 0$ for $l = 0$ , $\theta' = 0$ for $l = L$ . Then

$$
l = \sqrt {(\frac {1}{2} E I / f)} \int_ {0} ^ {\theta} \frac {\mathrm{d} \theta}{\sqrt {(\cos \theta - \cos \theta_ {0})}},
$$

where

$$
\theta_ {0} = \theta (L)
$$

is given by

$$
L = \sqrt {(\frac {1}{2} E I / f)} \int_ {0} ^ {\theta_ {0}} \frac {\mathrm{d} \theta}{\sqrt {(\cos \theta - \cos \theta_ {0})}}.
$$

For $x$ and $y$ we obtain

$$
x = \sqrt {(2 E I / f)} [ \sqrt {(1 - \cos \theta_ {0})} - \sqrt {(\cos \theta - \cos \theta_ {0})} ],
$$

$$
y = \sqrt {(E I / 2 f)} \int_ {0} ^ {\theta} \frac {\cos \theta \mathrm{d} \theta}{\sqrt {(\cos \theta - \cos \theta_ {0})}}.
$$

For a small deflection, $\theta_0 \ll 1$ , and we can write

$$
L \approx \sqrt {(E I / f)} \int_ {0} ^ {\theta_ {0}} \frac {\mathrm{d} \theta}{\sqrt {(\theta_ {0} {} ^ {2} - \theta^ {2})}} = \frac {1}{2} \pi \sqrt {(E I / f)},
$$

i.e. $\theta_0$ does not appear. This shows that, in accordance with the result of §21, Problem 3, the solution in question exists only for $f \geqslant \pi^2 EI / 4L^2$ , i.e. when the rectilinear shape ceases to be stable.

---
