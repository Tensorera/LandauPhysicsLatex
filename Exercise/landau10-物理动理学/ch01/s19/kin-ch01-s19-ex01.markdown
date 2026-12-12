## 题面

> [中文第 10 卷 · §19 · 第 1 题 · 原书 PDF 第 90 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s19-problems.tex) / [英文第 10 卷 · §19 · 第 1 题 · 原书 PDF 第 92 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s19-problems.tex)

对处于平衡的均匀单原子气体，在忽略分子碰撞的情况下，求数密度涨落的时空关联函数及其傅里叶谱。

## 解答

### 解题思路

忽略碰撞后，一个分子在时间 $t$ 内的位移就是 $\boldsymbol v t$。先写出等时涨落中同一分子的贡献，再用自由飞行把这个贡献传到时刻 $t$，最后对平衡速度分布求平均。

### 自由飞行给出的时空关联

设 $\bar N$ 为平均数密度，$m$ 为分子质量，$T$ 为以能量为单位的温度。以 $\mathrm d^3p$ 为动量体积元，平衡分布为

$$
\bar f(\boldsymbol p)=\frac{\bar N}{(2\pi mT)^{3/2}}
e^{-p^2/(2mT)},
\qquad \boldsymbol v=\frac{\boldsymbol p}{m}.
$$

在经典稀薄气体近似下，不同分子的贡献在相减得到涨落关联时抵消。等时关联来自同一分子，因此要求两个相空间点的位置和动量分别重合。由于 $\delta f(t,\boldsymbol r,\boldsymbol p)=\delta f(0,\boldsymbol r-\boldsymbol v t,\boldsymbol p)$，有

$$
\left\langle\delta f(t,\boldsymbol r,\boldsymbol p_1)
\delta f(0,\boldsymbol 0,\boldsymbol p_2)\right\rangle
=
\bar f(\boldsymbol p_1)\,
\delta^{(3)}(\boldsymbol r-\boldsymbol v_1t)\,
\delta^{(3)}(\boldsymbol p_1-\boldsymbol p_2).
$$

对两个动量积分就得到密度关联 $C(t,\boldsymbol r)$。当 $t\ne0$ 时，位置的狄拉克函数选出 $\boldsymbol p=m\boldsymbol r/t$，并给出雅可比因子 $(m/|t|)^3$。因此

$$
\boxed{
C(t,\boldsymbol r)=
\left\langle\delta N(t,\boldsymbol r)\delta N(0,\boldsymbol 0)\right\rangle
=
\bar N\left(\frac{m}{2\pi T}\right)^{3/2}
\frac{1}{|t|^3}\exp\!\left[-\frac{mr^2}{2Tt^2}\right]
}.
$$

原解中的 $t^{-3}$ 对 $t>0$ 成立。若将关联函数定义在整个时间轴上，体积变换须取雅可比的绝对值。$t\to0$ 时，上式在分布意义下趋于 $\bar N\delta^{(3)}(\boldsymbol r)$，因为高斯的总积分为 $\bar N$，宽度则随 $|t|$ 缩至零。

### 密度关联的傅里叶谱

采用变换核 $e^{i(\omega t-\boldsymbol k\cdot\boldsymbol r)}$。对 $\boldsymbol r$ 的积分把 $\boldsymbol r$ 固定在 $\boldsymbol vt$，再对 $t$ 积分得到 $2\pi\delta(\omega-\boldsymbol k\cdot\boldsymbol v)$。令 $k=|\boldsymbol k|>0$，把速度分为沿 $\boldsymbol k$ 的分量 $v_\parallel$ 和两个横向分量。横向高斯积分归一化为 $1$，故

$$
\begin{aligned}
S_{NN}(\omega,\boldsymbol k)
&=2\pi\bar N\int_{-\infty}^{\infty}
\sqrt{\frac{m}{2\pi T}}\,
e^{-mv_\parallel^2/(2T)}
\delta(\omega-kv_\parallel)\,\mathrm dv_\parallel\\
&=\boxed{\frac{\bar N}{k}\sqrt{\frac{2\pi m}{T}}
\exp\!\left[-\frac{m\omega^2}{2Tk^2}\right]}.
\end{aligned}
$$

傅里叶谱取样的是纵向速度等于相速度 $\omega/k$ 的分子。$k\to0$ 时，该谱在分布意义下趋于 $2\pi\bar N\delta(\omega)$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For a monatomic gas, the quantities $\Gamma$ are the three components of the momentum $p$ . The solution of (19.10) for $\hat{I}_1 = 0$ is

$$
(\delta f (t, \mathbf {r}, \mathbf {p} _ {1}) \delta f (0, 0, \mathbf {p} _ {2})) = \tilde {f} (\mathbf {p} _ {1}) \delta (\mathbf {r} - \mathbf {v} _ {1} t) \delta (\mathbf {p} _ {1} - \mathbf {p} _ {2}).
$$

and its Fourier component is

$$
(\delta f _ {1} \delta f _ {2}) _ {\omega_ {k}} = 2 \pi \tilde {f} (\mathbf {p} _ {1}) \delta (\mathbf {p} _ {1} - \mathbf {p} _ {2}) \delta (\omega - \mathbf {k}, \mathbf {v} _ {1}).
$$

Integration of these expressions with the Maxwellian function $\tilde{f}$ gives as the density correlation function

$$
(\delta N (t, \mathbf {r}) \delta N (0, 0)) = \tilde {N} (m / 2 \pi T) ^ {3 / 2} t ^ {- 3} \exp (- m r ^ {2} / 2 T t ^ {2}).\tag{1}
$$

$$
(\delta N ^ {2}) _ {\omega k} = (\bar {N} / k) (2 \pi m / T) ^ {1 / 2} \exp (- m \omega^ {2} / 2 T k ^ {2}).\tag{2}
$$

---
