## 题面

> [中文第 1 卷 · §5 · 第 2 题 · 原书 PDF 第 23 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex) / [英文第 1 卷 · §5 · 第 2 题 · 原书 PDF 第 38 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch01-ex-s05-problems.tex)

在重力加速度大小为 $g$ 的均匀重力场中，求图 2 所示系统的拉格朗日函数。平面摆的摆球质量为 $m_2$，摆长为 $l$。悬挂点处有一个质量为 $m_1$ 的质点，可沿摆的运动平面内的一条水平直线运动。

![原书图 2](<../../../../ConvertedLatex(CN)/01Mechanics/images/p0023-0074.jpg>)

## 解答

### 解题思路

把悬挂点的水平位置和摆角作为两个广义坐标。摆球的绝对速度等于悬挂点的速度加上摆球相对悬挂点的速度，两者的水平分量在动能中产生交叉项。

### 用悬挂点的位置和摆角表示拉格朗日函数

令 $x$ 为悬挂点的水平坐标，取其运动直线为 $y=0$，竖直向下为 $y$ 轴正向。令 $\varphi$ 从竖直向下方向朝 $x$ 轴正向量起。摆球的坐标和速度为

$$
\begin{aligned}
(x_2,y_2)&=(x+l\sin\varphi,\ l\cos\varphi),\\
(\dot x_2,\dot y_2)&=(\dot x+l\dot\varphi\cos\varphi,\ -l\dot\varphi\sin\varphi).
\end{aligned}
$$

将速度分量平方相加，用 $\sin^2\varphi+\cos^2\varphi=1$ 合并两项，再加上 $m_1$ 的水平运动动能，得

$$
T=\frac{m_1}{2}\dot x^2+
\frac{m_2}{2}\left(\dot x^2+2l\dot x\dot\varphi\cos\varphi+l^2\dot\varphi^2\right).
$$

以悬挂点所在直线的高度为势能零点，$m_1$ 的势能为零，摆球的势能为 $U=-m_2gl\cos\varphi$。因此

$$
\boxed{
L=\frac{m_1+m_2}{2}\dot x^2+
\frac{m_2}{2}l^2\dot\varphi^2+
m_2l\dot x\dot\varphi\cos\varphi+
m_2gl\cos\varphi .
}
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Using the co-ordinate $x$ of $m_1$ and the angle $\phi$ between the string and the vertical, we have

$$
L = \frac {1}{2} (m _ {1} + m _ {2}) \dot {x} ^ {2} + \frac {1}{2} m _ {2} (l ^ {2} \dot {\phi} ^ {2} + 2 l \dot {x} \dot {\phi} \cos \phi) + m _ {2} g l \cos \phi .
$$

[Source: Mechanics, §5, Problem 2, English PDF p. 38.]

---
