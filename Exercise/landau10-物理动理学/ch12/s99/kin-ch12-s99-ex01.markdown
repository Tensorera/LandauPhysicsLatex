## 题面

> [中文第 10 卷 · §99 · 第 1 题 · 原书 PDF 第 409 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch12-ex-s99-problems.tex) / [英文第 10 卷 · §99 · 第 1 题 · 原书 PDF 第 440 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch12-ex-s99-problems.tex)

对于稀的过饱和溶液，求溶质析出时的核大小扩散系数。假定析出核为球形。

## 解答

### 解题思路

以球核半径 $a$ 作为大小变量。先用曲面上的平衡浓度确定流向球核的溶质扩散通量，再把通量换成半径的增长速度。将这个速度在临界半径附近线性化，就可由核大小的漂移与扩散关系求出 $B(a_{\rm cr})$。

### 临界半径与核表面的平衡浓度

取 $k_{\rm B}=1$，使温度 $T$ 具有能量单位。设 $\alpha$ 为核与溶液之间的界面张力，$v'$ 为析出相中每个分子所占的体积，$c$ 为远处溶液的溶质数浓度，$c_{0\infty}$ 为与析出相的平表面平衡时的饱和浓度。在稀溶液近似下，固定温度和压力时，溶质化学势差为

$$
\Delta\mu=\mu'-\mu'_0=T\ln\frac{c}{c_{0\infty}},
$$

其中 $\mu'_0$ 是与平表面平衡时的化学势。形成半径为 $a$ 的球核需要的可逆功为

