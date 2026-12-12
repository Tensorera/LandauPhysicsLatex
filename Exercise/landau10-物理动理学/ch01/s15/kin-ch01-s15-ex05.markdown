## 题面

> [中文第 10 卷 · §15 · 第 5 题 · 原书 PDF 第 70 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex) / [英文第 10 卷 · §15 · 第 5 题 · 原书 PDF 第 72 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch01-ex-s15-problems.tex)

沿用题 4 的完全适应条件。物体表面温度为 $T_1$，入射稀薄气体温度为 $T_2$，两者接近共同参考温度 $T$，并允许气体相对表面有小的法向漂移。求输运系数 $\beta$ 和 $\gamma$ 的完全适应值 $\beta_0$ 和 $\gamma_0$。取指向物体内部为法向正方向，$\gamma_0$ 是固定入射气体状态时，向内法向力每单位面积对壁温的响应系数。$\beta_0$ 是从气体传给表面的热流对向内法向漂移速度的响应系数。取 $k_{\mathrm B}=1$。

## 解答

### 解题思路

求 $\gamma_0$ 时，保持分子通量不变，计算升高壁温会使逸出分子的反冲增大多少。求 $\beta_0$ 时，略微改变入射气体的法向速度，同时计入逸出分子数随入射通量的变化。

### 壁温对法向力的影响

在参考状态，入射分子的法向动量通量为

$$
\int_{u>0}mu^2 f_0(\boldsymbol v)\,\mathrm d^3v=\frac{P}{2},
$$

其中 $u$ 为向内的法向速度，$f_0$ 为按速度归一化的静止麦克斯韦分布，$P$ 为气体压强。由题 4 的 $\nu=P/\sqrt{2\pi mT}$，每个入射分子的平均法向动量大小为

$$
\frac{P}{2\nu}=\sqrt{\frac{\pi mT}{2}}.
$$

完全适应的逸出分子在壁温 $T_1$ 下带走大小为 $\nu\sqrt{\pi mT_1/2}$ 的法向动量通量，方向朝外，因而对壁面的反冲朝内。保持入射状态及 $\nu$ 不变，在 $T_1=T_2=T$ 处求导，得到

$$
\boxed{\gamma_0
=\nu\left.\frac{\mathrm d}{\mathrm dT_1}\sqrt{\frac{\pi mT_1}{2}}\right|_{T_1=T}
=\frac{P}{4T}.}
$$

所以在固定气体温度时，温差 $T_2-T_1$ 给向内法向力带来的改变量为 $-\gamma_0(T_2-T_1)$。

### 法向漂移对热流的影响

令壁温和气体温度均为 $T$，并设气体有小的向内漂移速度 $U$。入射速度分布的一阶改变量为

$$
\Delta f=\frac{mUu}{T}f_0.
$$

因此入射粒子通量的改变量为

$$
\Delta\nu=\frac{mU}{T}\int_{u>0}u^2f_0\,\mathrm d^3v
=\frac{nU}{2},
\qquad n=\frac{P}{T}.
$$

入射能流的一阶改变量也按 $u^2 f_0$ 加权。在这一权重下，法向平动能的平均值为 $3T/2$，因为四阶与二阶高斯矩之比为 $3T/m$。两个切向自由度合计仍贡献 $T$，故入射能流增加 $\Delta\nu(\bar\varepsilon_{\rm int}+5T/2)$。逸出能流增加 $\Delta\nu(\bar\varepsilon_{\rm int}+2T)$。相减后

$$
\Delta q=\frac{T}{2}\Delta\nu=\frac{P}{4}U,
\qquad
\boxed{\beta_0=\frac{P}{4}=T\gamma_0.}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The normal component of the momentum contributed per unit time by the molecules striking unit area of the surface of the body is half the gas pressure. Expressing the pressure in terms of $\nu$ , we have

$$
{ } _ { 2 } ^ { 1 } P = \nu \sqrt { ( { } _ { 2 } ^ { 1 } \pi m T ) } .
$$

The difference between the values of this quantity at the temperature $T_{1}$ and $T_{2}$ for the same $\nu$ gives the additional force $F_{n}$ caused by the temperature difference. If $T_{2} - T_{1}$ is small, we find

$$
\gamma_ {0} = P / 4 T.
$$

For $\beta$ , in accordance with (15.6), $\beta_0 = P / 4$ .

---
