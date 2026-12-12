## 题面

> [中文第 10 卷 · §59 · 第 1 题 · 原书 PDF 第 250 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch05-ex-s59-problems.tex)

磁旋电子等离子体处于空间均匀、随时间变化的电场中，$k=0$。在洛伦兹近似下，计入电子—离子碰撞，求电容率张量。采用高斯单位制，温度以能量为单位。

## 解答

### 解题思路

均匀电场只激发电子角分布的一阶谐波。对每个速率分别求解，平行分量只受碰撞弛豫，横向两个分量还会被磁场耦合，最后再取速度平均。

### 求解平行与横向分布扰动

设背景磁场为 $B\boldsymbol b$，$\boldsymbol b=\hat{\boldsymbol z}$，$\omega_{B\mathrm e}=eB/(mc)>0$，扰动按 $e^{-\mathrm i\omega t}$ 变化。记 $T$ 为电子温度，$f_0$ 为麦克斯韦分布，$\nu(v)=\nu_{\mathrm{ei}}(v)$ 为电子—离子输运碰撞频率。洛伦兹碰撞算子作用在一阶角谐波上给出 $-\nu(v)\delta f$。因此

$$
\left[\nu(v)-\mathrm i\omega+\omega_{B\mathrm e}\partial_\varphi\right]\delta f
=-\frac{e}{T}f_0\,\boldsymbol v\cdot\boldsymbol E.
$$

令 $W(v)=\omega+\mathrm i\nu(v)$。平行驱动项与回旋相位无关，所以

$$
\delta f_\parallel
=-\frac{\mathrm i e f_0}{T}\frac{v_zE_z}{W}.
$$

对横向场令 $U=\boldsymbol v\cdot\boldsymbol E_\perp$、$V=\boldsymbol v\cdot(\boldsymbol E_\perp\times\boldsymbol b)$。因为 $\partial_\varphi U=V$、$\partial_\varphi V=-U$，代入 $\delta f_\perp=g_1 U+g_2 V$ 后得到

$$
-\mathrm i Wg_1-\omega_{B\mathrm e}g_2=-ef_0/T,\qquad
\omega_{B\mathrm e}g_1-\mathrm i Wg_2=0.
$$

解得

$$
\delta f_\perp
=-\frac{\mathrm i e f_0}{T}
\frac{WU-\mathrm i\omega_{B\mathrm e}V}{W^2-\omega_{B\mathrm e}^2}.
$$

### 对任意碰撞频率取电流矩

定义麦克斯韦加权平均

$$
\langle A\rangle_w
=\frac{\int v^2 f_0 A\,d^3p}{\int v^2 f_0\,d^3p},
\qquad
\int v^2 f_0\,d^3p=\frac{3N_{\mathrm e}T}{m}.
$$

由 $j_\alpha=-e\int v_\alpha\delta f\,d^3p$ 以及 $P_\alpha=j_\alpha/(-\mathrm i\omega)$，作角平均得到

$$
\begin{aligned}
\varepsilon_{zz}
&=1-\frac{\Omega_{\mathrm e}^2}{\omega}\left\langle\frac1W\right\rangle_w,\\
\varepsilon_{xx}=\varepsilon_{yy}
&=1-\frac{\Omega_{\mathrm e}^2}{\omega}
  \left\langle\frac{W}{W^2-\omega_{B\mathrm e}^2}\right\rangle_w,\\
\varepsilon_{xy}=-\varepsilon_{yx}
&=\frac{\mathrm i\Omega_{\mathrm e}^2}{\omega}
  \left\langle\frac{\omega_{B\mathrm e}}{W^2-\omega_{B\mathrm e}^2}\right\rangle_w,\\
\varepsilon_{xz}=\varepsilon_{zx}=\varepsilon_{yz}=\varepsilon_{zy}&=0,
\qquad \Omega_{\mathrm e}^2=\frac{4\pi e^2N_{\mathrm e}}m.
\end{aligned}
$$

可见平行响应与磁场无关。把 $W/(W^2-\omega_{B\mathrm e}^2)$ 分解为两个简单分式，横向响应的两个圆偏振分别具有分母 $W-\omega_{B\mathrm e}$ 和 $W+\omega_{B\mathrm e}$。

### 弱碰撞展开

设 $\boldsymbol\varepsilon^{(0)}$ 是无碰撞张量。碰撞使电流响应中的频率变为 $W=\omega+\mathrm i\nu(v)$，而由电流换算极化时使用外场频率 $\omega$。因此对频率作一阶展开后，

$$
\boxed{
\varepsilon_{\alpha\beta}
=\varepsilon_{\alpha\beta}^{(0)}
+\frac{\mathrm i\bar\nu}{\omega}\frac{d}{d\omega}
 \left[\omega\bigl(\varepsilon_{\alpha\beta}^{(0)}
                  -\delta_{\alpha\beta}\bigr)\right],
\qquad \bar\nu=\langle\nu\rangle_w
}.
$$

横向展开要求 $|\omega\pm\omega_{B\mathrm e}|$ 大于热电子的典型碰撞频率，平行展开则要求 $|\omega|$ 大于该频率。用库仑对数近似，

$$
\nu(v)=\frac{4\pi z^2e^4N_{\mathrm i}L_{\mathrm e}}{m^2v^3},\qquad
\bar\nu
=\frac{4\pi z^2e^4N_{\mathrm i}L_{\mathrm e}}{m^2}
 \frac{\langle v^{-1}\rangle}{\langle v^2\rangle}
