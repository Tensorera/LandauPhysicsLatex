## 题面

> [中文第 8 卷 · §119 · 第 2 题 · 原书 PDF 第 541 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s119-problems.tex) / [英文第 8 卷 · §119 · 第 2 题 · 原书 PDF 第 441 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch15-ex-s119-problems.tex)

求快速带电粒子在光散射介质中以亚光速运动时产生的辐射。这里的亚光速指在所考察的频段内，粒子速度低于光在介质中的相速度。（С. П. 卡皮查，1960 年）

## 解答

### 解题思路

带电粒子自身的电场含有连续频谱。介电常量的涨落能把这部分场散射成传播光，所以可用介质的光散射系数乘上粒子电场的谱强度，再沿整条轨迹对周围空间积分。积分的主要部分来自一段宽阔的横向波数区间，在那里每个对数波数间隔贡献相同。

### 由光散射系数得到辐射谱

设电荷为 $e$ 的粒子沿 $x$ 轴以恒速 $v$ 运动。在高斯单位制下，记 $\varepsilon=\varepsilon(\omega)$，取磁导率为 $1$。设 $h=h(\omega)$ 是介电涨落造成的光强消光系数，即平面波每传播单位距离，由散射移出原光束的功率占入射功率的比例。对电场为 $\operatorname{Re}(\mathbf E_0e^{-\mathrm i\omega t})$ 的单色波，单位体积的散射功率为

$$
h\overline S=\frac{hc\sqrt{\varepsilon}}{8\pi}|\mathbf E_0|^2.
$$

将它局部应用于粒子场，要求粒子场在介电涨落的关联尺度 $a$ 上变化小，并且散射近似保频。介质分子的典型速度 $u$ 应远小于 $v$。对于较大的散射动量，还要求相应的频移在所采用的谱近似中可以忽略。例如，对多普勒展宽，波矢转移为 $\mathbf Q$ 时需有 $|\mathbf Q|u\ll\omega$，才能在该区间逐频使用 $h(\omega)$。

采用实电场的双边傅里叶变换

$$
\mathbf E(\mathbf r,t)=\int_{-\infty}^{\infty}
  \mathbf E_\omega(\mathbf r)e^{-\mathrm i\omega t}
  \frac{\mathrm d\omega}{2\pi},
\qquad
\mathbf E_{-\omega}=\mathbf E_\omega^*.
$$

由帕塞瓦尔等式，时间积分 $\int|\mathbf E(\mathbf r,t)|^2\mathrm dt$ 在正频率区间 $\mathrm d\omega$ 中的贡献为 $2|\mathbf E_\omega|^2\,\mathrm d\omega/(2\pi)$。单色公式使用的振幅平方则为实场均方值的两倍，即 $|\mathbf E_0|^2=2\langle|\mathbf E(t)|^2\rangle$。因此，整个飞行期间发出的能量谱为

$$
\mathrm dW_\omega
=\frac{hc\sqrt{\varepsilon}}{4\pi^2}\,\mathrm d\omega
 \int|\mathbf E_\omega(\mathbf r)|^2\,\mathrm dV,
\qquad \omega>0.
$$

### 粒子电场及横向波数积分

将空间波矢写成 $\mathbf k=k_x\hat{\mathbf x}+\mathbf q$，其中 $\mathbf q$ 是垂直于轨迹的二维波矢。匀速运动使场的时空傅里叶分量满足 $\omega=vk_x$。在空间傅里叶积分中用 $\mathrm dk_x=\mathrm d\omega/v$，就得到

$$
\mathbf E_\omega(x,\boldsymbol\rho)
=\frac{e^{\mathrm i\omega x/v}}{v}
 \int \mathbf E_{\mathbf k}\,e^{\mathrm i\mathbf q\cdot\boldsymbol\rho}
 \frac{\mathrm d^2q}{(2\pi)^2},
\qquad
\boldsymbol\rho=(y,z),\qquad k_x=\frac{\omega}{v}.
$$