$$
W(a)=4\pi\alpha a^2-\frac{4\pi a^3}{3v'}\Delta\mu.
$$

表面项提高自由能，体积项反映溶质从过饱和溶液中析出时的自由能降低。由 $W'(a_{\rm cr})=0$ 和 $\Delta\mu>0$ 得

$$
a_{\rm cr}=\frac{2\alpha v'}{\Delta\mu},
\qquad
W''(a_{\rm cr})=-8\pi\alpha.
$$

设 $c_{0a}$ 为与半径 $a$ 的球面平衡时的溶质浓度。界面平衡要求 $T\ln(c_{0a}/c_{0\infty})=2\alpha v'/a$。在临界半径附近，若相对过饱和度 $(c-c_{0\infty})/c_{0\infty}$ 很小，即可将对数和曲率引起的浓度变化都展开到一阶，得到

$$
\begin{aligned}
a_{\rm cr}&\simeq\frac{2\alpha v'c_{0\infty}}{T(c-c_{0\infty})},\\
c_{0a}&\simeq c_{0\infty}\left(1+\frac{2\alpha v'}{Ta}\right)
\simeq c_{0\infty}+\frac{a_{\rm cr}}{a}(c-c_{0\infty}).
\end{aligned}
$$

这里，溶液稀薄使化学势可采用对数形式，相对过饱和度小才使上述一阶展开成立。

### 溶质扩散通量与核的增长速度

设 $D$ 为溶质在溶液中的空间扩散系数，$r$ 为到核中心的距离。当核的增长由溶液中的扩散控制时，核表面可取为局部平衡，核外浓度场可按瞬时半径 $a$ 作准定态处理。球对称扩散方程及边界条件为

$$
\frac{1}{r^2}\frac{\mathrm d}{\mathrm dr}
\left(r^2\frac{\mathrm dc(r)}{\mathrm dr}\right)=0,
\qquad
c(a)=c_{0a},\qquad c(\infty)=c.
$$

通解为常数与 $1/r$ 项之和。代入边界条件得到

$$
c(r)=c-(c-c_{0a})\frac{a}{r}.
$$

径向粒子流密度为 $-D\,\mathrm dc(r)/\mathrm dr$，以流向核为正的净流量为

$$
I=4\pi r^2D\frac{\mathrm dc(r)}{\mathrm dr}
=4\pi Da(c-c_{0a})
\simeq 4\pi D(c-c_{0\infty})(a-a_{\rm cr}).
$$

每沉积一个分子，核的体积增加 $v'$。因此

$$
\left(\frac{\mathrm da}{\mathrm dt}\right)_{\rm macro}
=\frac{Iv'}{4\pi a^2}
\simeq \frac{Dv'}{a^2}(c-c_{0\infty})(a-a_{\rm cr}).
$$

超临界核增长，亚临界核溶解。临界核处的净流量为零。

### 临界半径处的核大小扩散系数

设 $f(a,t)$ 为半径的概率密度。按本节式 (99.12) 所用的约定，半径空间的扩散流为 $-B(a)\partial_a f$，宏观增长速度 $v_a=(\mathrm da/\mathrm dt)_{\rm macro}$ 给出漂移流 $v_a f$。细致平衡要求局部玻尔兹曼权重 $f\propto e^{-W/T}$ 使总流为零，所以

$$
v_a=-\frac{B(a)}{T}W'(a).
$$

在 $a_{\rm cr}$ 附近，$W'(a)\simeq-8\pi\alpha(a-a_{\rm cr})$。比较两种表达式中 $a-a_{\rm cr}$ 的系数，得到弱过饱和近似下的结果

$$
\boxed{
B(a_{\rm cr})\simeq
\frac{TDv'(c-c_{0\infty})}{8\pi\alpha a_{\rm cr}^2}
\simeq
\frac{D(v')^2c_{0\infty}}{4\pi a_{\rm cr}^3}
}.
$$

第二个形式用临界半径公式消去了 $c-c_{0\infty}$。其中 $(v')^2c_{0\infty}/a_{\rm cr}^3$ 无量纲，故 $B$ 的量纲为长度平方除以时间，正是半径作为扩散变量所要求的量纲。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The thermodynamic formulae are as follows. The critical radius at which a nucleus is precipitated from a supersaturated solution is

$$
a _ {\alpha} = 2 \alpha v ^ {\prime} / (\mu^ {\prime} - \mu \delta);
$$

see SP 1, §162. Problem 2. In the present case, $\mu_{\mathrm{b}}^{\prime}$ and $v^{\prime}$ are the chemical potential and molecular volume of the substance of the nucleus, and $\mu^{\prime}$ the chemical potential of the solute in solution: $\mu^{\prime} = T\log c + \psi (P,T)$ , where $c$ is the concentration. With the concentrated $c_{0}$ , of the saturated solution above a plane surface of solute: $T\log c_{0} + \psi = \mu_{0}^{\prime}$ , we have

$$
\mu^ {\prime} - \mu_ {0} ^ {\prime} = T \log (c / c _ {0}) \approx T (c - c _ {0}) / c _ {0};
$$

the latter equation is valid for weak solutions. The critical radius is therefore

$$
a _ {c r} = 2 \alpha v ^ {\prime} c _ {0 \infty} / T (c - c _ {0 \infty}).\tag{1}
$$

The formula

$$
\begin{array}{r l} c _ {0 a} & = c _ {0 a} (1 + 2 \alpha v ^ {\prime} / T a) \\ & = c _ {0 a} + (a _ {c i} / a) (c - c _ {0 a}) \end{array}\tag{2}
$$

gives the saturation concentration $c_{0}$ above a spherical solute surface with radius a.

The substance reaches the nucleus as it grows, beyond the critical range, by diffusion from the surrounding solution. In a steady state, the spherically symmetric concentration distribution $c(r)$ round a nucleus of radius a is given by the solution of the diffusion equation

$$
D \triangle c (r) = D \frac {1}{r} \frac {\partial^ {2}}{\partial r ^ {2}} r c (r) = \frac {\partial c (r)}{\partial t} = 0,
$$

with the boundary conditions $c(\infty) = c$ (the given value of the concentration of the supersaturated solution) and $c(a) = c_0$ . Hence

$$
c (r) = c - \left(c - c _ {0 s}\right) a / r,
$$

and the diffusional flux towards the nucleus is

$$
\begin{array}{r l} I & = 4 \pi r ^ {2} D d c / d r \\ & = 4 \pi D a (c - c _ {0 *}) \\ & = 4 \pi D (c - c _ {0 *}) (a - a _ {c t}); \end{array}
$$

in the last equation, formula (2) is used.

If the concentration is defined as the number of dissolved molecules per unit volume, then I is the number of molecules deposited on the surface of the nucleus per unit time. We have

$$
\begin{array}{r l} (d a / d t) _ {n a c r o} & = I v ^ {\prime} / 4 \pi a ^ {2} \\ & = (D v ^ {\prime} / a ^ {2}) (a - a _ {c r}) (c - c _ {0 *}) \end{array}
$$

<!-- Source PDF p. 441 -->

and, from (99.12),

$$
\begin{array}{r} B (a _ {c r}) = T D v ^ {\prime} (c - c _ {0 *}) / 8 \pi \alpha a _ {c r} ^ {2} \\ = D v ^ {\prime 2} c _ {0 *} / 4 \pi a _ {c r} ^ {1}. \end{array}
$$

---
