## 题面

> [中文第 10 卷 · §39 · 第 1 题 · 原书 PDF 第 161 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch03-ex-s39-problems.tex) / [英文第 10 卷 · §39 · 第 1 题 · 原书 PDF 第 170 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch03-ex-s39-problems.tex)

对于离子温度低于电子温度的等离体中的离子声波，确定式 (39.2) 的非线性系数 $\alpha$ 和色散系数 $\beta$。英文题面给出的近似条件为 $T_{\mathrm i}\ll T_{\mathrm e}$，以下取忽略离子热压的领先阶。以沿正 $x$ 方向传播的波为例，式 (39.2) 对离子数密度扰动 $\delta N$ 写为

$$
\partial_t\delta N+u_0\partial_x\delta N
+\alpha\,\delta N\,\partial_x\delta N
+\beta\,\partial_x^3\delta N=0.
$$

## 解答

### 解题思路

$\beta$ 由线性色散中的 $k^3$ 项确定，所以计算它时要保留泊松方程给出的有限德拜长度。$\alpha$ 则由局部波速对密度的依赖决定，可以在准中性极限中用连续性方程和离子动量方程求出。

### 由线性色散确定 $\beta$

设离子质量为 $M$、电荷为 $ze$，平衡离子数密度为 $N_0$，平衡电子数密度为 $zN_0$。采用高斯单位制，定义

$$
u_0^2=\frac{zT_{\mathrm e}}{M},\qquad
a_{\mathrm e}^2=\frac{T_{\mathrm e}}{4\pi e^2zN_0}.
$$

设电势扰动为 $\varphi$。对形如 $\exp(\mathrm{i}kx-\mathrm{i}\omega t)$ 的小扰动，电子的等温玻尔兹曼响应给出 $\delta N_{\mathrm e}=zN_0 e\varphi/T_{\mathrm e}$。泊松方程和线性离子流体方程分别给出

$$
(k^2+a_{\mathrm e}^{-2})\varphi=4\pi ze\,\delta N,\qquad
\omega\delta N=kN_0v,\qquad
M\omega v=kze\varphi .
$$

消去 $\varphi$ 和离子速度 $v$，得 $\omega^2=u_0^2 k^2/(1+k^2a_{\mathrm e}^2)$。取右行分支并按 $ka_{\mathrm e}$ 展开，

$$
\omega=u_0 k(1+k^2a_{\mathrm e}^2)^{-1/2}
=u_0k-\frac12u_0a_{\mathrm e}^2k^3+O(u_0a_{\mathrm e}^4 k^5).
$$

式 (39.2) 中 $\partial_x^3$ 对应 $-\mathrm{i}k^3$，线性色散为 $\omega=u_0k-\beta k^3$。因此

$$
\boxed{\beta=\frac12u_0a_{\mathrm e}^2.}
$$

英文材料中的结果漏了二项式展开给出的因子 $1/2$。

### 由密度对局部波速的修正确定 $\alpha$

在准中性极限，电子密度满足 $N_{\mathrm e}=zN$，其中 $N=N_0+\delta N$ 为离子数密度。由电子玻尔兹曼关系 $e\varphi=T_{\mathrm e}\ln(N/N_0)$，离子的加速度为 $-u_0^2\partial_x\ln N$。于是流体方程可写为

$$
(\partial_t+v\partial_x)\ln N+\partial_xv=0,\qquad
(\partial_t+v\partial_x)v+u_0^2\partial_x\ln N=0.
$$

第二式减去第一式乘 $u_0$，给出

$$
\bigl[\partial_t+(v-u_0)\partial_x\bigr]
\left[v-u_0\ln\frac{N}{N_0}\right]=0.
$$

对单独的右行波，左行特征量取均匀背景的值零，故 $v=u_0\ln(N/N_0)$。在连续性方程中用 $\partial_xv=(u_0/N)\partial_xN$，得到

$$
\partial_tN+(u_0+v)\partial_xN=0 .
$$

展开 $v=u_0\,\delta N/N_0+O(u_0\delta N^2/N_0^2)$，局部波速 $u_0+v$ 的一阶密度修正给出

$$
\boxed{\alpha=\frac{u_0}{N_0}.}
$$

因此密度较高的部分传播得更快。$\alpha\,\delta N$ 具有速度量纲，与式 (39.2) 中它对局部波速的作用一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The dispersion coefficient $\beta$ is found from (33.4) by expanding in terms of the small quantity $ka_{\mathrm{e}}$ :

$$
\beta = a _ {e} ^ {2} u _ {0},
$$

where $n_0 = (zT_d / M)^{1/2}$ .

In determining the non-linearity coefficient $\alpha$ , we may neglect the dispersion, i.e. consider the limiting case $k \to 0$ . In this limit, the plasma may always be regarded as quasi-neutral, and accordingly be described by the mechanical equations of an isothermal ideal gas (38.3), (38.7). Putting $N_{i} = N_{d} + \delta N$ , we can write these equations as far as the second-order terms in the small quantities $\delta N$ and $v$ . In these second-order terms, we can put $v = u_{0}\delta N / N_{b}$ as in the linear approximation for a wave propagating in the positive $x$ -direction ( $u_{0}$ being the speed of the waves in the linear approximation). The equations then become

$$
\frac {\partial \delta N}{\partial t} + N _ {n} \frac {\partial v}{\partial x} = - \frac {\partial}{\partial x} (v \delta N) = - \frac {2 u _ {n}}{N _ {n}} \delta N \frac {\partial \delta N}{\partial x},
$$

$$
\frac {\partial v}{\partial t} + \frac {u _ {0} ^ {2}}{N _ {0}} \frac {\partial \delta N}{\partial x} = \frac {u _ {0} ^ {2}}{N _ {0} ^ {2}} \delta n \frac {\partial \delta N}{\partial x} - v \frac {\partial v}{\partial x} = 0.
$$

Differentiating the first equation with respect to $l$ , the second with respect to $x$ , and eliminating $\partial^2 v / \partial t \partial x$ , we find

$$
\left(\frac {\partial}{\partial t} - u _ {0} \frac {\partial}{\partial x}\right) \left(\frac {\partial}{\partial t} + u _ {0} \frac {\partial}{\partial x}\right) \delta N = - \frac {2 u _ {0}}{N _ {0}} \frac {\partial}{\partial t} \left(\delta N \frac {\partial \delta N}{\partial x}\right).
$$

With the same accuracy, we replace the derivative $\partial/\partial t$ on the right, and in the difference $\partial/\partial t - u_0\partial/\partial x$ on the left, by $-u_0\partial/\partial x$ . Lastly, cancelling the differentiation $\partial/\partial x$ on both sides and comparing the result with (39.2), we have

$$
\alpha = m / N _ {0},
$$

---
