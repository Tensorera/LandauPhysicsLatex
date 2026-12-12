## 题面

> [中文第 4 卷 · §60 · 第 5 题 · 原书 PDF 第 252 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex) / [英文第 4 卷 · §60 · 第 5 题 · 原书 PDF 第 249 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch06-ex-s60-problems.tex)

计算氘核对 $\gamma$ 射线的弹性散射截面（H. A. 贝特、R. E. 佩尔斯，1935）。

## 解答

### 解题思路

光场既能加速带电的氘核整体，也能通过电偶极作用虚激发质子与中子的相对运动。两种贡献要先在振幅层面相加，再取模平方。光子能量超过离解阈值时，连续谱中有实的跃迁通道，积分的因果处方会给出振幅的虚部。

### 内部电偶极响应与质心响应

采用非相对论电偶极近似和零程束缚模型，取质子、中子质量均为 $M$，氘核束缚能为 $I$。内部计算先取 $\hbar=1$，保留 $c$，电荷采用高斯单位制。以 $\mathbf r$ 表示质子相对中子的位置，$r=|\mathbf r|$，模型的束缚态和用于电偶极跃迁的连续态为

$$
\psi_0(\mathbf r)=\sqrt{\frac{\kappa}{2\pi}}\frac{e^{-\kappa r}}{r},
\qquad
\psi_{\mathbf p}(\mathbf r)=e^{i\mathbf p\cdot\mathbf r},
\qquad
\kappa^2=MI.
$$

连续态按 $\mathrm d^3p/(2\pi)^3$ 积分。从束缚态到连续态的跃迁频率是 $\omega_{\mathbf p0}=(p^2+\kappa^2)/M$。质子相对于质心的位置为 $\mathbf r/2$，故内部偶极矩算符为 $\mathbf d=e\mathbf r/2$。由相对运动哈密顿量的对易式 $[H,\mathbf r]=-2i\mathbf p/M$，以及 $e^{-\kappa r}/r$ 的傅里叶变换 $4\pi/(p^2+\kappa^2)$，得到

$$
\mathbf d_{\mathbf p0}
=-\frac{ie}{M\omega_{\mathbf p0}}\langle\mathbf p|\hat{\mathbf p}|0\rangle
=-\frac{4\pi i e}{M\omega_{\mathbf p0}}
\sqrt{\frac{\kappa}{2\pi}}\frac{\mathbf p}{p^2+\kappa^2}.
$$

对连续态方向积分时，$p_i p_j$ 可用 $p^2\delta_{ij}/3$ 代替。将吸收在先与发射在先的两个能量分母相加，得到内部标量极化率

$$
\alpha_{\mathrm{int}}(\omega)
=\frac23\int
\frac{\omega_{\mathbf p0}\,|\mathbf d_{\mathbf p0}|^2}
{\omega_{\mathbf p0}^2-(\omega+i0)^2}
\frac{\mathrm d^3p}{(2\pi)^3}.
$$

质心运动满足 $2M\ddot{\mathbf R}=e\mathbf E$。对于按 $e^{-i\omega t}$ 变化的光场，质心位移产生的偶极矩为 $e\mathbf R=-e^2\mathbf E/(2M\omega^2)$。因而散射所用的标量极化率为

$$
\alpha(\omega)=\alpha_{\mathrm{int}}(\omega)-\frac{e^2}{2M\omega^2}.
$$

### 计算阈值以下的振幅

先取 $0<\gamma<1$，其中 $\gamma=\omega/I$。将矩阵元平方 $|\mathbf d_{\mathbf p0}|^2=8\pi e^2\kappa p^2/(p^2+\kappa^2)^4$ 代入，以 $z=p/\kappa$ 为积分变量，得到

$$
\alpha_{\mathrm{int}}=\frac{8e^2 M}{3\pi\kappa^4}J,
\qquad
J=\int_0^\infty
\frac{z^4\,\mathrm dz}{(1+z^2)^3\bigl[(1+z^2)^2-\gamma^2\bigr]}.
$$

这个径向积分等于全实轴积分的一半。英文材料在首次定义 $J$ 时少了 $1/2$，其后给出的 $J$ 值和截面均对应这里的径向归一化。

令 $x=1+z^2$。作部分分式分解，

$$
\frac{1}{x^3(x^2-\gamma^2)}
=\frac{1}{\gamma^4}
\left(\frac{1}{2(x+\gamma)}+\frac{1}{2(x-\gamma)}-\frac1x\right)
-\frac{1}{\gamma^2 x^3}.
$$

括号内各项乘上 $z^4$ 后须合在一起积分。由 $z^4/(z^2+a)=z^2-a+a^2/(z^2+a)$ 可见，前两项的平均恰好消去第三项的多项式部分。再用

$$
\int_0^\infty\frac{\mathrm dz}{z^2+a}=\frac{\pi}{2\sqrt a},
\qquad
\int_0^\infty\frac{z^4\,\mathrm dz}{(1+z^2)^3}=\frac{3\pi}{16},
$$

得到

