## 题面

> [中文第 8 卷 · §12 · 第 2 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex) / [英文第 8 卷 · §12 · 第 2 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s12-problems.tex)

一块各向同性介电薄板的两个表面平行，电场垂直于板面。求两面之间的电势差 $\varphi$ 保持不变时的热容量 $\mathcal C_\varphi$，与法向电位移 $D$ 保持不变时的热容量 $\mathcal C_D$ 之差。两种情况下外压强 $P$ 均保持不变。

可用平板电容器实现这两种电学条件。恒定电动势的电源可保持板两面间的电压，极板面积固定的开路电容器以恒定的极板电荷维持 $D$。

## 解答

### 解题思路

两种热容量都由薄板的熵对温度求导，区别在于升温时 $D$ 如何变化。先从 $\varphi=Dl/\varepsilon$ 求出定电压下 $D$ 的温度导数，再乘以熵对 $D$ 的偏导数。

### 薄板的熵与定电压条件

取高斯单位制。薄板处于真空中，采用忽略边缘场的平板近似。若 $E_0$ 为真空一侧的外场大小，$E$ 为板内场大小，由法向电位移连续得 $D=E_0=\varepsilon E$。设 $V$ 为薄板体积，$l$ 为厚度，$\alpha$ 为无场定压体膨胀系数，记 $\varepsilon_T=(\partial\varepsilon/\partial T)_P$。代入垂直场薄板的退极化系数 $n=1$，其熵到电场二阶为

$$
S(P,T,D)=S_0(P,T)
+\frac{VD^2}{8\pi}
\left[\frac{\varepsilon-1}{\varepsilon}\alpha
+\frac{\varepsilon_T}{\varepsilon^2}\right].
$$

定电压条件为 $\varphi=El=Dl/\varepsilon$。按各向同性的均匀相似伸缩，$l\propto V^{1/3}$，所以无场时 $(\partial\ln l/\partial T)_P=\alpha/3$。英文材料中间两处的指数 $1/2$ 与三维相似伸缩及其末式中的 $\alpha/3$ 矛盾，这里取 $1/3$。对定电压条件求导，保留到 $D$ 的一次阶，得

$$
0=\frac{1}{D}\left(\frac{\partial D}{\partial T}\right)_{P,\varphi}
+\frac{\alpha}{3}-\frac{\varepsilon_T}{\varepsilon},
\qquad
\left(\frac{\partial D}{\partial T}\right)_{P,\varphi}
=D\left(\frac{\varepsilon_T}{\varepsilon}-\frac{\alpha}{3}\right).
$$

这里取无场的厚度和介电常量温度导数即可。电致伸缩引起的修正要到热容量差的 $D^4$ 阶才有贡献。

### 热容量之差

在同一 $P,T,D$ 状态下比较两条约束路径。由热容量的定义和链式法则，

$$
\mathcal C_\varphi-\mathcal C_D
=T\left[
\left(\frac{\partial S}{\partial T}\right)_{P,\varphi}
-\left(\frac{\partial S}{\partial T}\right)_{P,D}
\right]
=T\left(\frac{\partial S}{\partial D}\right)_{P,T}
\left(\frac{\partial D}{\partial T}\right)_{P,\varphi}.
$$

将熵式对 $D$ 求导并代入，得到最低阶结果

$$
\boxed{
\mathcal C_\varphi-\mathcal C_D
=\frac{TVE_0^2}{4\pi\varepsilon}
\left[(\varepsilon-1)\alpha+\frac{1}{\varepsilon}
\left(\frac{\partial\varepsilon}{\partial T}\right)_P\right]
\left[\frac{1}{\varepsilon}
\left(\frac{\partial\varepsilon}{\partial T}\right)_P-\frac{\alpha}{3}\right].
}
$$

当 $\varepsilon_T/\varepsilon=\alpha/3$ 时，定电压升温所引起的介电常量和厚度的相对变化恰好抵消，$D$ 在这一阶保持不变，两种热容量相等。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. According to the results of Problem 1, the entropy of the disc is

$$
\mathcal {S} = - \left(\frac {\partial \mathcal {G p}}{\partial T}\right) _ {P, \mathfrak {E}} = \mathcal {S} _ {0} (P, T) + \frac {V \mathfrak {E} ^ {2}}{8 \pi} \left[ \frac {\varepsilon - 1}{\varepsilon} \alpha + \frac {1}{\varepsilon^ {2}} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} \right].
$$

The induction inside the disc is the same as the external field: $D = \mathfrak{E}$ . Hence, to calculate the heat capacity $\mathcal{C}_D$ , we must differentiate $\mathcal{S}$ for constant $\mathfrak{E}$ . The potential difference between the faces of the disc is $\phi = EI = \mathfrak{E}l / \varepsilon$ , where $l$ is its thickness. For a uniform compression or expansion of a body, $l$ is proportional to $V^{\frac{1}{2}}$ . Hence, to calculate the heat capacity $\mathcal{C}_{\phi}$ , we must differentiate $\mathcal{S}$ for constant $\mathfrak{E}V^{\frac{1}{2}} / \varepsilon$ . The required difference is found to be

$$
\mathcal {C} _ {\phi} - \mathcal {C} _ {D} = \frac {T V ^ {\prime} \mathfrak {E} ^ {2}}{4 \pi \varepsilon} \left[ (\varepsilon - 1) \alpha + \frac {1}{\varepsilon} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} \right] \left[ \frac {1}{\varepsilon} \left(\frac {\partial \varepsilon}{\partial T}\right) _ {P} - \frac {1}{3} \alpha \right].
$$

<!-- Source footnote, PDF p. 67 -->
$^{\dagger}$ $C_{\phi}$ is the heat capacity of a disc between the plates of a plane capacitor in circuit with a constant e.m.f. In an unconnected capacitor with constant charges on the plates, the heat capacity of the disc is $C_{D}$ .

---
