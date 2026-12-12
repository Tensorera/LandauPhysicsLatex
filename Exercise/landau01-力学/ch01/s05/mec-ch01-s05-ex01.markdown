## 题面

> [中文第 1 卷 · §5 · 第 1 题 · 原书 PDF 第 23 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex) / [英文第 1 卷 · §5 · 第 1 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex)

在重力加速度大小为 $g$ 的均匀重力场中，求图 1 所示平面双摆的拉格朗日函数。长为 $l_1$ 的绳从固定悬挂点连到质点 $m_1$，长为 $l_2$ 的绳从 $m_1$ 连到质点 $m_2$。两个质点在同一竖直平面内运动。

![原书图 1](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0023-0073.jpg>)

## 解答

### 解题思路

分别用两段绳相对竖直方向的角度描述双摆。下方质点的位置是两段绳的位移矢量之和，对这个和求时间导数再平方，就能得到两段运动之间的动能交叉项。

### 由位置求动能和势能

取悬挂点为原点，$x$ 轴水平向右，$y$ 轴竖直向下。令 $\varphi_1$ 和 $\varphi_2$ 分别为两段绳从竖直向下方向朝 $x$ 轴正向量起的有向角。两个质点的位置为

$$
\begin{aligned}
(x_1,y_1)&=(l_1\sin\varphi_1,\ l_1\cos\varphi_1),\\
(x_2,y_2)&=(x_1+l_2\sin\varphi_2,\ y_1+l_2\cos\varphi_2).
\end{aligned}
$$

上方质点以悬挂点为圆心运动，速率为 $l_1|\dot\varphi_1|$，所以 $T_1=\tfrac12m_1l_1^2\dot\varphi_1^2$。下方质点的速度为

$$
(\dot x_2,\dot y_2)
=l_1\dot\varphi_1(\cos\varphi_1,-\sin\varphi_1)
+l_2\dot\varphi_2(\cos\varphi_2,-\sin\varphi_2).
$$

两项的点积给出 $\cos\varphi_1\cos\varphi_2+\sin\varphi_1\sin\varphi_2=\cos(\varphi_1-\varphi_2)$，因此

$$
T_2=\frac{m_2}{2}
\left[
l_1^2\dot\varphi_1^2+l_2^2\dot\varphi_2^2
+2l_1l_2\dot\varphi_1\dot\varphi_2\cos(\varphi_1-\varphi_2)
\right].
$$

以悬挂点的高度为势能零点。由于 $y$ 轴向下，质量为 $m_i$ 的质点的重力势能为 $-m_i g y_i$。这里 $y_2$ 已经包含第一段绳的竖直投影，中文材料中 $U_2=-m_2g(y_1+y_2)$ 会把这段高度计入两次，应写成 $U_2=-m_2gy_2$。总势能为

$$
U=-(m_1+m_2)gl_1\cos\varphi_1-m_2gl_2\cos\varphi_2.
$$

代入 $L=T_1+T_2-U$，得到

$$
\boxed{
\begin{aligned}
L={}&\frac{m_1+m_2}{2}l_1^2\dot\varphi_1^2
+\frac{m_2}{2}l_2^2\dot\varphi_2^2\\
&+m_2l_1l_2\dot\varphi_1\dot\varphi_2\cos(\varphi_1-\varphi_2)\\
&+(m_1+m_2)gl_1\cos\varphi_1+m_2gl_2\cos\varphi_2 .
\end{aligned}}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. We take as co-ordinates the angles $\phi_{1}$ and $\phi_{2}$ which the strings $l_{1}$ and $l_{2}$ make with the vertical. Then we have, for the particle $m_{1}$ , $T_{1} = \frac{1}{2} m_{1} l_{1}^{2} \dot{\phi}_{1}^{2}$ , $U = -m_{1} g l_{1} \cos \phi_{1}$ . In order to find the kinetic energy of the second particle, we express its Cartesian co-ordinates $x_{2}, y_{2}$ (with the origin at the point of support and the $y$-axis vertically downwards) in terms of the angles $\phi_{1}$ and $\phi_{2}$: $x_{2} = l_{1} \sin \phi_{1} + l_{2} \sin \phi_{2}, y_{2} = l_{1} \cos \phi_{1} + l_{2} \cos \phi_{2}$ . Then we find

$$
\begin{array}{r l} {T _ {2} =} & {\frac {1}{2} m _ {2} (\dot {x} _ {2} ^ {2} + \dot {y} _ {2} ^ {2})} \\ & {= \frac {1}{2} m _ {2} [ l _ {1} ^ {2} \dot {\phi} _ {1} ^ {2} + l _ {2} ^ {2} \dot {\phi} _ {2} ^ {2} + 2 l _ {1} l _ {2} \cos (\phi_ {1} - \phi_ {2}) \dot {\phi} _ {1} \dot {\phi} _ {2} ].} \end{array}
$$

Finally

$L = \frac{1}{2} (m_1 + m_2) l_1^2 \dot{\phi}_1^2 + \frac{1}{2} m_2 l_2^2 \dot{\phi}_2^2 + m_2 l_1 l_2 \dot{\phi}_1 \dot{\phi}_2 \cos (\phi_1 - \phi_2) + (m_1 + m_2) gl_1 \cos \phi_1 + m_2 gl_2 \cos \phi_2.$

[Source: Mechanics, §5, Problem 1, English PDF p. 38.]

---
