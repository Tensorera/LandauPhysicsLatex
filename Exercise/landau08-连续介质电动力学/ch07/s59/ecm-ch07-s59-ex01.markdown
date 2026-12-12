## 题面

> [中文第 8 卷 · §59 · 第 1 题 · 原书 PDF 第 272 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex) / [英文第 8 卷 · §59 · 第 1 题 · 原书 PDF 第 219 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch07-ex-s59-problems.tex)

半径为 $a$ 的各向同性导电球置于空间均匀的周期外磁场中。求球的磁极化率。

采用高斯单位制和本节的磁准静态近似，忽略位移电流，球与外部真空的磁导率均取为 $1$。设球的电导率为 $\sigma$，外场为 $\operatorname{Re}(\mathbf H_0 e^{-i\omega t})$，其中 $\omega>0$，$\mathbf H_0$ 是任意恒定复矢量。

## 解答

### 解题思路

球的磁极化率可以从球外磁场的偶极项读出。先构造球心处正则的球内磁场，再用球面上法向和切向磁场的连续条件确定偶极项的系数。

### 球内与球外的磁场

以下各场量均表示复振幅。在球内，安培定律、欧姆定律和法拉第定律给出

$$
\nabla\times\mathbf H=\frac{4\pi\sigma}{c}\mathbf E,
\qquad
\nabla\times\mathbf E=\frac{i\omega}{c}\mathbf H,
\qquad
\nabla\cdot\mathbf H=0.
$$

这里 $c$ 是光速。对第一式取旋度，并用 $\nabla\times\nabla\times\mathbf H=-\nabla^2\mathbf H$，得到

$$
\nabla^2\mathbf H^{(i)}+k^2\mathbf H^{(i)}=0,
\qquad
k^2=\frac{4\pi i\sigma\omega}{c^2},
\qquad
k=\frac{1+i}{\delta},
\qquad
\delta=\frac{c}{\sqrt{2\pi\sigma\omega}}.
$$

$\delta$ 是趋肤深度。$k$ 的量纲为长度的倒数，英文对照中写成与 $\delta$ 相乘的式子漏掉了除号。

均匀外场激发偶极角分布。令 $r=|\mathbf r|$、$\mathbf n=\mathbf r/r$，取球心处正则的径向标量解