=\frac{4\sqrt{2\pi}}{3}
\frac{ze^4N_{\mathrm e}L_{\mathrm e}}{\sqrt m\,T^{3/2}}.
$$

这里用了 $\langle v^{-1}\rangle=\sqrt{2m/(\pi T)}$、$\langle v^2\rangle=3T/m$ 和 $N_{\mathrm e}=zN_{\mathrm i}$。所给式（4）的系数少了 $1/3$，它来自这两个麦克斯韦矩之比。以平行分量为例，一阶修正为 $\operatorname{Im}\varepsilon_{zz}=\Omega_{\mathrm e}^2\bar\nu/\omega^3$，在正频率下对应正的碰撞吸收。

一阶电流修正也适用于保留电子—电子碰撞的情形。无碰撞扰动是漂移麦克斯韦分布的一阶项，电子—电子碰撞算子作用在这一项上为零，因而一阶碰撞源仍只来自电子—离子碰撞。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解:如在本节开头注意到的,如果均匀电场 E 平行于磁场 B(沿 z 轴),则后者一般不出现在动理方程中. 因此分量 $\varepsilon_{xz}, \varepsilon_{yz}, \varepsilon_{zz}$ 不依赖于 B[同时 $\varepsilon_{xz} = \varepsilon_{yz} = 0$ . 而 $\varepsilon_{zz}$ 由公式(44.7)给出]. 为了求出其它分量可以认为 $E \perp B$ .

我们寻求电子分布函数的下列形式的校正：

$$
\delta f _ {e} = (\boldsymbol {v} \cdot \boldsymbol {E}) g _ {1} (v) + (\boldsymbol {v} \cdot [ \boldsymbol {E} \times \boldsymbol {b} ]) g _ {2} (v).\tag{1}
$$

对于这种类型函数(比较231页的脚注)的碰撞积分

$$
C _ {\mathrm{ei}} (f _ {\mathrm{e}}) = - \nu_ {\mathrm{ei}} (v) \delta f _ {\mathrm{e}},
$$

因此动理方程是

$$
\begin{array}{r l} \left(\nu_ {\mathrm{ei}} (v) - \mathrm{i} \omega\right) \delta f _ {e} - \frac {e}{c} (\boldsymbol {v} \times \boldsymbol {B}) \cdot \frac {\partial \delta f _ {e}}{\partial \boldsymbol {p}} & = e \boldsymbol {E} \cdot \frac {\partial f _ {0 e}}{\partial \boldsymbol {p}} = \\ & = - \frac {e}{T} \boldsymbol {v} \cdot E f _ {0 e}. \end{array}\tag{2}
$$

它与无碰撞方程的差别仅在于用 $\omega + \mathrm{i}\nu_{\mathrm{ei}}(v)$ 代替 $\omega$ 。将(1)代入(2)导致对于 $g_1$ 和 $g_2$ 的两个代数方程，求解此方程得到

$$
\delta f _ {\mathrm{e}} = \frac {- \mathrm{i} e (\omega + \mathrm{i} \nu_ {\mathrm{ei}} (v)) f _ {0 \mathrm{e}}}{T [ (\omega + \mathrm{i} \nu_ {\mathrm{ei}} (v)) ^ {2} - \omega_ {B \mathrm{e}} ^ {2} ]} \left(\boldsymbol {v} - \frac {\mathrm{i} \omega_ {B \mathrm{e}} [ \boldsymbol {b} \times \boldsymbol {v} ]}{\omega + \mathrm{i} \nu_ {\mathrm{ei}} (v)}\right) \cdot E \equiv g \cdot E\tag{3}
$$

电容率张量是

$$
\varepsilon_ {\alpha \beta} = \delta_ {\alpha \beta} + \frac {4 \pi e}{\mathrm{i} \omega} \int v _ {\alpha} g _ {\beta} \mathrm{d} ^ {3} p.
$$

让我们写出当碰撞可以认为是小微扰时,即对于频率

$$
\left| \omega \pm \omega_ {B e} \right| > > \nu_ {e i}
$$

情况下的最后结果. 在这种情况下可以令

$$
\boldsymbol {g} = \boldsymbol {g} _ {0} + \mathrm{i} \nu_ {\mathrm{ei}} (v) \frac {\partial \boldsymbol {g} _ {0}}{\partial \omega},
$$

其中 $\pmb{g}_0$ 是 $\nu_{\mathrm{ei}}(v) = 0$ 时的函数 $\pmb{g}$ . 于是

$$
\varepsilon_ {\alpha \beta} = \varepsilon_ {\alpha \beta} ^ {(0)} + \mathrm{i} \frac {4 \sqrt {2 \pi} z e ^ {4} L _ {\mathrm{e}} N _ {\mathrm{e}}}{m ^ {1 / 2} T ^ {3 / 2} \omega} \frac {\mathrm{d}}{\mathrm{d} \omega} \left[ \left(\varepsilon_ {\alpha \beta} ^ {(0)} - \delta_ {\alpha \beta}\right) \omega \right].\tag{4}
$$

其中 $\varepsilon_{\alpha \beta}^{(0)}$ 是不考虑碰撞时的电容率张量。这个公式[根据对(44.9)的同样理由]不仅在洛伦兹等离体情况下有效，而且对具有任何 $z$ 的等离体也是有效的。

---
