## 题面

> [中文第 1 卷 · §21 · 第 5 题 · 原书 PDF 第 76 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex) / [英文第 1 卷 · §21 · 第 5 题 · 原书 PDF 第 88 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s21-problems.tex)

试求 §5 图2所示摆的小振动角频率。悬挂点连同质量为 $m_1$ 的支座可沿水平方向自由运动，摆球的质量为 $m_2$，摆长为 $l$，重力加速度为 $g$。

## 解答

### 解题思路

支座会随摆球的运动而移动，因而要在动能中同时计入两者的速度。利用水平动量守恒消去支座速度，再与重力势能的二次项一起确定摆角的运动。

### 消去支座的水平运动

设支座的水平坐标为 $X$，摆角 $\varphi$ 从竖直向下方向量起。摆球的坐标为 $(X+l\sin\varphi,-l\cos\varphi)$，所以总动能为

$$
T=\frac12(m_1+m_2)\dot X^2
+m_2l\cos\varphi\,\dot X\dot\varphi
+\frac12m_2l^2\dot\varphi^2.
$$

系统没有水平外力，水平总动量守恒。可在水平质心静止的惯性系中求频率，因为水平匀速平移不改变摆角。于是

$$
(m_1+m_2)\dot X+m_2l\cos\varphi\,\dot\varphi=0.
$$

代回动能并在 $\varphi=0$ 附近保留二次项，得到

$$
T=\frac12l^2\left(m_2-\frac{m_2^2\cos^2\varphi}{m_1+m_2}\right)\dot\varphi^2
\simeq\frac12\frac{m_1m_2l^2}{m_1+m_2}\dot\varphi^2.
$$

### 摆角方程与频率

以摆球最低点为势能零点，有 $U=m_2gl(1-\cos\varphi)\simeq m_2gl\varphi^2/2$。据此得到线性化方程

$$
\frac{m_1m_2l^2}{m_1+m_2}\ddot\varphi+m_2gl\varphi=0,
$$

从而

$$
\boxed{\omega=\sqrt{\frac{g(m_1+m_2)}{m_1l}}}.
$$

当 $m_1\to\infty$ 时，支座的运动趋于消失，角频率趋于固定悬点单摆的 $\sqrt{g/l}$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $\phi \ll 1$ the formula derived in §14, Problem 3, gives

$$
T = \frac {1}{2} m _ {1} m _ {2} l ^ {2} \phi^ {2} / (m _ {1} + m _ {2}), \qquad U = \frac {1}{2} m _ {2} g l \phi^ {2}.
$$

Hence

$$
\omega = \sqrt {[ g (m _ {1} + m _ {2}) / m _ {1} l ]}.
$$

[Source: Mechanics, §21, Problem 5, English PDF p. 88.]

---
