## 题面

> [中文第 4 卷 · §99 · 第 1 题 · 原书 PDF 第 450 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex) / [英文第 4 卷 · §99 · 第 1 题 · 原书 PDF 第 456 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s99-problems.tex)

由光子与电子的散射截面，求一个快电子与原子核碰撞时的轫致辐射截面。取 $\hbar=c=1$，将原子核视为重的库仑源。

## 解答

### 解题思路

在入射电子的静止系中，把运动原子核的电磁场看成等效光子束，对每个光子应用康普顿散射公式。再把散射光子能量变换到核静止系，固定观测能量，对等效光子谱积分。

### 等效光子谱与康普顿截面

设 $K$ 为核静止系，电子的初、末能量为 $\varepsilon,\varepsilon'$，辐射光子能量为 $\omega'=\varepsilon-\varepsilon'$。设 $K_1$ 为入射电子静止系，$\omega_1,\omega_1'$ 分别为该系中入射等效光子和出射光子的能量。记 $m$ 为电子质量，$Z$ 为核电荷数，$r_e=\alpha/m$。质量很大的核所对应的康普顿散射截面按质量的平方反比减小，因此这里计算等效光子被电子散射的贡献。

在 Born 阶，以对数精度，电荷为 $Ze$ 的源在 $K_1$ 中提供的等效光子数谱为

$$
n(\omega_1)\,\mathrm d\omega_1
=\frac{2Z^2\alpha}{\pi}\ln\frac{\varepsilon}{\omega_1}
\frac{\mathrm d\omega_1}{\omega_1},
\qquad \omega_1\ll\varepsilon.
$$

对数来自横向动量区间 $\omega_1/\gamma\lesssim q_\perp\lesssim m$，其中 $\gamma=\varepsilon/m$，谱密度在此区间内正比于 $\mathrm dq_\perp/q_\perp$。等效光子谱由场幅的平方给出，所以正比于 $Z^2$。

设 $\theta_1$ 为 $K_1$ 中的光子散射角，记 $A=1-\cos\theta_1$。康普顿关系和对方位角积分后的截面为

