## 题面

> [中文第 2 卷 · §61 · 第 2 题 · 原书 PDF 第 189 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex) / [英文第 2 卷 · §61 · 第 2 题 · 原书 PDF 第 168 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch07-ex-s61-problems.tex)

一束单色平面波垂直入射到衍射光栅上。光栅由在不透明平面屏上开出的 $N$ 条完全相同的无限长平行狭缝组成。每条狭缝宽 $2a$，相邻狭缝之间的不透明部分宽 $2b$。求夫琅禾费衍射的光强分布，并求狭缝数趋于无穷时各衍射级的总光强。

## 解答

### 解题思路

远场中，把狭缝平移一个周期只会给它的振幅乘上一个相位因子，因此可以先算单缝振幅，再对各缝的相位因子求和。求多缝极限时，要在每个主峰附近积分，因为峰越高也越窄。

### 有限条狭缝的角分布

取光栅为 $yz$ 平面，入射波沿 $x$ 轴正向传播，狭缝平行于 $z$ 轴。沿 $z$ 方向的平移对称性使衍射波的 $z$ 向波矢分量为零。记 $k=\omega/c$，以 $\theta$ 表示 $xy$ 平面内相对入射方向的有向衍射角。横向波矢分量为 $q=k\sin\theta$，本题沿用单缝题的小角近似 $q\simeq k\theta$。

令 $d=a+b$，相邻缝中心的距离为 $2d$。把第一条缝的中心取在 $y=0$，第 $j$ 条缝的中心就在 $y=2jd$，其中 $j=0,\ldots,N-1$。若孔内入射振幅为 $u_0$，则第一条缝的傅里叶振幅为

$$
u'_q=u_0\int_{-a}^{a}e^{-iqy}\,\mathrm{d}y
=2au_0\frac{\sin qa}{qa}.
$$

在第 $j$ 条缝的积分中令 $y=2jd+\eta$，积分就变成 $e^{-2ijqd}u'_q$。各缝振幅相加得到

$$
u_q=u'_q\sum_{j=0}^{N-1}e^{-2ijqd}
=u'_q e^{-i(N-1)qd}\frac{\sin Nqd}{\sin qd}.
$$

当 $qd=n\pi$ 时，各相位因子都等于 $1$，所以正弦之比的模应取极限值 $N$。

设 $I_0$ 为通过全部狭缝的总光强。单缝截获的光强为 $I_0/N$。按单缝题的傅里叶归一化，单缝在 $\mathrm{d}q$ 内的光强为

