## 题面

> [中文第 4 卷 · §59 · 第 1 题 · 原书 PDF 第 247 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s59-problems.tex) / [英文第 4 卷 · §59 · 第 1 题 · 原书 PDF 第 244 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s59-problems.tex)

求非相对论电子被近似单色的驻光波弹性散射的单位时间概率（П. Л. Капица、P. A. M. Dirac，1933）。

## 解答

### 解题思路

把驻波分解为两束反向传播、偏振相同的光。电子从一束吸收光子，再向另一束受激发射，因而可用汤姆孙微分截面乘以入射光子通量和末模占据数来计算速率。

### 动量转移与弹性条件

令两束光的波矢为 $\pm\mathbf k$，其中 $\mathbf k=(\omega/c)\mathbf n$，光子动量为 $\pm\hbar\mathbf k$。吸收 $+\mathbf k$ 模的光子并向 $-\mathbf k$ 模受激发射，使电子动量由 $\mathbf p$ 变为 $\mathbf p+2\hbar\mathbf k$。同频光子之间的交换不改变电子能量，故

$$
|\mathbf p+2\hbar\mathbf k|^2=|\mathbf p|^2,
\qquad
\mathbf p\cdot\mathbf n=-\frac{\hbar\omega}{c}.
$$

若散射前后电子动量的夹角为 $\theta$，则等长动量矢量之差的模为 $2p\sin(\theta/2)$，从而

$$
p\sin\frac{\theta}{2}=\frac{\hbar\omega}{c}.
$$

反向交换对应相反的纵向动量条件。以下计算给定入射动量所满足的那个弹性衍射通道。

### 汤姆孙截面与受激发射速率

在汤姆孙极限 $\hbar\omega\ll mc^2$ 下，用高斯单位写电子经典半径 $r_e=e^2/(mc^2)$。入射模和出射模的偏振相同，所以

$$
d\sigma_{\rm T}=r_e^2|\mathbf e'^*\cdot\mathbf e|^2d\Omega'=r_e^2d\Omega'.
$$

设 $U_\omega\,d\omega$ 是驻波两束光合计的谱能量密度，每束各占一半，因而入射光子通量为

$$
d\Phi_+=\frac{cU_\omega}{2\hbar\omega}\,d\omega.
$$

对给定偏振，单位体积在 $d\omega\,d\Omega'$ 内的光子模式数为 $\omega^2 d\omega\,d\Omega'/[(2\pi)^3c^3]$。乘以单光子能量 $\hbar\omega$ 和每模平均占据数 $N_-(\omega,\Omega')$，再对方向积分，就等于出射方向那束光的谱能量密度 $U_\omega/2$。因此

$$
\int N_-(\omega,\Omega')\,d\Omega'
=\frac{(2\pi)^3c^3}{\hbar\omega^3}\frac{U_\omega}{2}.
$$

受激部分的末模因子为 $N_-$。在窄谱和近弹性近似下，两束光的频谱在同一频率处相乘。于是

$$
dw=r_e^2\,d\Phi_+\int N_-\,d\Omega'
=\frac{2\pi^3e^4}{m^2\hbar^2}
\frac{U_\omega^2}{\omega^4}\,d\omega .
$$

设中心角频率为 $\omega_0$，带宽 $\Delta\omega\ll\omega_0$。对满足中心频率弹性条件的入射电子，积分中的 $\omega^{-4}$ 可取在中心频率处的值，

$$
\boxed{
w\simeq \frac{2\pi^3e^4}{m^2\hbar^2\omega_0^4}
\int U_\omega^2\,d\omega.
}
$$

若总能量密度 $U=\int U_\omega\,d\omega$ 固定，谱形可写作 $U_\omega=(U/\Delta\omega)F((\omega-\omega_0)/\Delta\omega)$，其中 $\int F(x)\,dx=1$。于是 $\int U_\omega^2d\omega=(U^2/\Delta\omega)\int F(x)^2dx$，即固定谱形时速率与带宽成反比。严格单色且相干的极限应按有限作用时间计算共振衍射概率，有限谱宽的恒定速率公式在该极限下失效。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The standing wave may be regarded as a combination of photons with momenta k and -k (and equal polarizations). The scattering of the electron may be regarded as the absorption of a photon k and induced emission of a photon -k, so that the electron momentum p is changed by $2\hbar k$ and rotated (without change of magnitude) through an angle $\theta$ such that $|p|\sin\frac{1}{2}\theta=\hbar\omega/c$ . The probability of this process can be obtained from the Thomson scattering cross-section (59.15),

$$
\begin{array}{r l} d \sigma & = r _ {e} ^ {2} | \mathbf {e} ^ {\prime *} \cdot \mathbf {e} | ^ {2} d o ^ {\prime} \\ & = r _ {e} ^ {2} d o ^ {\prime}, \end{array}
$$

by multiplying by the flux density of photons with momentum $\mathbf{k}$ and the number of photons with momentum $-\mathbf{k}$ .

The flux density of photons having frequencies in the range $d\omega$ is $cU_{\omega}d\omega/2\hbar\omega$ , where $U_{\omega}d\omega$ is the energy density in the standing wave in the spectrum interval $d\omega$ ; the factor $\frac{1}{2}$ appears because the energy of the wave is equally divided between the photons moving in opposite directions. The momenta k of all the photons forming the standing wave are parallel to a certain direction n (the “direction” of the standing wave). In other words, the energy density as a function of the frequency and direction of the photons $n'$ is $U_{\omega n'} = U_{\omega}\delta^{(2)}(\mathbf{n}' - \mathbf{n})$ . Accordingly, the number of -k photons is

$$
\int N _ {- \mathbf {k}} d o ^ {\prime} = \frac {8 \pi^ {3} c ^ {3}}{\hbar \omega^ {3}} \cdot \frac {U _ {\omega}}{2};
$$

cf. (44.8). The electron scattering probability per unit time is then found to be

$$
w = \frac {2 \pi^ {3} e ^ {4}}{m ^ {2} \hbar^ {2} \omega^ {4}} \int U _ {\omega} ^ {2} d \omega .
$$

The factor $\omega^{-4}$ is taken outside the integral, since the non-monochromaticity $\Delta \omega$ is assumed small. The value of the integral is inversely proportional to $\Delta \omega$ (for a given total intensity).

---
