## 题面

> [中文第 8 卷 · §43 · 第 3 题 · 原书 PDF 第 210 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex) / [英文第 8 卷 · §43 · 第 3 题 · 原书 PDF 第 165 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch05-ex-s43-problems.tex)

在与第 2 题相同的立方铁磁晶体中，易磁化方向沿晶体的三条棱。两侧磁畴分别沿 $[001]$ 和 $[010]$，即 $+z$ 和 $+y$ 方向磁化。求下列两种 $90^\circ$ 畴壁的表面张力。

(a) 畴壁平行于 $(100)$ 面。

(b) 畴壁平行于 $(011)$ 面。图 22 中，$x$ 轴垂直图面，箭头表示由 $\eta=0$ 平面隔开的两磁畴的磁化方向，$\eta$ 轴为壁面法向。

（С. В. 翁索夫斯基，1944；L. 奈尔，1944。）

在这种立方晶体中，两个磁畴都沿易磁化方向磁化，都是稳定相，因此 $90^\circ$ 畴壁是真正的相界面。单轴晶体的情形见 §44 的第 2 个脚注。

## 解答

### 解题思路

比较两侧磁化在壁面法向的投影。为了在过渡层内避免磁极，法向分量应沿整个剖面保持常数。这一条件在 (a) 中给出壁面内的一段圆弧，在 (b) 中给出绕法向轴的半个圆锥，再分别沿两条路径积分求壁能。

### (a) 平行于 $(100)$ 面

忽略两种壁中的磁弹能。记 $M$ 为磁化强度的大小，$\alpha$ 和 $\beta$ 分别为交换能和立方各向异性能系数。以下以 $\sigma$ 表示单位面积的超额自由能，以 $\Delta=\sigma/M^2$ 表示题给公式使用的归一化值。

壁面法向为 $x$，两侧均有 $m_x=0$。取 $\mathbf m=(0,\sin\theta,\cos\theta)$，令 $\theta$ 从 $0$ 增至 $\pi/2$，则磁化从 $+z$ 转到 $+y$。相应的能量密度为

$$
U_{\mathrm{ex}}=\frac{\alpha M^2}{2}\theta'^2,\qquad
U_{\mathrm{an}}=\frac{\beta M^2}{2}\sin^2\theta\cos^2\theta,
$$

其中撇号表示对 $x$ 求导。一维自由能没有显式的 $x$ 依赖，且在两端 $U_{\mathrm{ex}}=U_{\mathrm{an}}=0$，故第一积分给出 $U_{\mathrm{ex}}=U_{\mathrm{an}}$。在本题的转角范围内取正根：

$$
\frac{\mathrm d\theta}{\sin\theta\cos\theta}
=\sqrt{\frac{\beta}{\alpha}}\,\mathrm dx.
$$

左端为 $\mathrm d\ln(\tan\theta)$，以 $\theta=\pi/4$ 处为 $x=0$，得

$$
\tan\theta=\exp\bigl(\sqrt{\beta/\alpha}\,x\bigr).
$$

用第一积分把壁能中的 $\mathrm dx$ 换成 $\mathrm d\theta$，得到

$$
\boxed{
\Delta_{(100)}^{90^\circ}
=\sqrt{\alpha\beta}\int_0^{\pi/2}\sin\theta\cos\theta\,\mathrm d\theta
=\frac12\sqrt{\alpha\beta}.
}
$$

它等于同一近似下 $(100)$ 取向 $180^\circ$ 壁的能量下限的一半。

### (b) 平行于 $(011)$ 面

按图 22 取

$$
\mathbf e_\eta=\frac{\mathbf e_y+\mathbf e_z}{\sqrt2},
\qquad
\mathbf e_\zeta=\frac{\mathbf e_z-\mathbf e_y}{\sqrt2}.
$$

磁化只随 $\eta$ 变化。两侧磁畴在法向上都有 $m_\eta=1/\sqrt2$。沿剖面保持这个值，就有 $M_\eta=M/\sqrt2$ 和 $\nabla\cdot\mathbf M=\mathrm dM_\eta/\mathrm d\eta=0$。题给材料中 $1/\sqrt2$ 是单位磁化矢量的分量。这里采用磁静力能主导法向偏转代价的近似。

磁化在 $x\zeta$ 平面内的投影长度为 $M/\sqrt2$。令投影与 $+\zeta$ 轴的夹角 $\varphi$ 从 $0$ 变到 $\pi$，则磁化在以 $\eta$ 轴为轴线的圆锥上转过半周，有

$$
\begin{aligned}
m_\eta&=\frac1{\sqrt2},&
m_\zeta&=\frac{\cos\varphi}{\sqrt2},&
m_x&=\frac{\sin\varphi}{\sqrt2},\\
m_y&=\frac{1-\cos\varphi}{2},&
m_z&=\frac{1+\cos\varphi}{2}.
\end{aligned}
$$

沿路径有 $|\mathrm d\mathbf m/\mathrm d\eta|^2=\varphi'^2/2$。又因

$$
m_x^2(m_y^2+m_z^2)=\frac12\sin^2\varphi-\frac14\sin^4\varphi,
\qquad
m_y^2m_z^2=\frac1{16}\sin^4\varphi,
$$

代入立方各向异性能即得