$$
f(r)=\frac{\sin kr}{r},
\qquad
f''+\frac{2f'}r+k^2f=0.
$$

球内场可写成 $\mathbf H^{(i)}=\beta\nabla\times\nabla\times(f\mathbf H_0)$，其中 $\beta$ 待定。这一形式自动满足无散条件，旋度与拉普拉斯算符可交换，因此也满足球内的亥姆霍兹方程。记 $\mathbf H_{0n}=\mathbf n(\mathbf n\cdot\mathbf H_0)$、$\mathbf H_{0t}=\mathbf H_0-\mathbf H_{0n}$。由

$$
\nabla\times\nabla\times(f\mathbf H_0)
=\nabla\bigl[f'(\mathbf n\cdot\mathbf H_0)\bigr]+k^2f\mathbf H_0
$$

可知，梯度项的法向和切向部分分别为 $f''\mathbf H_{0n}$ 和 $(f'/r)\mathbf H_{0t}$。消去 $f''$ 后有

$$
\mathbf H^{(i)}_n=-2\beta\frac{f'}r\mathbf H_{0n},
\qquad
\mathbf H^{(i)}_t=\beta\left(\frac{f'}r+k^2 f\right)\mathbf H_{0t}.
$$

球外的感应场无旋、无散，且在无穷远处趋于零。球对称性使磁偶极矩的复振幅 $\mathbf m$ 与 $\mathbf H_0$ 成比例。记球体积为 $V=4\pi a^3/3$，以 $\mathbf m=V\alpha\mathbf H_0$ 定义单位体积的磁极化率 $\alpha$。外场与偶极场相加得到

$$
\mathbf H^{(e)}
=\mathbf H_0+
\frac{V\alpha}{r^3}
\bigl[3\mathbf n(\mathbf n\cdot\mathbf H_0)-\mathbf H_0\bigr].
$$

### 匹配球面并求极化率

法向 $B$ 连续。由于两侧磁导率都为 $1$，法向 $H$ 也连续。有限电导率下电流分布在球内，没有另加的面电流，故切向 $H$ 连续。令 $b=V\alpha/a^3$，在 $r=a$ 有

$$
-2\beta\frac{f'(a)}a=1+2b,
\qquad
\beta\left(\frac{f'(a)}a+k^2 f(a)\right)=1-b.
$$

第一式加上第二式的两倍，得 $2\beta k^2 f(a)=3$。再代入第一式，以 $x=ka$ 记无量纲变量，得到

$$
b=-\frac12-\frac{3}{2a k^2}\frac{f'(a)}{f(a)},
\qquad
\frac{f'(a)}{f(a)}=k\cot x-\frac1a.
$$

因此球的磁极化率为 $V\alpha$，其中

$$
\boxed{\alpha=-\frac{3}{8\pi}
\left(1-\frac{3}{x^2}+\frac{3}{x}\cot x\right),
\qquad x=ka.}
$$

令 $s=a/\delta$、$D=\cosh(2s)-\cos(2s)$，则 $x=(1+i)s$，并且

$$
\cot x=\frac{\sin(2s)-i\sinh(2s)}{D},
\qquad
\frac1{x^2}=-\frac{i}{2s^2}.
$$

代入并分离 $\alpha=\alpha'+i\alpha''$，得

$$
\alpha'=-\frac{3}{8\pi}
\left[1-\frac{3}{2s}\frac{\sinh(2s)-\sin(2s)}{D}\right],
\qquad
\alpha''=\frac{9}{16\pi s^2}
\left[s\frac{\sinh(2s)+\sin(2s)}{D}-1\right].
$$

虚部括号内的三角函数由同一个 $x=(1+i)a/\delta$ 决定，中文 OCR 中的异常项应为 $\sin(2a/\delta)$。

### 低频与强趋肤极限

当 $\delta\gg a$ 时，将 $\cot x$ 展开至 $x^5$ 项，得

$$
\cot x=\frac1x-\frac{x}{3}-\frac{x^3}{45}-\frac{2x^5}{945}+O(x^7),
\qquad
\alpha=\frac{x^2}{40\pi}+\frac{x^4}{420\pi}+O(x^6).
$$

用 $x^2=2is^2$、$x^4=-4s^4$，得到实部和虚部的首项

$$
\alpha'\sim-\frac{1}{105\pi}\left(\frac{a}{\delta}\right)^4
=-\frac{4\pi a^4\sigma^2\omega^2}{105c^4},
\qquad
\alpha''\sim\frac{1}{20\pi}\left(\frac{a}{\delta}\right)^2
=\frac{a^2\sigma\omega}{10c^2}.
$$

当 $\delta\ll a$ 时，$\cot x=-i+O(e^{-2s})$。保留至 $\delta/a$ 的阶次，得到

$$
\begin{aligned}
\alpha'&=-\frac{3}{8\pi}\left(1-\frac{3\delta}{2a}\right)
+O\bigl((\delta/a)^2\bigr),\\
\alpha''&=\frac{9\delta}{16\pi a}
+O\bigl((\delta/a)^2\bigr).
\end{aligned}
$$

其中 $\delta/a=c/(a\sqrt{2\pi\sigma\omega})$。极限值 $V\alpha'\to-a^3/2$ 使球面上的球外法向场 $(1+2V\alpha/a^3)\mathbf H_{0n}$ 趋于零，与完全排斥磁场的超导球相同。推导对任意复矢量 $\mathbf H_0$ 成立，因此也适用于线偏振、椭圆偏振和圆偏振外场。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The field $\mathbf{H}^{(0)}$ inside the sphere satisfies the equations $\triangle H^{(0)} + k^2\mathbf{H}^{(0)} = 0$ , div $\mathbf{H}^{(0)} = 0$ , where $k = (1 + j)\delta$ . We write this field in the form $\mathbf{H}^{(0)} = \text{curl}\mathbf{A}$ , where A satisfies the equation $\triangle A + k^2A = 0$ ; since H is an axial vector, A is a polar vector. By symmetry, the only constant vector on which the required solution can depend on the external field $\mathfrak{S}$ . We denote by $f$ the spherically symmetrical solution, finite for $r = 0$ , of the scalar equation $\triangle f + k^2f = 0$ , namely $f = (1/r)\sin kr$ . Then the polar vector, A which satisfies the equation $\triangle A + k^2A = 0$ and depends linearly on the constant axial vector $\mathfrak{S}$ , can be written as $\mathbf{A} = \beta \text{curl}(f\mathfrak{S})$ , where $\beta$ is a constant. Thus we have

$$
\begin{array}{l} \mathbf {H} ^ {(i)} = \beta \operatorname{curl} \operatorname{curl} (f \mathfrak {H}) \\ = \beta \left(\frac {f ^ {\prime}}{r} + k ^ {2} f\right) \mathfrak {H} - \beta \left(\frac {3 f ^ {\prime}}{r} + k ^ {2} f\right) (\mathfrak {n} \cdot \mathfrak {H}) \mathfrak {n}, \end{array}
$$

where n is a unit vector in the direction of r; the second derivative $f''$ has been eliminated by means of the equation $\triangle f + k^{2}f = 0$ .

The field $\mathbf{H}^{(e)}$ outside the sphere satisfies the equations $\operatorname{curl}\mathbf{H}^{(e)} = 0$ , $\operatorname{div}\mathbf{H}^{(e)} = 0$ . We put $\mathbf{H}^{(e)} = -\operatorname{grad}\phi + \mathfrak{H}; \phi$ satisfies the equation $\triangle \phi = 0$ and vanishes at infinity. Since $\phi$ depends linearly on the constant vector $\mathfrak{H}$ , we have $\phi = -V\alpha \mathfrak{H} \cdot \operatorname{grad}(1/r)$ , where $V = 4\pi a^3/3$ . Thus

$$
\begin{array}{l} \mathbf {H} ^ {(e)} = V \alpha \operatorname{grad} [ (\mathfrak {H} \cdot \operatorname{grad}) (1 / r) ] + \mathfrak {H} \\ = \frac {V \alpha}{r ^ {3}} [ 3 (\mathbf {u} \cdot \mathfrak {H}) \mathbf {u} - \mathfrak {H} ] + \mathfrak {H}. \end{array}
$$

It is evident that $V\alpha \mathfrak{H}$ is the magnetic moment of the sphere, so that $V\alpha$ is its magnetic polarizability (by symmetry, the tensor $\alpha_{ik}$ reduces to a scalar $\alpha \delta_{ik}$ ).

On the surface of the sphere $(r = a)$ , all the components of $\mathbf{H}$ must be continuous. Equating separately the components parallel and perpendicular to $\mathbf{n}$ , we obtain two equations to determine $\alpha$ and $\beta$ . The polarizability per unit volume is found to be

$$
\alpha = \alpha^ {\prime} + i \alpha^ {n} = - \frac {3}{8 \pi} \left[ 1 - \frac {3}{a ^ {2} k ^ {2}} + \frac {3}{a k} \cot a k \right],
$$

$$
\alpha^ {\prime} = - \frac {3}{8 \pi} \left[ 1 - \frac {3}{2} \frac {\delta}{a} \frac {\sinh (2 a / \delta) - \sin (2 a / \delta)}{\cosh (2 a / \delta) - \cos (2 a / \delta)} \right],
$$

$$
\alpha^ {\prime \prime} = - \frac {9 \delta^ {2}}{1 6 \pi a ^ {2}} \left[ 1 - \frac {a}{\delta} \frac {\sinh (2 a / \delta) + \sin (2 a / \delta)}{\cosh (2 a / \delta) - \cos (2 a / \delta)} \right].
$$

<!-- Source PDF p. 220 -->

In the limit of low frequencies ( $\delta \gg a$ ),

$$
\alpha^ {\prime} = - \frac {1}{1 0 5 \pi} \left(\frac {a}{\delta}\right) ^ {4} = - \frac {4 \pi}{1 0 5} \frac {a ^ {4} \sigma^ {2} \omega^ {2}}{c ^ {4}},
$$

$$
\alpha^ {\prime \prime} = \frac {1}{2 0 \pi} \left(\frac {a}{\delta}\right) ^ {2} = \frac {a ^ {2} \sigma \omega}{1 0 c ^ {2}}.
$$

For high frequencies ( $\delta \ll a$ ),

$$
\alpha^ {\prime} = - \frac {3}{8 \pi} \left[ 1 - \frac {3 \delta}{2 a} \right] = - \frac {3}{8 \pi} \left[ 1 - \frac {3 c}{2 a \sqrt {(2 \pi \sigma \omega)}} \right],
$$

$$
\alpha^ {\prime \prime} = \frac {9}{1 6 \pi} \frac {\delta}{a} = \frac {9 c}{1 6 \pi a \sqrt {(2 \pi \sigma \omega)}}.
$$

The limiting value $V\alpha' = -\frac{1}{2}a^{3}$ corresponds to the magnetic moment of a superconducting sphere; the corresponding value of $\alpha''$ could be found from formula (59.10), using the expression (54.3) for the field at the surface of a superconducting sphere.

The external field is assumed to be written in the complex form $\mathfrak{H} = \mathfrak{H}_0 e^{-i\omega t}$ with an arbitrary constant complex vector $\mathfrak{H}_0$ . The analysis therefore includes both the "linearly polarized" variable field whose direction is constant, and the elliptically or circularly polarized fields which rotate in some plane.

---
