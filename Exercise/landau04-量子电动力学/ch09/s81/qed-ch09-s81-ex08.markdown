## 题面

> [中文第 4 卷 · §81 · 第 8 题 · 原书 PDF 第 344 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 8 题 · 原书 PDF 第 343 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

求电子–正电子对湮没并生成 $\mu^-\mu^+$ 对的截面，即 $e^-+e^+\to\mu^-+\mu^+$ 的截面（В. Б. Берестецкий、И. Я. Померанчук，1955）。初态取非极化，末态自旋求和。记电子和 $\mu$ 子的质量分别为 $m$ 和 $\mu$，采用 $c=\hbar=1$ 及高斯电荷约定 $e^2=\alpha$。

## 解答

### 解题思路

这是电子和 $\mu$ 子弹性散射的交叉过程。先用湮没光子的四动量平方确定反应阈值，再在质心系把两条费米子电流的收缩写成散射角的函数并积分。由于要考察生成阈值，必须保留末态 $\mu$ 子的质量。

### 交叉道与反应阈值

用 $p_e,\bar p_e$ 表示入射电子和正电子的四动量，用 $p_\mu,\bar p_\mu$ 表示出射 $\mu^-$ 和 $\mu^+$ 的四动量。沿用弹性散射经交叉后的变量名称，
$$
t=(p_e+\bar p_e)^2,\qquad
s=(p_e-\bar p_\mu)^2,\qquad
u=(p_e-p_\mu)^2.
$$
其中 $\sqrt t$ 是总质心能量。中文版所给 $t$ 定义中的减号应为加号，因为虚光子带走的是一对入射粒子的总四动量。三变量满足 $s+t+u=2(m^2+\mu^2)$。

在电子起初静止的实验室系，入射正电子的**总能量**为 $\varepsilon_+$，于是
$$
t=2m(\varepsilon_++m),\qquad
\varepsilon_{+,{\rm th}}=\frac{2\mu^2}{m}-m.
$$
阈值对应 $t=4\mu^2$。在 $\mu\gg m$ 的近似下，$\varepsilon_{+,{\rm th}}\simeq 2\mu^2/m$，且 $t\simeq 2m\varepsilon_+$。

### 角分布与总截面

最低阶振幅来自单个虚光子，光子传播子给出 $1/t$。记 $g^2=4\pi e^2$，定义质心系速度
$$
\beta_e=\sqrt{1-\frac{4m^2}{t}},\qquad
\beta_\mu=\sqrt{1-\frac{4\mu^2}{t}}.
$$
令 $\hat{\mathbf n}$ 和 $\hat{\mathbf n}'$ 分别为入射电子和出射 $\mu^-$ 的方向，$z=\hat{\mathbf n}\cdot\hat{\mathbf n}'=\cos\theta$。由四动量守恒，两条电流在质心系中的时间分量均为零。对每对费米子做自旋求和时，空间电流的迹为 $2t(\delta_{ij}-\beta^2 n_i n_j)$。例如，初态的迹来自 $\operatorname{tr}[(\not{\bar p}_e-m)\gamma^i(\not p_e+m)\gamma^j]$，代入 $\mathbf{\bar p}_e=-\mathbf p_e$ 即得上述形式。收缩初、末态的两个张量，再除以四种初态自旋组合，得到
$$
\overline{|\mathcal M|^2}
=g^4\left(3-\beta_e^2-\beta_\mu^2+\beta_e^2\beta_\mu^2 z^2\right).
$$
两体相空间与入射通量给出
$$
\frac{\mathrm d\sigma}{\mathrm dz}
=\frac{1}{32\pi t}\frac{\beta_\mu}{\beta_e}\overline{|\mathcal M|^2}.
$$
对 $-1\le z\le1$ 积分，括号内各项的积分合为 $2(3-\beta_e^2)(3-\beta_\mu^2)/3$，因此
$$
\sigma_{\rm Born}
=\frac{4\pi e^4}{3t}\frac{\beta_\mu}{\beta_e}
\left(1+\frac{2m^2}{t}\right)\left(1+\frac{2\mu^2}{t}\right).
$$
在整个生成区间都有 $t\ge4\mu^2\gg m^2$，因而可取 $\beta_e\simeq1$。记经典电子半径 $r_e=e^2/m$，则
$$
\boxed{\sigma_{\rm Born}\simeq
\frac{4\pi}{3}r_e^2\frac{m^2}{t}
\sqrt{1-\frac{4\mu^2}{t}}
\left(1+\frac{2\mu^2}{t}\right).}
$$

若用 $s$ 积分，在同一近似下有
$$
s=\mu^2-\frac t2-\frac{t\beta_\mu}{2}z,\qquad
u=\mu^2-\frac t2+\frac{t\beta_\mu}{2}z.
$$
由 $z=\pm1$ 即得 $s$ 的上下限 $\mu^2-t/2\pm t\beta_\mu/2$，且这两个端点都满足 $su=\mu^4$。利用 $|\mathrm ds/\mathrm dz|=t\beta_\mu/2$，角分布也可写成
$$
\frac{\mathrm d\sigma}{\mathrm ds}
\simeq \frac{4\pi e^4}{t^4}
\left[\frac{s^2+u^2}{2}+2\mu^2t-\mu^4\right].
$$

### 阈值附近的库仑效应与截面峰值

自由末态近似给出的截面正比于 $\beta_\mu$。两粒子带异号电荷，阈值附近必须计入末态库仑吸引。此时相对速度约为 $2\beta_\mu$，短程产生的 $S$ 波截面乘上库仑因子
$$
C=\frac{\pi\alpha/\beta_\mu}{1-\exp(-\pi\alpha/\beta_\mu)}.
$$
因而 $\beta_\mu C\to\pi\alpha$，连续谱的生成截面从阈值上方趋于有限常数。这一效应在 $\beta_\mu\sim\alpha$ 时已不可忽略，对应质心系超阈能量 $\sqrt t-2\mu\sim\mu\alpha^2$。题给材料把这一尺度写成 $\mu e^4$，同时用实验室系的 $\varepsilon_+$ 表示能量差。由 $\mathrm dt=2m\,\mathrm d\varepsilon_+$ 可知，实验室系的对应尺度为 $\varepsilon_+-\varepsilon_{+,{\rm th}}\sim(\mu^2/m)\alpha^2$。

为求玻恩截面的峰值，取 $y=4\mu^2/t$。截面正比于 $y\sqrt{1-y}(1+y/2)$，其导数为
$$
\frac{\mathrm d}{\mathrm dy}\left[y\sqrt{1-y}\left(1+\frac y2\right)\right]
=\frac{1-y/2-5y^2/4}{\sqrt{1-y}}.
$$
唯一的内部极大值在 $y=(\sqrt{21}-1)/5$，即
$$
\frac{t_{\rm max}}{4\mu^2}=\frac{\sqrt{21}+1}{4}\simeq1.396.
$$
所以在 $\mu\gg m$ 的实验室系近似下，峰值位于 $\varepsilon_+\simeq1.40\,\varepsilon_{+,{\rm th}}$。中英文材料给出的 $1.7$ 与所列截面公式的极值不一致。在这个峰值能量处，双光子湮没截面可用高能式 $\sigma_{2\gamma}\simeq(2\pi e^4/t)[\ln(t/m^2)-1]$。取 $\mu/m\simeq207$，得到 $\sigma_{2\gamma}/\sigma_{\rm Born}\simeq24$，量级上约为二十倍。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. This is another cross-channel of the reaction to which $\mu e$ scattering belongs. In this channel,

$$
s = \left(p _ {e} - \bar {p} _ {\mu}\right) ^ {2}, \quad t = \left(p _ {e} + \bar {p} _ {e}\right) ^ {2}, \quad u = \left(p _ {e} - p _ {\mu}\right) ^ {2},
$$

where $p_{e}$ , $\bar{p}_{e}$ are the 4-momenta of the electron and the positron, and $p_{\mu}$ , $\bar{p}_{\mu}$ those of the muon and the antimuon. The reaction threshold corresponds to an energy $2\mu$ of the electron pair (in the centre-of-mass system), so that we must have $t > 4\mu^{2}$ . In the laboratory system, where the electron is at rest before the collision and the positron has energy $\varepsilon_{+}$ ,

$$
t = 2 m (\varepsilon_ {+} + m) \approx 2 m \varepsilon_ {+},
$$

so that we must have $\varepsilon_{+} > \varepsilon_{t}$ , where the threshold energy $\varepsilon_{t} = 2\mu^{2}/m$ ; here and below, all approximations allowed by the inequality $\mu \gg m$ are made.

The differential cross-section is (instead of formulae (1) and (2), Problem 6)

$$
\begin{array}{r l} d \sigma & = \frac {4 \pi e ^ {4} d s}{(t - 4 m ^ {2}) t} f (t, u) \\ & \approx 4 \pi e ^ {4} \frac {d s}{t ^ {4}} [ \frac {1}{2} (s ^ {2} + u ^ {2}) + 2 \mu^ {2} t - \mu^ {4} ]. \end{array}
$$

For given $t$ , the quantity $s$ takes values between the limits determined by the equations $su \approx \mu^4$ , $s + t + u \approx 2\mu^2$ , i.e.

$$
\mu^ {2} - \frac {1}{2} t - \frac {1}{2} \sqrt {[ t (t - 4 \mu^ {2}) ]} \leqslant s \leqslant \mu^ {2} - \frac {1}{2} t + \frac {1}{2} \sqrt {[ t (t - 4 \mu^ {2}) ]}.
$$

An elementary integration gives

$$
\sigma = \frac {4 \pi}{3} r _ {e} ^ {2} \frac {m ^ {2}}{t} \left(1 - \frac {4 \mu^ {2}}{t}\right) ^ {\frac {1}{2}} \left(1 + \frac {2 \mu^ {2}}{t}\right), \quad r _ {e} = e ^ {2} / m;\tag{1}
$$

in the laboratory system, $t = 2m\varepsilon_{+}$ . This formula is not valid in the immediate neighbourhood of the threshold: when $\varepsilon_{+} - \varepsilon_{t} \sim \mu e^{4}$ , the muons formed cannot be regarded as free particles; when the Coulomb interaction between them is taken into account, the cross-section tends not to zero but to a constant value as $\varepsilon_{+} \to \varepsilon_{t}$ (see QM, §147).

The cross-section (1) has its maximum value when $\varepsilon_{+}=1.7\varepsilon_{t}$ . Its maximum value is about 20 times less than the cross-section for two-photon annihilation at the same energy.

† Another method of solving this problem is given at the end of §144.

---