$$
\mathrm{d}I_{\rm 单缝}
=\frac{I_0/N}{2a}\left|\frac{u'_q}{u_0}\right|^2
\frac{\mathrm{d}q}{2\pi}.
$$

把单缝光强乘以相位和的模平方，就得到

$$
\mathrm{d}I
=\frac{I_0a}{N\pi}
\left(\frac{\sin Nqd}{\sin qd}\right)^2
\left(\frac{\sin qa}{qa}\right)^2\mathrm{d}q.
$$

在小角近似下代入 $q=k\theta$ 和 $\mathrm{d}q=k\,\mathrm{d}\theta$，有

$$
\mathrm{d}I
=\frac{I_0}{N\pi ak}
\left(\frac{\sin Nk\theta d}{\sin k\theta d}\right)^2
\frac{\sin^2(ka\theta)}{\theta^2}\,\mathrm{d}\theta.
$$

### 多缝极限与各级光强

干涉因子的主峰中心为 $q_n=n\pi/d$。有限 $N$ 时，单缝包络的斜率可使总强度的峰顶偏离 $q_n$。若单缝包络在 $q_n$ 处为零，该级在多缝极限下缺失。

在第 $n$ 级附近令 $\varepsilon=qd-n\pi$。由于 $\sin^2(Nqd)=\sin^2(N\varepsilon)$，且 $\sin^2(qd)\simeq\varepsilon^2$，主峰附近有

$$
\mathrm{d}I\simeq
I_0\frac{a}{d}
\left(\frac{\sin qa}{qa}\right)^2
\frac{\sin^2(N\varepsilon)}{\pi N\varepsilon^2}\,
\mathrm{d}\varepsilon.
$$

核函数 $K_N(\varepsilon)=\sin^2(N\varepsilon)/(\pi N\varepsilon^2)$ 在每个固定的 $\varepsilon\ne0$ 处**趋于**零。令 $u=N\varepsilon$，利用 $\int_{\mathbb R}(\sin u/u)^2\,\mathrm{d}u=\pi$，可见 $K_N$ 的总积分为 $1$。它在任意固定小邻域之外的积分又随 $N$ 增大而趋于零，因此 $K_N$ 在分布意义下趋于 $\delta(\varepsilon)$。

于是对第 $n$ 级积分时，单缝包络取 $q=q_n$ 处的值。若 $I_0$ 随光栅尺寸改变，下式给出的是各级占 $I_0$ 的比例。

$$
\frac{I^{(n)}}{I_0}
=\frac{a}{d}
\left[\frac{\sin(n\pi a/d)}{n\pi a/d}\right]^2.
$$

分别写出零级和非零级的结果为

$$
I^{(0)}=I_0\frac{a}{d},
\qquad
I^{(n)}=I_0\frac{d}{\pi^2a}
\frac{\sin^2(n\pi a/d)}{n^2}\quad(n\ne0).
$$

当非零整数 $n$ 满足 $na/d$ 为整数时，该级缺失。小角公式所描述的各级方向为 $\theta_n\simeq n\pi/(kd)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We choose the plane of the grating as the $yz$ plane, with the $z$ axis parallel to the slits. Diffraction occurs only in the $xy$ plane, and integration of (61.1) gives:

$$
u _ {q} = u _ {q} ^ {\prime} \sum_ {n = 0} ^ {N - 1} e ^ {- 2 i n q d} = u _ {q} ^ {\prime} \frac {1 - e ^ {- 2 i N q d}}{1 - e ^ {- 2 i q d}},
$$

where $d = a + b$ , and $u_{q}^{\prime}$ is the result of the integration over a single slit. Using the results of problem 1, we get:

$$
d I = \frac {I _ {0} a}{N \pi} \left(\frac {\sin N q d}{\sin q d}\right) ^ {2} \left(\frac {\sin q a}{q a}\right) ^ {2} d q = \frac {I _ {0}}{N \pi a k} \left(\frac {\sin N k \theta d}{\sin k \theta d}\right) ^ {2} \frac {\sin^ {2} k a \theta}{\theta^ {2}} d \theta
$$

$(I_{0}$ is the total intensity of the light passing through all the slits).

For the case of a large number of slits $(N\to\infty)$ , this formula can be written in another form. For values $q=\pi n/d$ , where n is an integer, dI/dq has a maximum; near such a maximum (i.e. for $qd=n\pi+\varepsilon$ , with $\varepsilon$ small)

$$
d I = I _ {0} a \left(\frac {\sin q a}{q a}\right) ^ {2} \frac {\sin^ {2} N \varepsilon}{\pi N \varepsilon^ {2}} d q.
$$

But for $N\to \infty$ , we have the formula†

$$
\lim _ {N \rightarrow \infty} \frac {\sin^ {2} N x}{\pi N x ^ {2}} = \delta (x).
$$

We therefore have, in the neighborhood of each maximum:

$$
d I = I _ {0} \frac {a}{d} \left(\frac {\sin q a}{q a}\right) ^ {2} \delta (\varepsilon) d \varepsilon ,
$$

i.e., in the limit the widths of the maxima are infinitely narrow and the total light intensity in the $n$ 'th maximum is

$$
I ^ {(n)} = I _ {0} \frac {d}{\pi^ {2} a} \frac {\sin^ {2} (n \pi a / d)}{n ^ {2}}.
$$

Original footnotes

$\dagger$ For $x \neq 0$ the function on the left side of the equation is zero, while according to a well-known formula of the theory of Fourier series,

$$\lim_{N\to \infty}\left(\frac{1}{\pi}\int_{-a}^{a}f(x)\frac{\sin^2Nx}{Nx^2} dx\right) = f(0).$$

From this we see that the properties of this function actually coincide with those of the $\delta$ -function (see the footnote on p. 7).

[Source: The Classical Theory of Fields, §61, Problem 2, English PDF pp. 168–169.]

---
