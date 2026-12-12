## 题面

> [中文第 6 卷 · §105 · 第 2 题 · 原书 PDF 第 470 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s105-problems.tex) / [英文第 6 卷 · §105 · 第 2 题 · 原书 PDF 第 415 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s105-problems.tex)

对于理想气体的一维等温流，推导与式（105.3）类似的方程。

## 解答

### 解题思路

等温条件给出了压强与密度的关系。先把欧拉方程中的压强梯度写成一个标量的梯度，再通过速度势和勒让德变换，把速度与这个标量变成自变量，最后用连续性方程求变换后势函数的方程。

### 从欧拉方程到速度势

设 $x$ 为流向坐标，$t$ 为时间，$v$、$\rho$、$p$ 分别为速度、密度和压强。理想气体在给定温度下满足 $p=c_T^2\rho$，其中 $c_T^2=(\partial p/\partial\rho)_T$ 为常数。定义

$$
\mu=\int_{\rho_{\rm ref}}^\rho\frac{\mathrm dp}{\rho}
=c_T^2\ln\frac{\rho}{\rho_{\rm ref}},
$$

其中 $\rho_{\rm ref}$ 是任取的参考密度。于是 $\mu_x=p_x/\rho$，它在等温流的伯努利方程中起到绝热流中比焓的作用。一维无黏欧拉方程给出

$$
v_t+\partial_x\left(\frac{v^2}{2}+\mu\right)=0.
$$

取速度势 $\Phi$ 使 $\Phi_x=v$，并利用 $\Phi$ 可加任意时间函数的自由度，得到 $\Phi_t=-\mu-v^2/2$，从而

$$
\mathrm d\Phi=v\,\mathrm dx-\left(\mu+\frac{v^2}{2}\right)\mathrm dt.
$$

### 以 $\mu$ 和 $v$ 为自变量

在 $(x,t)$ 到 $(\mu,v)$ 的变换局部可逆处，定义

$$
\chi(\mu,v)=\Phi-xv+t\left(\mu+\frac{v^2}{2}\right).
$$

由 $\mathrm d\chi=t\,\mathrm d\mu+(vt-x)\,\mathrm dv$ 得到

$$
t=\chi_\mu,\qquad x=v\chi_\mu-\chi_v.
$$

另一方面，连续性方程 $\rho_t+v\rho_x+\rho v_x=0$ 乘以 $c_T^2/\rho$ 后成为

$$
\mu_t+v\mu_x+c_T^2v_x=0.
$$

令 $J=x_\mu t_v-x_vt_\mu$。对坐标变换求逆，有 $\mu_t=-x_v/J$、$\mu_x=t_v/J$、$v_x=-t_\mu/J$，所以连续性方程变为 $-x_v+vt_v-c_T^2t_\mu=0$。代入 $x_v=t+vt_v-\chi_{vv}$ 与 $t_\mu=\chi_{\mu\mu}$，得到所求的常系数线性方程

$$
\boxed{c_T^2\chi_{\mu\mu}+\chi_\mu-\chi_{vv}=0.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For isothermal flow, the heat function w in Bernoulli's equation is replaced by

$$
\mu = \int \mathrm{d} p / \rho = c _ {T} ^ {2} \int \mathrm{d} \rho / \rho = c _ {T} ^ {2} \log \rho ,
$$

where $c_{T}^{2} = (\partial p / \partial \rho)_{T}$ is the square of the isothermal velocity of sound. For a perfect gas $c_{T} = constant$ . Taking the quantity $\mu$ (instead of w) as an independent variable, we obtain, by the same method as in the text, the following linear equation with constant coefficients:

$$
c _ {T} ^ {2} \frac {\partial^ {2} \chi}{\partial \mu^ {2}} + \frac {\partial \chi}{\partial \mu} - \frac {\partial^ {2} \chi}{\partial v ^ {2}} = 0.
$$

---