$$
A=m\left(\frac1{\omega_1'}-\frac1{\omega_1}\right),
\qquad
\mathrm d\sigma_{\mathrm{sc}}
=\pi r_e^2\frac{m\,|\mathrm d\omega_1'|}{\omega_1^2}
\left(\frac{\omega_1}{\omega_1'}+\frac{\omega_1'}{\omega_1}
+A^2-2A\right).
$$

这里 $A^2-2A=-\sin^2\theta_1$。截面在给定 $\omega_1$ 时换用 $\omega'$ 作微分变量，然后才能在固定 $\omega'$ 下与等效光子谱卷积。

### 变换光子能量与积分限

取电子在 $K$ 中的速度为 $v$。等效入射光子在 $K_1$ 中沿电子在 $K$ 中运动的反方向，因此

$$
\omega'=\gamma\omega_1'(1-v\cos\theta_1)
=\gamma(1-v)\omega_1'
+\gamma vm\left(1-\frac{\omega_1'}{\omega_1}\right).
$$

在控制积分的区域内取极端相对论领先项，得 $\omega_1'\simeq\omega_1\varepsilon'/\varepsilon$。于是在固定 $\omega_1$ 时，$|\mathrm d\omega_1'|=(\omega_1/\varepsilon)\mathrm d\omega'$，且

$$
A\simeq\frac{m\omega'}{\varepsilon'\omega_1}.
$$

下限对应背向康普顿散射 $\theta_1=\pi$，即 $A=2$，给出 $\omega_{1,\min}\simeq m\omega'/(2\varepsilon')$。上限对应正向散射 $\theta_1=0$，此时 $\omega_1'=\omega_1$，须保留多普勒公式中的 $1-v$，得到 $\omega_{1,\max}=\omega'/[\gamma(1-v)]\simeq2\varepsilon\omega'/m$。这也确定了两端所对应的散射方向。

### 对等效光子能量积分

令 $a=m\omega'/(2\varepsilon')$、$S=\varepsilon/\varepsilon'+\varepsilon'/\varepsilon$。将变换后的康普顿截面乘以等效光子谱，得到

$$
\mathrm d\sigma_{\mathrm{br}}
\simeq
2Z^2\alpha r_e^2\frac{m\,\mathrm d\omega'}{\varepsilon}
\int_a^{\omega_{1,\max}}
\frac{\mathrm d\omega_1}{\omega_1^2}
\left[S-4\frac a{\omega_1}+4\left(\frac a{\omega_1}\right)^2\right]
\ln\frac{\varepsilon}{\omega_1}.
$$

积分权重随 $\omega_1$ 至少按 $\omega_1^{-2}$ 衰减。取 $u=a/\omega_1$，对数分成 $\ln(\varepsilon/a)+\ln u$。$\ln u$ 的积分有限，只保留乘大对数的项时，可以把剩余的权重积分延伸到 $u=0$。该积分为

$$
\int_0^1(S-4u+4u^2)\,\mathrm du=S-\frac23.
$$

于是以对数精度有

$$
\boxed{
\mathrm d\sigma_{\mathrm{br}}
=4Z^2\alpha r_e^2\frac{\mathrm d\omega'}{\omega'}
\frac{\varepsilon'}{\varepsilon}
\left(\frac{\varepsilon}{\varepsilon'}+\frac{\varepsilon'}{\varepsilon}
-\frac23\right)
\ln\frac{\varepsilon\varepsilon'}{m\omega'}.
}
$$

此处将 $\ln(\varepsilon/a)$ 中的常数 $\ln2$ 略去。中英文所给末式均写成 $Z$，而卷积中核电荷只通过正比于 $Z^2$ 的等效光子谱进入，单核截面应含 $Z^2$。近似要求 $\varepsilon\gg m$ 和 $\omega_{1,\min}\ll\varepsilon$，即 $\omega'\ll\varepsilon\varepsilon'/m$，并以相应的对数为大对数。软光子极限 $\varepsilon'\simeq\varepsilon$ 给出第 98 节第 1 题的对数谱及其系数。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In the frame of reference $K_{1}$ in which the electron is at rest before the collision, the process may be regarded as the scattering by the electron of the equivalent photons of the field of the nucleus. $^{\dagger}$ According to (86.10) the cross-section for scattering of a photon by an electron in the frame $K_{1}$ is

$$
d \sigma_ {\mathrm{sc}} (\omega_ {1}, \omega_ {1} ^ {\prime}) = \pi r _ {e} ^ {2} \frac {m d \omega_ {1} ^ {\prime}}{\omega_ {1} ^ {2}} \left[ \frac {\omega_ {1}}{\omega_ {1} ^ {\prime}} + \frac {\omega_ {1} ^ {\prime}}{\omega_ {1}} + \left(\frac {m}{\omega_ {1} ^ {\prime}} - \frac {m}{\omega_ {1}}\right) ^ {2} - 2 m \left(\frac {1}{\omega_ {1} ^ {\prime}} - \frac {1}{\omega_ {1}}\right) \right],\tag{1}
$$

where $\omega_{1}$ and $\omega_{1}^{\prime}$ are the initial and final energies of the photon in this frame. The bremsstrahlung cross-section in the frame $K_{1}$ is

$$
d \sigma_ {\mathrm{br}} (\omega_ {1} ^ {\prime}) = \int d \omega_ {1} \cdot n (\omega_ {1}) d \sigma_ {\mathrm{sc}} (\omega_ {1}, \omega_ {1} ^ {\prime}),\tag{2}
$$

where $n(\omega_{1})$ is the function (99.16). Since the cross-section is invariant, the change to a frame K in which the nucleus is at rest involves only a change in the frequency $\omega_{1}^{\prime}$ . The frequencies $\omega_{1}^{\prime}$ and $\omega^{\prime}$ in the frames $K_{1}$ and K are related by the Doppler formula

$$
\omega^ {\prime} = \gamma \omega_ {1} ^ {\prime} (1 - v \cos \theta_ {1}), \quad \gamma = 1 / \sqrt {(1 - v ^ {2})},\tag{3}
$$

where $\theta_{1}$ is the scattering angle in the frame $K_{1}$ . The same angle relates $\omega_{1}^{\prime}$ and $\omega_{1}$ according to (86.8):

$$
\frac {1}{\omega_ {1} ^ {\prime}} - \frac {1}{\omega_ {1}} = \frac {1}{m} (1 - \cos \theta_ {1}).\tag{4}
$$

From (3) and (4) we have

$$
\omega_ {1} ^ {\prime} = \omega_ {1} \varepsilon^ {\prime} / \varepsilon ,\tag{5}
$$

where $\varepsilon (= m\gamma)$ and $\varepsilon'$ are the initial and final energies of the electron in the frame $K$ ( $\varepsilon - \varepsilon' = \omega'$ ). Substituting (5) in (1), we find

$$
d \sigma_ {\mathrm{sc}} = \pi r _ {e} ^ {2} \frac {m d \omega^ {\prime}}{\varepsilon \omega_ {1}} \left(\frac {\varepsilon^ {\prime}}{\varepsilon} + \frac {\varepsilon}{\varepsilon^ {\prime}} + \frac {m ^ {2} \omega^ {\prime 2}}{\varepsilon^ {\prime 2} \omega_ {1} ^ {2}} - \frac {2 m \omega^ {\prime}}{\omega_ {1} \varepsilon^ {\prime}}\right).
$$

This expression is to be substituted in (2) and the integration over $d\omega_{1}$ carried out with $\omega'$ (i.e. $\varepsilon'$ ) fixed, the range being from $\omega_{1,\min}=m\omega'/2\varepsilon'$ to $\omega_{1,\max}=2\varepsilon\omega'/m$ ; these values are given by (3) and (4) with $\theta_{1}=0$ and $\theta_{1}=\pi$ . Because the integral converges rapidly for large $\omega_{1}$ , the main contribution to it comes

† The scattering of virtual photons by the nucleus (in the rest frame of the nucleus) is excluded by the large mass of the latter: the scattering cross-section tends to zero with increasing mass of the scattering particle.

from the range of $\omega_{1}$ near the lower limit, i.e. we may put $\omega_{1,\max} \to \infty$ . Calculating the integral with logarithmic accuracy†, we have

$$
d \sigma_ {\mathrm{br}} = 4 r _ {e} ^ {2} \alpha Z \frac {d \omega^ {\prime}}{\omega^ {\prime}} \frac {\varepsilon^ {\prime}}{\varepsilon} \left(\frac {\varepsilon}{\varepsilon^ {\prime}} + \frac {\varepsilon^ {\prime}}{\varepsilon} - \frac {2}{3}\right) \log \frac {\varepsilon \varepsilon^ {\prime}}{m \omega^ {\prime}}.
$$

For this result to be valid, besides the condition $\varepsilon \gg m$ (ultra-relativistic electron), the condition (99.11) must also be satisfied: the frequencies $\omega_{1} \sim \omega_{1,\min}$ important in the integration must be $\ll \varepsilon$ . Hence $\varepsilon - \varepsilon' = \omega' \ll \varepsilon\varepsilon'/m$ . Under these conditions the result agrees (to logarithmic accuracy) with (93.17), as it should.

---