$$
J=\frac{\pi}{2}
\left[
\frac{(1+\gamma)^{3/2}+(1-\gamma)^{3/2}-2}{2\gamma^4}
-\frac{3}{8\gamma^2}
\right].
$$

令 $k=\omega/c$。把散射振幅写为 $f=(e^2/Mc^2)F(\gamma)\,\mathbf e'^{*}\cdot\mathbf e$，其中 $\mathbf e$ 和 $\mathbf e'$ 分别是入射、出射偏振单位矢量。由 $f=k^2\alpha\,\mathbf e'^{*}\cdot\mathbf e$，无量纲因子为

$$
F(\gamma)=-\frac12+\frac{8\gamma^2}{3\pi}J.
$$

恢复 $\hbar$ 后，$\gamma=\hbar\omega/I$。代入积分结果即得

$$
F(\gamma)
=-1-\frac{4}{3\gamma^2}
+\frac{2}{3\gamma^2}\bigl[(1+\gamma)^{3/2}+(1-\gamma)^{3/2}\bigr],
\qquad 0<\gamma<1.
$$

### 阈值以上的延拓与弹性截面

积分中的 $\omega+i0$ 使根式中的 $1-\gamma$ 从负实轴下侧取值。对于 $\gamma>1$，$(1-\gamma-i0)^{3/2}=i(\gamma-1)^{3/2}$，所以

$$
F(\gamma)
=-1-\frac{4}{3\gamma^2}
+\frac{2}{3\gamma^2}(\gamma+1)^{3/2}
+i\frac{2}{3\gamma^2}(\gamma-1)^{3/2},
\qquad \gamma>1.
$$

两式在 $\gamma=1$ 连续。对出射偏振求和并对入射偏振取平均，$\bigl|\mathbf e'^{*}\cdot\mathbf e\bigr|^2$ 给出 $(1+\cos^2\theta)/2$，其中 $\theta$ 为散射角。因此

$$
\boxed{
\sigma_{\mathrm{el}}=\frac{8\pi}{3}
\left(\frac{e^2}{Mc^2}\right)^2|F(\gamma)|^2,
\qquad
\frac{\mathrm d\sigma_{\mathrm{el}}}{\mathrm d\Omega}
=\sigma_{\mathrm{el}}\,\frac{3}{16\pi}(1+\cos^2\theta).
}
$$

在低频极限，$F=-1/2+\gamma^2/32+O(\gamma^4)$，截面趋于质量为 $2M$、电荷为 $e$ 的粒子的汤姆孙截面。在模型适用范围内取 $\gamma\gg1$，则 $F\to-1$，截面趋于自由质子的非相对论汤姆孙截面。

### 用光学定理检验虚部

对相同偏振的前向散射，$\mathbf e'^{*}\cdot\mathbf e=1$，故

$$
\operatorname{Im}f(0)=
\frac{2e^2}{3Mc^2}\frac{(\gamma-1)^{3/2}}{\gamma^2},
\qquad \gamma>1.
$$

这个正号也可直接从连续谱积分看出。仍取 $\hbar=1$，记 $\mathcal D(\omega)=\int|\mathbf d_{\mathbf p0}|^2\delta(\omega_{\mathbf p0}-\omega)\,\mathrm d^3p/(2\pi)^3$。因果分母给出 $\operatorname{Im}\alpha=(\pi/3)\mathcal D$。在高斯单位制下，体积 $V$ 中的单光子电场矩阵元平方为 $2\pi\omega/V$，光子通量为 $c/V$。费米黄金律和偶极方向平均于是给出 $\sigma_{\mathrm{dis}}=4\pi^2\omega\mathcal D/(3c)$。因此

$$
\operatorname{Im}f(0)=k^2\operatorname{Im}\alpha
=\frac{k}{4\pi}\sigma_{\mathrm{dis}},
\qquad k=\frac{\omega}{c}.
$$

含显式 $c$ 的光学定理使用波数 $k$，材料中的 $\omega\sigma_t/(4\pi)$ 对应 $c=1$ 的写法。离解截面为 $e^2$ 阶，弹性截面为 $e^4$ 阶，所以在所算振幅的阶次上，阈值以上的光学定理只需计入离解。阈值以下没有实的离解末态，前向振幅在这一阶为实数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The wave functions of the deuteron ground state and of its continuous-spectrum states (the dissociated deuteron) are

$$
\psi_ {0} = \sqrt {\frac {\kappa}{2 \pi}} \frac {e ^ {- \kappa r}}{r}, \quad \psi_ {\mathrm{p}} = e ^ {i \mathbf {p} \cdot \mathbf {r}}, \quad \kappa = \sqrt {(M I)};
$$

see (58.2), (58.3). The matrix element of the dipole moment is $\mathbf{d}_{\mathrm{p0}} = -ie\mathbf{p}_{\mathrm{p0}} / M\omega_{\mathrm{p0}}$ and has been calculated

in §58:

$$
\mathbf {d} _ {\mathrm{p0}} = - \frac {4 \pi i e}{M \omega_ {\mathrm{p0}}} \sqrt {\frac {\kappa}{2 \pi}} \frac {\mathbf {p}}{\kappa^ {2} + \mathbf {p} ^ {2}},
$$

