## 题面

> [中文第 1 卷 · §32 · 第 10 题 · 原书 PDF 第 122 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex) / [英文第 1 卷 · §32 · 第 10 题 · 原书 PDF 第 132 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch06-ex-s32-problems.tex)

均质椭球绕自身的对称轴 $AB$ 旋转，同时 $AB$ 本身又绕过椭球中心的固定直线 $CD$ 转动。与第 9 题不同，$AB$ 与 $CD$ 不垂直。试求椭球的动能（图 45）。

![原书图 45](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0122-1991.jpg>)

## 解答

### 解题思路

倾斜的 $CD$ 使进动角速度在 $AB$ 上也有分量，须先把它与绕 $AB$ 的相对自转角速度相加。椭球关于 $AB$ 轴对称，因此只需求横向角速度的大小。

### 轴向与横向的角速度

取 $x_3$ 沿 $AB$，设 $AB$、$CD$ 的正向单位矢量为 $\mathbf e_3,\mathbf e_{CD}$。用 $\alpha$ 表示 $CD$ 相对垂直于 $AB$ 的平面的有向倾角，即 $\mathbf e_{CD}\cdot\mathbf e_3=\sin\alpha$。两轴的夹角在运动中保持固定。设 $\theta$ 为绕 $CD$ 的转角，$\varphi$ 为相对随 $AB$ 转动的参考系绕 $AB$ 的转角。则

$$
\boldsymbol\Omega=\dot\theta\,\mathbf e_{CD}+\dot\varphi\,\mathbf e_3,
$$

$$
\Omega_3=\dot\varphi+\dot\theta\sin\alpha,\qquad
|\boldsymbol\Omega_\perp|^2
=\dot\theta^2(1-\sin^2\alpha)=\dot\theta^2\cos^2\alpha.
$$

质心固定于两轴的交点。由于轴对称性，任意过质心且垂直于 $AB$ 的两条互相垂直的主轴都有相同的转动惯量 $I_1=I_2$。记轴向转动惯量为 $I_3$，则

$$
\boxed{
T=\frac{I_1}{2}\dot\theta^2\cos^2\alpha
+\frac{I_3}{2}\left(\dot\varphi+\dot\theta\sin\alpha\right)^2
}.
$$

当 $CD\perp AB$ 时，$\alpha=0$，上式回到第 9 题在 $I_1=I_2$ 时的结果。若用两轴的夹角 $\beta$ 表示同一结果，则轴向投影因子 $\sin\alpha$ 写成 $\cos\beta$，横向因子 $\cos^2\alpha$ 写成 $\sin^2\beta$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The components of $\Omega$ along the axis $AB$ and the other two principal axes of inertia, which are perpendicular to $AB$ but otherwise arbitrary, are $\theta$ cos $\alpha$ cos $\phi$ , $\theta$ cos $\alpha \times \sin \phi$ , $\phi + \theta$ sin $\alpha$ . The kinetic energy is $T = \frac{1}{2} I_1 \theta^2 \cos^2 \alpha + \frac{1}{2} I_3 (\phi + \theta) \sin \alpha)^2$ .

[Source: Mechanics, §32, Problem 10, English PDF p. 132.]

---
