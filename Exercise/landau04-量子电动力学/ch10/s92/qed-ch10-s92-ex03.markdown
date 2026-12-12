## 题面

> [中文第 4 卷 · §92 · 第 3 题 · 原书 PDF 第 410 页 · TeX](../../../../ConvertedLatex%28CN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex) / [英文第 4 卷 · §92 · 第 3 题 · 原书 PDF 第 412 页 · TeX](../../../../ConvertedLatex%28EN%29/04Quantum%20Electrodynamics/chapters/ch10-ex-s92-problems.tex)

求一个原子核发射一个处于 $s$ 态的非相对论电子时所产生的辐射能量。采用高斯单位制，计算中取 $\hbar=c=1$。

## 解答

### 解题思路

用归一到单位总流量的出射 $s$ 波描述电子。取辐射后的电子为平面波，把动量算符作用在平面波上，便能由出射球面波的傅里叶变换得到矩阵元，再用末态电子的态密度求辐射能谱。

### 出射波的动量矩阵元

取原子核为静止的点源，忽略核反冲以及辐射前后电子波的库仑畸变，按题中采用的自由出射波近似计算。设电子初、末速率为 $v,v'$，动量大小为 $p=mv$、$p'=mv'$，初始动能为 $\varepsilon=p^2/(2m)$。能量守恒给出 $\omega=(p^2-p'^2)/(2m)$。初、末电子波函数取为

$$
\psi_i(\boldsymbol r)=\frac{e^{\mathrm i pr}}{\sqrt{4\pi v}\,r},
\qquad
\psi_f(\boldsymbol r)=e^{\mathrm i\boldsymbol p'\cdot\boldsymbol r}.
$$

初态的径向概率流密度为 $v|\psi_i|^2=1/(4\pi r^2)$，故任一球面上的总流量为 $1$。对动量算符 $\widehat{\boldsymbol p}=-\mathrm i\nabla$，将导数作用于末态平面波并取共轭，有

$$
\boldsymbol p_{fi}=
\frac{\boldsymbol p'}{\sqrt{4\pi v}}
\lim_{\eta\to0^+}
\int\mathrm d^3r\,e^{-\mathrm i\boldsymbol p'\cdot\boldsymbol r}
\frac{e^{\mathrm i pr-\eta r}}r .
$$

以 $\boldsymbol p'$ 为极轴作角积分，空间积分化为

$$
\frac{4\pi}{p'}\int_0^\infty e^{-(\eta-\mathrm i p)r}\sin(p'r)\,\mathrm dr
=\frac{4\pi}{p'^2+(\eta-\mathrm i p)^2}.
$$

对于 $0<\omega<\varepsilon$，取极限后得到

$$
\boldsymbol p_{fi}
=\sqrt{\frac{4\pi}{v}}\frac{\boldsymbol p'}{p'^2-p^2}
=-\sqrt{\frac{\pi}{v}}\,\frac{\boldsymbol v'}{\omega}.
$$

### 辐射能谱与总能量

速度形式的电偶极跃迁给出每个末态的辐射能量因子 $4e^2\omega^2|\boldsymbol p_{fi}|^2/(3m^2)$。在高斯单位制下，这一因子来自 $\boldsymbol p\cdot\boldsymbol A$ 耦合、光子态密度、每个光子的能量 $\omega$，以及横向极化投影的角积分 $8\pi/3$。电子初态已经归一到单位出射流量，故只需乘末态态密度。矩阵元的模平方与末态电子方向无关，从而

$$
\frac{\mathrm d^3p'}{(2\pi)^3}
\longrightarrow
\frac{4\pi p'^2}{(2\pi)^3}\frac{\mathrm d\omega}{v'}.
$$

因此

$$
\boxed{\mathrm dE_\omega=\frac{2e^2}{3\pi}\frac{v'^3}{v}\,\mathrm d\omega},
\qquad
v'=v\sqrt{1-\frac{\omega}{\varepsilon}} .
$$

谱中的速率三次方应为 $v'^3$。其中两次幂来自动量矩阵元的模平方，一次幂来自末态密度。低频时 $v'\to v$，谱趋于 $2e^2v^2/(3\pi)$，与从静止到速度 $v$ 的经典非相对论低频谱一致。

总辐射能量由积分 $\int_0^\varepsilon (1-\omega/\varepsilon)^{3/2}\mathrm d\omega=2\varepsilon/5$ 得到。恢复通常单位，结果为

$$
\boxed{
E=\frac4{15\pi}\alpha\left(\frac vc\right)^2\varepsilon
},
\qquad
\varepsilon=\frac12mv^2,\qquad
\alpha=\frac{e^2}{\hbar c}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The wave function of the emitted electron is an outgoing spherical s wave normalized to unit total flux:

$$
\psi_ {i} = \frac {1}{\sqrt {(4 \pi v)}} \frac {e ^ {i p r}}{r};
$$

see QM, (33.14). As the wave function of the final state of the electron (after emission of the photon), we choose the plane wave

$$
\psi_ {f} = e ^ {i \mathbf {p} ^ {\prime} \cdot \mathbf {r}}.
$$

The transition matrix element is

$$
\begin{array}{r l} \mathbf {p} _ {f i} = (\mathbf {p} _ {i f}) ^ {*} & = \left(\int \psi_ {i} ^ {*} \hat {\mathbf {p}} \psi_ {f} d ^ {3} x\right) ^ {*} \\ & = \frac {\mathbf {p} ^ {\prime}}{\sqrt {(4 \pi v)}} \int e ^ {- i \mathbf {p} ^ {\prime} \cdot \mathbf {r} + i p r} \frac {d ^ {3} x}{r} \\ & = \sqrt {\frac {4 \pi}{v}} \frac {\mathbf {p} ^ {\prime}}{\mathbf {p} ^ {\prime 2} - \mathbf {p} ^ {2}} \\ & = - \sqrt {\frac {\pi}{v}} \frac {\mathbf {v} ^ {\prime}}{\omega}; \end{array}
$$

the integral is calculated by means of (57.6a). The radiation energy is given by (45.8) on multiplying by $d^{3}p^{\prime}/(2\pi)^{3}$ and integrating over the directions of $p^{\prime}$ (which is equivalent to multiplying by $4\pi$ ). The spectral distribution of the emitted energy is then

$$
d E _ {\omega} = (2 e ^ {2} v ^ {3} / 3 \pi v) d \omega .
$$

When $\omega \to 0$ , the final velocity $v'$ of the electron tends to $v$ , and the formula agrees, as it should, with the non-relativistic limit of the classical result; see Fields, §69, Problem. The total emitted energy is (in ordinary units)

$$
E = \frac {4}{1 5 \pi} \alpha \left(\frac {v}{c}\right) ^ {2} \varepsilon ,
$$

where $\varepsilon = \frac{1}{2} mv^2$ is the initial energy of the electron.

---