with the frequencies $\omega_{\mathbf{p0}} = (\mathbf{p}^2 +\kappa^2) / M.$

The polarizability tensor is

$$
\alpha_ {i k} = \left\{\frac {2}{3} \int \frac {\omega_ {\mathrm{p0}}}{\omega_ {\mathrm{p0}} ^ {2} - \omega^ {2}} \left| \mathbf {d} _ {0 \mathrm{p}} \right| ^ {2} \frac {d ^ {3} p}{(2 \pi) ^ {3}} - \frac {e ^ {2}}{2 M \omega^ {2}} \right\} \delta_ {i k}.
$$

The first term is due to the virtual excitation of the internal degrees of freedom of the deuteron, and is written in the form (60.11). The second term is due to the action of the wave field on the translational motion of the deuteron as a whole. Since this motion is quasi-classical, the corresponding part of the scattering tensor is given by (59.14), with m replaced by the deuteron mass 2M.

The calculation of $\alpha_{ik}$ depends on that of the integral

$$
J = \int_ {- \infty} ^ {\infty} \frac {z ^ {4} d z}{(z ^ {2} + 1) ^ {3} [ (z ^ {2} + 1) ^ {2} - \gamma^ {2} ]}, \quad z = p / \kappa , \quad \gamma = M \omega / \kappa^ {2} = \omega / I.
$$

We have

$$
J = \frac {1}{8} \left[ \frac {d}{d \lambda} \left(\frac {1}{\lambda} \frac {d J _ {0}}{d \lambda}\right) \right] _ {\lambda = 1},
$$

where

$$
J _ {0} = \frac {1}{2} \int_ {- \infty} ^ {\infty} \frac {z ^ {4} d z}{(z ^ {2} + \lambda^ {2}) [ (z ^ {2} + 1) ^ {2} - \gamma^ {2} ]}.
$$

When $\gamma < 1$ , the integrand has poles at the points $i\lambda$ , $i\sqrt{(1+\gamma)}$ , $i\sqrt{(1-\gamma)}$ in the upper half-plane of the complex variable z; the integral $J_{0}$ can be calculated from the residues at these poles. The result is

$$
J = \frac {1}{2} \pi \left\{\frac {(1 + \gamma) ^ {3 / 2}}{2 \gamma^ {4}} + \frac {(1 - \gamma) ^ {3 / 2}}{2 \gamma^ {4}} - \left(\frac {3}{8 \gamma^ {2}} + \frac {1}{\gamma^ {4}}\right) \right\}.
$$

The total scattering cross-section is expressed in terms of $\alpha_{ik}$ by (60.8), and is (in ordinary units)

$$
\sigma = \frac {8 \pi}{3} \left(\frac {e ^ {2}}{M c ^ {2}}\right) ^ {2} \left| - 1 - \frac {4}{3 \gamma^ {2}} + \frac {2}{3 \gamma^ {2}} [ (1 + \gamma) ^ {3 / 2} + (1 - \gamma) ^ {3 / 2} ] \right| ^ {2} \quad \text { for } \gamma = \hbar \omega / I <   1.
$$

For $\gamma > 1$ the scattering amplitude (above the deuteron dissociation threshold) is found from that for $\gamma < 1$ by analytical continuation; it has an imaginary part, which must be positive (in accordance with the avoidance rule in (59.17)):

$$
\sigma = \frac {8 \pi}{3} \left(\frac {e ^ {2}}{M c ^ {2}}\right) ^ {2} \left| - 1 - \frac {4}{3 \gamma^ {2}} + \frac {2}{3 \gamma^ {2}} (\gamma + 1) ^ {3 / 2} + i \frac {2}{3 \gamma^ {2}} (\gamma - 1) ^ {3 / 2} \right| ^ {2} \quad \text { for } \gamma > 1.
$$

When $\gamma \gg 1$ we have $\sigma = (8\pi /3)(e^2 /Mc^2)^2$ , which agrees, as it should, with (non-relativistic) scattering by a free proton.

The angular distribution of radiation is

$$
d \sigma = \sigma \cdot \frac {3}{4} (1 + \cos^ {2} \theta) d o / 4 \pi ,
$$

where $\theta$ is the scattering angle. If the scattering amplitude is defined by (59.24), we have

$$
\operatorname{im} f (0) = \frac {2 e ^ {2}}{3 M c ^ {2}} \frac {(\gamma - 1) ^ {3 / 2}}{\gamma^ {2}} \quad \text { for } \gamma > 1.
$$

According to the optical theorem (59.26), this quantity must equal $\omega\sigma_{t}/4\pi$ , where $\sigma_{t}$ is the total cross-section for photodissociation (58.4). The elastic scattering cross-section is of a higher order $(\sim e^{4})$ than the dissociation cross-section $(\sim e^{2}; \text{see (58.4)})$ , and therefore $\sigma_{t}$ is equal to the dissociation cross-section. For the same reason, in the approximation considered, the scattering amplitude was found to be real for $\gamma < 1$ (i.e. below the dissociation threshold).

---
