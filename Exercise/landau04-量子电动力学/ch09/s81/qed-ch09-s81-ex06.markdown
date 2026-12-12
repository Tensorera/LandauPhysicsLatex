## 题面

> [中文第 4 卷 · §81 · 第 6 题 · 原书 PDF 第 343 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex) / [英文第 4 卷 · §81 · 第 6 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch09-ex-s81-problems.tex)

求 $\mu$ 子被电子弹性散射的截面。入射自旋取平均，末态自旋求和。

## 解答

### 解题思路

电子和 $\mu$ 子可以区分，最低阶只有一张交换光子的图。先把两条费米子线的自旋迹缩并为标量积，得到不变的 $\mathrm d\sigma/\mathrm dt$，再分别用质心散射角和实验室反冲能量表达 $t$。

### 单光子交换与不变截面

取 $\hbar=c=1$，沿用光子交换振幅的耦合因子为 $4\pi e^2$ 的电荷约定。电子和 $\mu$ 子的质量分别记为 $m$ 和 $\mu$，初末态四动量分别为 $p_e,p_\mu$ 和 $p_e',p_\mu'$。图（73.17）所示的单光子交换给出

$$
\mathcal M=\frac{4\pi e^2}{t}
\bigl[\bar u(p_\mu')\gamma^\lambda u(p_\mu)\bigr]
\bigl[\bar u(p_e')\gamma_\lambda u(p_e)\bigr],
$$

其中省略不影响截面的总体相位。不变量定义为

$$
s=(p_e+p_\mu)^2,\qquad
t=(p_e-p_e')^2=(p_\mu-p_\mu')^2,\qquad
u=(p_e-p_\mu')^2.
$$

令 $\Sigma=m^2+\mu^2$，则 $s+t+u=2\Sigma$，且

$$
A=p_e\cdot p_\mu=\frac{s-\Sigma}{2},\qquad
B=p_e\cdot p_\mu'=\frac{\Sigma-u}{2}.
$$

对一条质量为 $M$、初末动量为 $q,q'$ 的费米子线，记 $\not q=\gamma^\alpha q_\alpha$。利用四个伽马矩阵的迹公式及 $q'\cdot q=M^2-t/2$，

$$
L^{\lambda\nu}(q',q)
=\frac14\operatorname{Tr}
\bigl[(\not q'+M)\gamma^\lambda
(\not q+M)\gamma^\nu\bigr]
=q'^\lambda q^\nu+q'^\nu q^\lambda+\frac t2 g^{\lambda\nu}.
$$

动量守恒给出 $p_e'\cdot p_\mu'=A$ 和 $p_e'\cdot p_\mu=B$。因此两个张量中动量项的缩并为 $2A^2+2B^2$。一个度规项与一个动量项的缩并共给出 $t(\Sigma-t)$，两个度规项相乘给出 $t^2$。合起来得到

$$
\begin{aligned}
f&=\frac{L^{\lambda\nu}(p_\mu',p_\mu)
L_{\lambda\nu}(p_e',p_e)}{t^2}\\
&=\frac{2}{t^2}\left(A^2+B^2+\frac{\Sigma t}{2}\right)
=\frac{1}{t^2}\left[\frac{s^2+u^2}{2}
+\Sigma(2t-\Sigma)\right].
\end{aligned}
$$

入射自旋平均给出因子 $1/4$，所以 $\overline{|\mathcal M|^2}=64\pi^2e^4 f$。定义通量中的不变量

$$
\Lambda=(s-\Sigma)^2-4m^2\mu^2
=[s-(m+\mu)^2][s-(m-\mu)^2]=4(A^2-m^2\mu^2).
$$

用二体散射公式 $\mathrm d\sigma/\mathrm dt=\overline{|\mathcal M|^2}/(16\pi\Lambda)$，得

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm dt}
=\frac{\pi e^4}{A^2-m^2\mu^2}\,f
=\frac{4\pi e^4}{[s-(m+\mu)^2][s-(m-\mu)^2]}\,f.
}
$$

通量第二个因子中的质量组合是 $(m-\mu)^2$。这个因子由通量平方分解得到，中文材料中的 $(m-\mu^2)^2$ 连括号内的量纲也不一致。

### 质心系的角分布与两个极限

在质心系中，设电子和 $\mu$ 子的能量分别为 $\varepsilon_e,\varepsilon_\mu$，两者动量模同为 $p$，$\theta$ 为 $\mu$ 子的散射角。于是

$$
\begin{gathered}
p^2=\varepsilon_e^2-m^2=\varepsilon_\mu^2-\mu^2,\qquad
s=(\varepsilon_e+\varepsilon_\mu)^2,\qquad \Lambda=4sp^2,\\
A=\varepsilon_e\varepsilon_\mu+p^2,\qquad
B=\varepsilon_e\varepsilon_\mu+p^2\cos\theta,\qquad
t=-4p^2\sin^2(\theta/2).
\end{gathered}
$$

对方位角积分时，立体角元为 $\mathrm d\Omega=2\pi\sin\theta\,\mathrm d\theta$，且 $|\mathrm dt|=(p^2/\pi)\,\mathrm d\Omega$。代入不变截面，得

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm d\Omega}
=\frac{e^4}{8(\varepsilon_e+\varepsilon_\mu)^2p^4\sin^4(\theta/2)}
\left[
(\varepsilon_e\varepsilon_\mu+p^2)^2
+(\varepsilon_e\varepsilon_\mu+p^2\cos\theta)^2
-2\Sigma p^2\sin^2(\theta/2)
\right].
}
$$

在重 $\mu$ 子的库仑力心极限，$m\ll\mu$ 且 $p\ll\mu$，于是 $\varepsilon_e\ll\mu$，$\varepsilon_\mu\simeq\mu$。保留分子和分母中 $\mu^2$ 阶的项，得到

$$
\frac{\mathrm d\sigma}{\mathrm d\Omega}
\simeq
\frac{e^4\varepsilon_e^2}{4p^4\sin^4(\theta/2)}
\left[1-\frac{p^2}{\varepsilon_e^2}\sin^2(\theta/2)\right],
$$

即电子被固定库仑力心散射的公式（80.9）。这里还用到了电子与 $\mu$ 子的质量层级。若把两质量视为可比的任意参数，单有 $p\ll\mu$ 只保证 $\mu$ 子非相对论，不能略去其反冲对两体运动的影响。

在极端相对论极限 $p\gg\mu,m$，有 $s\simeq4p^2$，$A\simeq2p^2$，$B\simeq2p^2\cos^2(\theta/2)$。因此

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm d\Omega}
\simeq\frac{e^4}{8p^2}\,
\frac{1+\cos^4(\theta/2)}{\sin^4(\theta/2)}.
}
$$

英文材料此处分母写成 $8p^4$。代入完整角分布得到的是 $8p^2$，也符合自然单位下截面具有能量负二次方的量纲。

### 实验室系的反冲能谱

令初始电子静止，入射 $\mu$ 子能量为 $E$，三动量模为 $k=\sqrt{E^2-\mu^2}$，速度为 $v_\mu=k/E$。设反冲电子的动能为 $m\Delta=\varepsilon_e'-m$。由能量守恒，末态 $\mu$ 子的能量为 $E-m\Delta$，所以

$$
t=-2m^2\Delta,\qquad A=mE,\qquad B=mE+\frac t2,\qquad
s=\Sigma+2mE .
$$

因而

$$
A^2+B^2+\frac{\Sigma t}{2}
=2m^2E^2+\frac{st}{2}+\frac{t^2}{4}.
$$

最大能量转移对应质心系中的后向散射。由 $t_{\min}=-4p^2=-\Lambda/s$ 和实验室系的 $\Lambda=4m^2k^2$，得到

$$
\Delta_{\max}=-\frac{t_{\min}}{2m^2}
=\frac{2k^2}{m^2+\mu^2+2mE}.
$$

最后用 $|\mathrm dt|=2m^2\,\mathrm d\Delta$ 将不变截面改写为

$$
\boxed{
\frac{\mathrm d\sigma}{\mathrm d\Delta}
=2\pi\left(\frac{e^2}{m}\right)^2
\frac{1}{v_\mu^2\Delta^2}
\left(1-v_\mu^2\frac{\Delta}{\Delta_{\max}}
+\frac{m^2}{2E^2}\Delta^2\right),
\qquad 0<\Delta\leq\Delta_{\max}.
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The process is described by the one diagram (73.17). Instead of (81.5) we have

$$
\left. \begin{array}{l} d \sigma = \frac {\pi e ^ {4} d t}{(p _ {e} p _ {\mu}) ^ {2} - m ^ {2} \mu^ {2}} f (t, u) \\ = \frac {4 \pi e ^ {4} d t}{[ s - (m + \mu) ^ {2} ] [ s - (m - \mu) ^ {2} ]} f (t, u), \\ f (t, u) = \frac {1}{1 6 t ^ {2}} \operatorname{tr} [ (\gamma p _ {\mu} ^ {\prime} + \mu) \gamma^ {\lambda} (\gamma p _ {\mu} + \mu) \gamma^ {\nu} ] \operatorname{tr} [ (\gamma p _ {e} ^ {\prime} + m) \gamma_ {\lambda} (\gamma p _ {e} + m) \gamma_ {\nu} ]; \end{array} \right\}\tag{1}
$$

$p_{e}, p_{\mu}$ and $p_{e}^{\prime}, p_{\mu}^{\prime}$ are the initial and final 4-momenta of the electron and the muon, and $m, \mu$ their masses. The invariants are

$$
\begin{array}{c} s = (p _ {e} + p _ {\mu}) ^ {2} = m ^ {2} + \mu^ {2} + 2 p _ {e} p _ {\mu}; \\ t = (p _ {e} - p _ {e} ^ {\prime}) ^ {2} = 2 (m ^ {2} - p _ {e} p _ {e} ^ {\prime}) \\ = 2 (\mu^ {2} - p _ {\mu} p _ {\mu} ^ {\prime}), \\ u = (p _ {e} - p _ {\mu} ^ {\prime}) ^ {2} = m ^ {2} + \mu^ {2} - 2 p _ {e} p _ {\mu} ^ {\prime}, \\ s + t + u = 2 (m ^ {2} + \mu^ {2}). \end{array}
$$

The result of the calculation is

$$
\begin{array}{l} f = \frac {2}{t ^ {2}} \{(p _ {e} p _ {\mu}) ^ {2} + (p _ {e} p _ {\mu} ^ {\prime}) ^ {2} + \frac {1}{2} (m ^ {2} + \mu^ {2}) t \} \\ = \frac {1}{t ^ {2}} \{\frac {1}{2} (s ^ {2} + u ^ {2}) + (m ^ {2} + \mu^ {2}) (2 t - m ^ {2} - \mu^ {2}) \}. \end{array}\tag{2}
$$

Formulae (1) and (2) give the solution of the problem. In the centre-of-mass system,

$$
d \sigma = \frac {e ^ {4} d o}{8 \left(\varepsilon_ {e} + \varepsilon_ {\mu}\right) ^ {2} \mathbf {p} ^ {4} \sin^ {4} \frac {1}{2} \theta} \left[ \left(\varepsilon_ {e} \varepsilon_ {\mu} + \mathbf {p} ^ {2}\right) ^ {2} + \left(\varepsilon_ {e} \varepsilon_ {\mu} + \mathbf {p} ^ {2} \cos \theta\right) ^ {2} - 2 \left(m ^ {2} + \mu^ {2}\right) \mathbf {p} ^ {2} \sin^ {2} \frac {1}{2} \theta \right],
$$

where $d_{0}=2\pi\sin\theta d\theta$ ; $\varepsilon_{e}$ , $\varepsilon_{\mu}$ are the energies of the electron and the muon; $p^{2}=\varepsilon_{e}^{2}-m^{2}=\varepsilon_{\mu}^{2}-\mu^{2}$ . If $p^{2}\ll\mu^{2}$ , we return to formula (80.9) for scattering by a fixed centre of Coulomb force. In the ultra-relativistic case ( $p^{2}\gg\mu^{2}$ ),

$$
d \sigma = \frac {e ^ {4}}{8 \mathbf {p} ^ {4}} \frac {1 + \cos^ {4} \frac {1}{2} \theta}{\sin^ {4} \frac {1}{2} \theta} d o.
$$

In the laboratory system (where the electron is at rest before the collision),

$$
d \sigma = 2 \pi \left(\frac {e ^ {2}}{m}\right) ^ {2} \frac {d \Delta}{\mathbf {v} _ {\mu} ^ {2} \Delta^ {2}} \left(1 - \mathbf {v} _ {\mu} ^ {2} \frac {\Delta}{\Delta_ {\max}} + \frac {m ^ {2}}{2 \varepsilon_ {\mu} ^ {2}} \Delta^ {2}\right),
$$

where $\varepsilon_{\mu}$ is the energy of the incident muon, and $\mathbf{v}_{\mu} = \mathbf{p}_{\mu} / \varepsilon_{\mu}$ is its velocity; $m\Delta = \varepsilon_e' - m = \varepsilon_\mu -\varepsilon_\mu'$ is the energy of the recoil electron; and

$$
\Delta_ {\max} = \frac {2 \mathbf {p} _ {\mu} ^ {2}}{m ^ {2} + \mu^ {2} + 2 m \varepsilon_ {\mu}}
$$

is the maximum value of $\Delta$ .

---
