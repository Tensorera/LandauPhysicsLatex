## 题面

> [中文第 8 卷 · §83 · 第 1 题 · 原书 PDF 第 371 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s83-problems.tex) / [英文第 8 卷 · §83 · 第 1 题 · 原书 PDF 第 300 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch09-ex-s83-problems.tex)

在 $t=0$ 时，空间某一区域出现电磁扰动。此后没有外源维持这一扰动，它将随时间衰减。求决定衰减的衰减率。采用本节的均匀、各向同性介质模型，介电常数为 $\varepsilon(\omega)$，磁导率取 $1$。

## 解答

### 解题思路

把局域扰动按空间傅里叶分量分解，对每个实波矢分别追踪纵向场和横向场。晚时衰减取决于因果频率响应中最靠近实轴、且被初始扰动激发的奇点，因此要先从麦克斯韦方程确定两类场各自的响应分母。

### 空间傅里叶分解

取一个波矢为 $\mathbf k\ne0$ 的傅里叶分量，空间因子为 $e^{i\mathbf k\cdot\mathbf r}$，并以 $\mathbf k$ 的方向为纵向。外源撤去后，麦克斯韦旋度方程为

$$
-\frac{1}{c}\dot{\mathbf H}=i\mathbf k\times\mathbf E,
\qquad
\frac{1}{c}\dot{\mathbf D}=i\mathbf k\times\mathbf H.
$$

对第二式求时间导数并代入第一式，得到

$$
\frac{1}{c^2}\ddot{\mathbf D}
=\mathbf k\times(\mathbf k\times\mathbf E)
=-k^2\mathbf E_{\mathrm T},
$$

其中 $k=|\mathbf k|$，下标 $\mathrm T$ 表示横向分量。纵向的 $\ddot{\mathbf D}_{\mathrm L}=0$ 只限制其时间依赖。真正给出 $\mathbf D_{\mathrm L}=0$ 的是无自由电荷时的高斯定律 $i\mathbf k\cdot\mathbf D=0$。

### 纵向扰动

介质的极化具有时间记忆，所以即使 $t>0$ 时 $D_{\mathrm L}=0$，纵向电场仍可存在。设 $F(t)$ 是逆介电响应的因果核，即 $F(t)=0$ 当 $t<0$。用撤源前的历史表示撤源后的电场，有

$$
E_{\mathrm L}(t)
=\int_{-\infty}^{0} F(t-\tau)D_{\mathrm L}(\tau)\,\mathrm d\tau,
\qquad t>0.
$$

对采用 $e^{-i\omega t}$ 约定的单色场，因果卷积给出

$$
\frac{1}{\varepsilon(\omega)}
=\int_0^\infty F(s)e^{i\omega s}\,\mathrm ds.
$$

因此 $F(t)$ 由 $1/\varepsilon(\omega)$ 的逆变换给出，积分路径取因果边值。对 $t>0$，把路径向下半平面移动。每经过一个简单极点 $\omega_0$，留数便给出正比于 $e^{-i\omega_0t}$ 的项。若遇到分支切口，则沿切口两侧积分，最靠近实轴的分支点给出指数因子，并可附带随时间变化的幂律因子。这里应检查的是 $1/\varepsilon$ 的实际奇点，通常包括 $\varepsilon$ 的零点和使其倒数仍有分支的分支点。

### 横向扰动与衰减率

用撤去前的外加横向电流 $\mathbf J_{\mathrm T}$ 来表示扰动的制备过程。在高斯单位制中，安培方程多出电流项，消去 $\mathbf H$ 后得到

$$
\frac{1}{c^2}\ddot{\mathbf D}_{\mathrm T}
+k^2\mathbf E_{\mathrm T}
=-\frac{4\pi}{c^2}\dot{\mathbf J}_{\mathrm T}.
$$

代入 $\mathbf D_{\mathrm T}(\omega)=\varepsilon(\omega)\mathbf E_{\mathrm T}(\omega)$，可写成

