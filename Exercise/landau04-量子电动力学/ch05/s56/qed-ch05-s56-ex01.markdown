## 题面

> [中文第 4 卷 · §56 · 第 1 题 · 原书 PDF 第 229 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s56-problems.tex) / [英文第 4 卷 · §56 · 第 1 题 · 原书 PDF 第 225 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch05-ex-s56-problems.tex)

直接用非相对论玻恩近似推导式 (56.14)，即类氢离子基态在高于电离阈值、而逸出电子仍属非相对论的条件下的光电离总截面。设核电荷为 $Ze$，忽略原子核反冲。

## 解答

### 解题思路

用平面波近似连续态，在速度形式的矩阵元中让动量算符作用于平面波。这样只需求出 $1s$ 波函数的傅里叶变换，再对电子出射方向积分。

### 速度矩阵元

先取 $\hbar=c=1$ 及 $e^2=\alpha$。设 $\lambda=mZ\alpha$、$I=\lambda^2/(2m)$，则初态波函数和末态动量满足

$$
\psi_{1s}(\mathbf r)=\frac{\lambda^{3/2}}{\sqrt{\pi}}e^{-\lambda r},
\qquad
\frac{p^2}{2m}=\omega-I.
$$

其中 $\omega$ 是光子能量。采用波函数 $e^{i\mathbf p\cdot\mathbf r}$ 表示出射电子，把态密度留在截面公式中。在电偶极近似下，对束缚态上的动量算符分部积分，得到

$$
\mathbf v_{fi}
=\frac{1}{m}\int e^{-i\mathbf p\cdot\mathbf r}(-i\nabla)\psi_{1s}(\mathbf r)\,d^3r
=\frac{\mathbf p}{m}\frac{\lambda^{3/2}}{\sqrt{\pi}}
\int e^{-i\mathbf p\cdot\mathbf r}e^{-\lambda r}\,d^3r.
$$

选 $\mathbf p$ 为极轴，角积分给出 $4\pi\sin(pr)/(pr)$，于是

$$
\int e^{-i\mathbf p\cdot\mathbf r}e^{-\lambda r}\,d^3r
=\frac{4\pi}{p}\int_0^\infty r e^{-\lambda r}\sin(pr)\,dr
=\frac{8\pi\lambda}{(p^2+\lambda^2)^2}.
$$

在 $\lambda\ll p\ll m$ 的范围内，令 $\widehat{\mathbf p}=\mathbf p/p$，则

$$
\mathbf v_{fi}\simeq
\frac{8\sqrt{\pi}\,m^{3/2}(Z\alpha)^{5/2}}{p^3}\,\widehat{\mathbf p}.
$$

这里用到 $I\ll\omega$，因而库仑连续态的参数 $\lambda/p$ 很小。光子动量与出射电子动量之比约为 $p/(2m)$，在求这一高动量矩阵元时可取光子动量为零。

### 角积分及总截面

设入射光子的单位偏振矢量为 $\mathbf e$。用上述平面波归一化，速度形式的光电离微分截面为

$$
d\sigma_{\rm ph}=\frac{\alpha m p}{2\pi\omega}
|\mathbf e\cdot\mathbf v_{fi}|^2\,d\Omega_{\mathbf p}.
$$

该系数来自单光子耦合的平方 $2\pi\alpha/(\omega V)$、费米黄金律的因子 $2\pi$，以及能量积分后的电子态密度 $mp\,d\Omega_{\mathbf p}/(2\pi)^3$。除以单光子通量 $1/V$ 即得上式。利用 $\int|\mathbf e\cdot\widehat{\mathbf p}|^2\,d\Omega_{\mathbf p}=4\pi/3$，有

$$
\sigma_{\rm ph}
\simeq \frac{2^7\pi}{3}
\frac{\alpha m^4(Z\alpha)^5}{\omega p^5}
\simeq \frac{2^8\pi}{3}\frac{\alpha}{m^2}(Z\alpha)^5
\left(\frac{m}{p}\right)^7,
$$

最后一步用了 $p^2/(2m)\simeq\omega$。恢复单位，令 $a_0=\hbar/(mc\alpha)$、$I_0=mc^2\alpha^2/2$，则式 (56.14) 为

$$
\boxed{
\sigma_{\rm ph}
\simeq \frac{2^8\pi}{3}Z^5\alpha a_0^2
\left(\frac{I_0}{\hbar\omega}\right)^{7/2},
\qquad
Z^2 I_0\ll\hbar\omega\ll mc^2 .
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the Born approximation, $\psi'$ in (56.5) is simply the plane wave $\psi' = e^{ip \cdot r}$ , and $\psi$ is again the function (56.6). Then

$$
\begin{array}{r l} \mathbf {v} _ {f t} = \mathbf {v} _ {i f} & = \frac {1}{m} \int \psi \hat {\mathbf {p}} \psi^ {\prime} d ^ {3} x \\ & = \frac {\mathbf {p}}{m} \frac {(Z e ^ {2} m) ^ {3 / 2}}{\sqrt {\pi}} (e ^ {- Z e ^ {2} m r}) _ {\mathfrak {p}}. \end{array}
$$

The Fourier component is given by (57.6b), and so

$$
\mathbf {v} _ {f i} = 8 \sqrt {\pi p ^ {- 3}} m ^ {3 / 2} (Z e ^ {2}) ^ {5 / 2} \mathbf {n}.
$$

Substitution in (56.5) and integration over $d_{o}$ leads to (56.14) (here, with sufficient accuracy, $p^{2}/2m \approx \omega$ ).

---