$$
U_{\mathrm{ex}}=\frac{\alpha M^2}{4}\varphi'^2,\qquad
U_{\mathrm{an}}=\frac{\beta M^2}{4}
\left(\sin^2\varphi-\frac38\sin^4\varphi\right),
$$

其中撇号表示对 $\eta$ 求导。第一积分仍给出 $U_{\mathrm{ex}}=U_{\mathrm{an}}$，因此

$$
\begin{aligned}
\Delta_{(011)}^{90^\circ}
&=\frac{\sqrt{\alpha\beta}}{2}
\int_0^\pi \sin\varphi\sqrt{1-\frac38\sin^2\varphi}\,\mathrm d\varphi\\
&=\frac{\sqrt{\alpha\beta}}{\sqrt8}\int_0^1\sqrt{5+3t^2}\,\mathrm dt,
\qquad t=\cos\varphi.
\end{aligned}
$$

第二行用到了被积函数关于 $t=0$ 的偶对称性。积分原函数为

$$
\frac{t}{2}\sqrt{5+3t^2}
+\frac{5}{2\sqrt3}\operatorname{arsinh}\!\left(\sqrt{\frac35}\,t\right).
$$

取 $0$ 到 $1$ 的端点，得到

$$
\boxed{
\Delta_{(011)}^{90^\circ}
=\frac{\sqrt{\alpha\beta}}{2}\left[
1+\frac{5}{2\sqrt6}\operatorname{arsinh}\sqrt{\frac35}
\right]
\simeq 1.73\,\frac{\sqrt{\alpha\beta}}{2}.
}
$$

题给解答将此壁标成 $(110)$，它与 $(011)$ 属于同一立方晶面族。这里的下标依题设固定的晶轴和畴磁化方向写作 $(011)$。积分中的常数项和二次项分别为 $5$ 和 $3t^2$，所以反双曲正弦的自变量是 $\sqrt{3/5}$。两小问的实际单位面积自由能为 $\sigma=M^2\Delta$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In both cases, the magnetoelastic energy may be neglected. (a) Here, the case of magnetoelectric energy is (a) Here the vector M remains in the wall (yz) plane as it rotates. The only difference from Problem 1(a) lies in the boundary conditions:

$$
\theta (- \infty) = 0, \quad \theta (+ \infty) = \frac {1}{2} \pi , \quad \theta^ {\prime} (\pm \infty) = 0.
$$

The wall structure is given by the solution

$$
\tan \theta = \exp \sqrt {(\beta / \alpha) x},
$$

<!-- Source PDF p. 166 -->

and the surface tension is

$$
\Delta_ {(1 0 0)} ^ {9 0} = \frac {1}{2} \sqrt {(\alpha \beta)},
$$

half the value for a 180-degree wall.

(b) Together with the crystallographic $x$ , $y$ , $z$ axes, we use axes $x$ , $\eta$ , $\zeta$ as shown in Fig. 22: the $x$ -axis is perpendicular to the plane of the diagram, and the arrows show the directions of M in domains separated by the plane $\eta = 0$ . In the transition layer, M rotates over half a circular cone with its axis along the $\eta$ -axis; $M_{\eta} = \text{constant} = 1/\sqrt{2}$ , so that $\text{div} \text{M} = M_{\eta}' = 0$ , as it should be (the prime denotes differentiation with respect to $\eta$ ). Let $\phi$ denote the angle between the projection of M on the $x$ -plane and the $\zeta$ -axis; $\phi$ varies from 0 to $\pi$ . Then $m_{\eta} = 1/\sqrt{2}$ , $m_{\eta} = (1/\sqrt{2})$ cos $\phi$ , $m_{\eta} = (1/\sqrt{2})$ sin $\phi$ , $m_{\eta} = \frac{1}{2}(1 - \cos \phi)$ , $m_{z} = \frac{1}{2}(1 + \cos \phi)$ . The nonuniformity and anisotropy energies are

$$
U _ {\mathrm{non-u}} = \frac {1}{4} \alpha M ^ {2} \phi^ {\prime 2}, U _ {\mathrm{ariso}} = \frac {1}{4} \beta M ^ {2} (\sin^ {2} \phi - \frac {3}{8} \sin^ {4} \phi).
$$

<!-- Source figure: PDF p. 166, v08_0161_0320, block 122, bbox [437, 266, 682, 437] -->
FIG. 22

The surface tension is

$$
\begin{array}{r l} \Delta_ {(1 1 0)} ^ {9 (r)} & = \frac {1}{4} \sqrt {(\alpha \beta)}. 2 \int_ {0} ^ {\pi} \sin \theta [ 1 - \frac {3}{8} \sin^ {2} \theta ] ^ {\frac {1}{2}} d \theta \\ & = \frac {1}{2} \sqrt {(\alpha \beta)} \left[ 1 + \frac {5}{2 \sqrt {6}} \sinh^ {- 1} \sqrt {\frac {2}{5}} \right] \\ & = 1. 7 3 \times \frac {1}{2} \sqrt {(\alpha \beta)}. \end{array}
$$

<!-- Source footnote, PDF p. 165 -->
§ In a cubic crystal (unlike a uniaxial one; see the second footnote to §44), a 90-degree wall is a true phase boundary, since both domains are stable phases and each is magnetized in one of the easy directions.

---