考虑足够长的直线路段 $l$，取其中与 $l$ 成正比的体辐射贡献。平方后沿 $x$ 积分给出 $l$，横向积分给出 $(2\pi)^2\delta^{(2)}(\mathbf q-\mathbf q')$，所以

$$
\int|\mathbf E_\omega|^2\,\mathrm dV
=\frac{l}{v^2}\int|\mathbf E_{\mathbf k}|^2\frac{\mathrm d^2q}{(2\pi)^2}.
$$

均匀介质中运动电荷的标势分量为 $\phi_{\mathbf k}=4\pi e/\{\varepsilon(k^2-\varepsilon\omega^2/c^2)\}$，矢势分量为 $\mathbf A_{\mathbf k}=(\varepsilon v/c)\phi_{\mathbf k}\hat{\mathbf x}$。将它们代入 $\mathbf E_{\mathbf k}=-\mathrm i\mathbf k\phi_{\mathbf k}+\mathrm i\omega\mathbf A_{\mathbf k}/c$，有

$$
\mathbf E_{\mathbf k}
=-\frac{4\pi\mathrm i e}{\varepsilon}
 \frac{\mathbf q+(1-\varepsilon v^2/c^2)(\omega/v)\hat{\mathbf x}}
 {q^2+\kappa^2},
\qquad
\kappa=\omega\sqrt{\frac{1}{v^2}-\frac{\varepsilon}{c^2}}.
$$

题设的亚光速条件使 $\kappa>0$。纵向分子的大小为 $\kappa\sqrt{1-\varepsilon v^2/c^2}\leq\kappa$。因此在 $\kappa\ll q\ll 1/a$ 内，可以取

$$
\mathbf E_{\mathbf k}\simeq-\frac{4\pi\mathrm i e}{\varepsilon}\frac{\mathbf q}{q^2}.
$$

用 $\mathrm d^2q=2\pi q\,\mathrm dq$，并以 $\kappa$ 和 $1/a$ 为对数积分的下、上限，得到

$$
\int|\mathbf E_{\mathbf k}|^2\frac{\mathrm d^2q}{(2\pi)^2}
\simeq
\frac{8\pi e^2}{\varepsilon^2}
\int_\kappa^{1/a}\frac{\mathrm dq}{q}
=
\frac{8\pi e^2}{\varepsilon^2}\ln\frac{1}{a\kappa}.
$$

下端由粒子场分母中的 $\kappa^2$ 截断，上端对应局部散射近似开始失效。对数精度要求 $a\kappa\ll1$，并要求在贡献主要对数的区间内，局部、近乎保频的散射近似成立。

### 单位路径的谱及其归一化

令 $\mathrm dF=\mathrm dW_\omega/l$。对正频率谱，并以 $h$ 为上述光强消光系数，代入得

$$
\boxed{
\frac{\mathrm dF}{\mathrm d\omega}
\simeq
\frac{2he^2 c}{\pi v^2\varepsilon^{3/2}}\,
\ln\frac{vc}{a\omega\sqrt{c^2-\varepsilon v^2}}
}.
$$

对数的自变量 $1/(a\kappa)$ 无量纲。原材料的末式把 $\mathrm dF$ 写在左端，右端应补上 $\mathrm d\omega$，或将左端写为谱密度。原材料的数值系数还比上式小一半。具体差异出在把单色峰值振幅平方替换成连续频谱时，原材料采用了实场均方值的谱权重 $2|\mathbf E_\omega|^2\,\mathrm d\omega/(2\pi)$。以持续时间为 $\tau$ 的长余弦波核对，积分实场平方给出 $\tau|\mathbf E_0|^2/2$，而直接积分单色散射功率给出 $hc\sqrt{\varepsilon}\,\tau|\mathbf E_0|^2/(8\pi)$。因此，从实场平方的时间积分换算到该功率时需要补乘 $2$。若沿用材料中的谱权重，所得前因子就是其中的 $he^2c/(\pi v^2\varepsilon^{3/2})$。

### 与切连科夫辐射的量级比较

给定电荷和速度时，结果与粒子的质量无关，这一点与渡越辐射相似。对稀薄气体，设分子数密度 $N\sim d^{-3}$，$d$ 为平均分子间距，$\alpha$ 为分子极化率。瑞利散射的分子截面量级为 $\alpha^2/\lambda^4$，其中 $\lambda\sim c/\omega$。于是 $h\sim N\alpha^2/\lambda^4$，并有 $n-1\sim N\alpha$。

若在同一频率上与阈值另一侧的切连科夫谱比较，设后者的粒子速度为 $v_{\mathrm{Ch}}$，则切连科夫谱正比于 $e^2\omega D_{\mathrm{Ch}}/c^2$，其中 $D_{\mathrm{Ch}}=1-c^2/(\varepsilon v_{\mathrm{Ch}}^2)>0$。取可比的速度 $v\sim c$ 和 $\varepsilon\sim1$，有

$$
\frac{\mathrm dF}{\mathrm dF_{\mathrm{Ch}}}
\sim
\frac{h\lambda}{D_{\mathrm{Ch}}}\ln\frac{1}{a\kappa}.
$$

将对数和切连科夫阈值因子略去作粗略比较，就得到材料中的量级

$$
h\lambda\sim\frac{\alpha^2}{\lambda^3d^3}
\sim\frac{a^6}{\lambda^3d^3},
\qquad \alpha\sim a^3.
$$

对稀薄气体，$D_{\mathrm{Ch}}$ 本身可能很小，尤其在接近阈值时，实际比较应保留它。对液体按 $d\sim a$ 作粗估，上述不含阈值因子和对数的量级为 $(a/\lambda)^3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The radiation in this case may be regarded as due to the scattering of the particle field by fluctuations in the permittivity of the medium. The energy emitted per unit time from unit volume when the field scattered is monochromatic may be written as $W = h\overline{S} = hc\sqrt{\varepsilon \cdot |\mathbf{E}|^2 / 8\pi}$ , where $\overline{S}$ is given by (83.11) and $h$ is the light extinction coefficient. In this form, the expression is valid for a field $\mathbf{E}$ of any origin.

The field of the moving particle has a continuous spectrum of frequencies. Hence, in order to obtain the radiation in the frequency range $\omega$ (from unit volume over the whole time of passage), we must replace $|\mathbf{E}|^2$ by $2|\mathbf{E}_\omega (\mathbf{r})|^2 \, \mathrm{d}\omega / 2\pi$ (see Fields, §66), where $\mathbf{E}_{\omega}$ is a time Fourier component of the field. Integration over the volume gives the frequency distribution of the total radiation:

$$
\mathrm{d} W _ {\omega} = \mathrm{d} \omega \frac {h c \sqrt {\varepsilon}}{8 \pi^ {2}} \int | \mathbf {E} _ {\omega} (\mathbf {r}) | ^ {2} \mathrm{d} V.
$$

For this expression to be valid, it is necessary that the field should change only slightly over atomic distances, or more precisely over the correlation distance of the permittivity fluctuations in the medium. Moreover, in order to neglect the frequency shift in scattering, the velocities of the molecules in the medium must be much less than the particle velocity v.

The field of the moving particle is given by (114.7) and (114.8). We have

$$
\mathbf {E} = \int \mathbf {E _ {k}} e ^ {i \mathbf {k} \cdot \mathbf {r}} \mathrm{d} ^ {3} k / (2 \pi) ^ {3}.
$$

The field frequency in the particle motion is $\omega = vk_{x}$ . Hence $d^{3}k = dk_{x}d^{2}q = v^{-1}d\omega d^{2}q$ , so that

$$
\mathbf {E} _ {\omega} (\mathbf {r}) e ^ {- i \omega t} = \frac {1}{v} \int \mathbf {E} _ {\mathbf {k}} e ^ {i \mathbf {k} \cdot \mathbf {r}} d ^ {2} q / (2 \pi) ^ {2},
$$

with $k \cdot r = \omega x / v + q \cdot r$ . From this,

$$
\int | \mathbf {E} _ {\omega} | ^ {2} \mathrm{d} V = \frac {1}{v ^ {2}} \int \mathbf {E} _ {\mathbf {k}} \cdot \mathbf {E} _ {\mathbf {k} ^ {\prime}} e ^ {i (\mathbf {q} - \mathbf {q} ^ {\prime}) \cdot \mathbf {r}} \frac {\mathrm{d} ^ {2} q \mathrm{d} ^ {2} q ^ {\prime}}{(2 \pi) ^ {4}} \mathrm{d} V.
$$

The integral over dx gives just the particle path length l, and that over dydz gives the delta function $(2\pi)^{2}\delta(\mathbf{q}-\mathbf{q}^{\prime})$ . Thus

$$
\int | \mathbf {E} _ {\omega} | ^ {2} \mathrm{d} V = \frac {l}{v ^ {2}} \int | \mathbf {E} _ {\mathbf {k}} | ^ {2} \frac {\mathrm{d} ^ {2} q}{(2 \pi) ^ {2}}.
$$

In this integral, the important values of q are fairly large, such that

$$
\omega \left(\frac {1}{v ^ {2}} - \frac {\varepsilon}{c ^ {2}}\right) ^ {\frac {1}{2}} \ll q \ll 1 / a.
$$

where $a$ denotes the atomic dimensions: in this range, the expression for $\mathbb{E}_{\mathbf{k}}$ reduces to

$$
\mathbb {E} _ {\bf k} \cong - i {\bf k} \phi_ {\bf k} \cong - i q (4 \pi e / \varepsilon q ^ {2}) e ^ {- i \omega t},
$$

and the integral is logarithmically divergent. With logarithmic accuracy, the integral is to be cut off at limits corresponding to those of the range mentioned. This gives the following final expression for the frequency

<!-- Source PDF p. 442 -->

distribution of the radiation intensity per unit path:

$$
\mathrm{d} F = \mathrm{d} W / l = \frac {h e ^ {2} c}{\pi v ^ {2} \varepsilon^ {3 / 2}} \log \frac {v c}{a \omega (c ^ {2} - \varepsilon v ^ {2}) ^ {1 / 2}}\tag{1}
$$

with the extinction coefficient given by (119.5).

This radiation is analogous to transition radiation in being independent of the mass of the particle. For comparable velocities (though these are on opposite sides of the limit $c / \sqrt{\varepsilon}$ ), the intensity is much less than that of the Cherenkov radiation. For example, in gases, with $v \sim c$ , a comparison of (1) and (115.3) shows that as a rough estimate

$$
\mathrm{d} F / \mathrm{d} F _ {\mathrm{Ch}} \sim \alpha^ {2} / \lambda^ {3} d ^ {3} \sim a ^ {6} / \lambda^ {3} d ^ {3},
$$

where d is the distance between molecules and $\lambda \sim \omega/c$ ; for h, we have used (120.4) with $n - 1 \sim N\alpha$ , and $\alpha \sim a^{3}$ is the polarizability of the molecule. An estimate for a liquid is obtained by putting $d \sim a$ , which gives $\mathrm{d}F/\mathrm{d}F_{\mathrm{Ch}} \sim (a/\lambda)^{3}$ .

---