$$
\bigl[\omega^2\varepsilon(\omega)-c^2k^2\bigr]
\mathbf E_{\mathrm T}(\omega)
=-4\pi i\omega\,\mathbf J_{\mathrm T}(\omega).
$$

所以横向电场的因果响应由 $1/[\omega^2\varepsilon(\omega)-c^2k^2]$ 的奇点决定。分母的零点给出横向本征频率，分支点则可给出连续谱的晚时贡献。若某奇点的贡献被激发历史抵消，就取下一个有非零贡献的奇点。

对给定实波矢及给定的纵向或横向分量，设主导奇点为 $\omega_0$。由 $|e^{-i\omega_0t}|=e^{t\,\operatorname{Im}\omega_0}$，场振幅的指数衰减率为

$$
\boxed{\Gamma=-\operatorname{Im}\omega_0.}
$$

若主导分支点位于实轴，$\Gamma=0$，场仍可能按幂律衰减。局域扰动是许多实波矢分量的叠加，整体随时间的变化还取决于初始波矢谱。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We expand the initial perturbation as a Fourier integral with respect to the coordinates and consider a component having a (real) wave vector k. The time dependence of this component is given, for sufficiently large t, by a factor $e^{-i\omega t}$ with a complex frequency $\omega$ , which is to be determined; the damping decrement is -im $\omega$ .

From the equations $-\dot{\mathbf{H}} / c = \operatorname {curl}\mathbf{E} = ik\times \mathbf{E},\quad \dot{\mathbf{D}} / c = \operatorname {curl}\mathbf{H} = ik\times \mathbf{H}$ we have, eliminating H,

$$
\mathbf {D} / c ^ {2} = \mathbf {k} \times (\mathbf {k} \times \mathbf {E}).\tag{1}
$$

We take the direction of $\mathbf{k}$ as the $x$ -axis. The longitudinal part of the perturbation therefore satisfies $D_{x} = 0$ , whence $D_{x} = 0$ .

The relation between $D_{x}$ and $E_{x}$ is given by an integral operator:

$$
E _ {x} (t) = \hat {\varepsilon} ^ {- 1} D _ {x} = \int_ {- \infty} ^ {t} F (t - \tau) D _ {x} (\tau) \mathrm{d} \tau .\tag{2}
$$

Since we have $D_{x}(t)=0$ for t>0 (there are no field sources when t>0), it follows that

$$
E _ {x} (t) = \int_ {- \infty} ^ {0} F (t - \tau) D _ {x} (\tau) \mathrm{d} \tau .\tag{3}
$$

Hence we see that, for large $t$ , the time dependence of $E_{x}$ is given essentially by that of the function $F(t)$ . For a monochromatic field, (3) gives

$$
\frac {1}{\varepsilon (\omega)} = \int_ {0} ^ {\infty} F (\tau) e ^ {i \omega \tau} \mathrm{d} \tau ,
$$

or, conversely,

$$
F (t) = \frac {1}{2 \pi} \int_ {- \infty} ^ {\infty} \frac {1}{\varepsilon (\omega)} e ^ {- u s t} d \omega .
$$

To estimate this integral for large $t$ , we displace the path of integration into the lower half-plane of $\omega$ , where the integrand decreases rapidly. The singularities of the function $1/\varepsilon(\omega)$ , i.e. the zeros and branch points of $\varepsilon(\omega)$ , must be excluded from the contour. The integral is then essentially proportional to $\varepsilon^{-\mathrm{i}\omega t}$ , where $\omega_0$ is the singularity nearest the real axis. This gives the solution for the longitudinal part of the perturbation.

For the transverse components, we have from (1) $\ddot{D}_{y,z}/c^{2}+k^{2}E_{y,z}=0$ . A similar analysis gives the result that the required “frequency” $\omega_{0}$ is in this case the zero or branch point of the function $\omega^{2}\varepsilon(\omega)-c^{2}k^{2}$ which best nearest the real axis.

---
