## 题面

> [中文第 1 卷 · §23 · 第 3 题 · 原书 PDF 第 86 页 · TeX](../../../../ConvertedLatex%28CN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex) / [英文第 1 卷 · §23 · 第 3 题 · 原书 PDF 第 97 页 · TeX](../../../../ConvertedLatex%28EN%29/01Mechanics/chapters/ch05-ex-s23-problems.tex)

求质点在势能为 $U=kr^2/2$ 的有心力场中的运动轨道，其中 $r$ 是质点到力心的距离，$k>0$。这种系统称为空间振子。

## 解答

### 解题思路

回复力的各直角坐标分量都与相应坐标成正比。先在轨道平面内写出两个同频简谐振动，再消去它们共有的时间相位，就能得到轨道方程。

### 消去时间并判定轨道形状

设质点质量为 $m$。由 $\boldsymbol F=-k\boldsymbol r$ 得
$$
\ddot{\boldsymbol r}+\omega^2\boldsymbol r=0,
\qquad \omega=\sqrt{k/m}.
$$
解始终位于初始位置矢量和初始速度矢量张成的平面内，因为
$$
\boldsymbol r(t)=\boldsymbol r(0)\cos\omega t
+\frac{\dot{\boldsymbol r}(0)}{\omega}\sin\omega t.
$$
在该平面内取以力心为原点的直角坐标，写成
$$
x=a\cos\varphi,\qquad
y=b\cos(\varphi+\delta)
=b\bigl(\cos\delta\cos\varphi-\sin\delta\sin\varphi\bigr),
$$
其中 $a,b$ 为坐标振幅，$\varphi=\omega t+\alpha$，$\delta$ 为两坐标振动的相位差。当 $ab\sin\delta\ne0$ 时，
$$
\cos\varphi=\frac{x}{a},\qquad
\sin\varphi=\frac{(x/a)\cos\delta-y/b}{\sin\delta}.
$$
将二者平方相加，得到
$$
\frac{x^2}{a^2}+\frac{y^2}{b^2}
-\frac{2xy}{ab}\cos\delta=\sin^2\delta.
$$
左侧等于 $\bigl(x/a-(y/b)\cos\delta\bigr)^2+(y/b)^2\sin^2\delta$，是正定二次型。因此轨道是以力心为中心的椭圆，质点每隔 $2\pi/\omega$ 回到原来的位置和速度。

当 $\sin\delta=0$ 时，$y/b=\pm x/a$，质点沿穿过力心的线段往返。一个坐标振幅为零时也得到线段，两个振幅都为零时质点静止于力心。英文脚注中的 $r^3$ 与本题势能及线性回复力不符，此处的闭合轨道结论对应 $U=kr^2/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in any central field, the path lies in a plane, which we take as the xy-plane. The variation of each co-ordinate x, y is a simple oscillation with the same frequency $\omega = \sqrt{(k/m)}$ : $x = a \cos(\omega t + \alpha)$ , $y = b \cos(\omega t + \beta)$ , or $x = a \cos \phi$ , $y = b \cos(\phi + \delta) = b \cos \delta \cos \phi - b \sin \delta \sin \phi$ , where $\phi = \omega t + \alpha$ , $\delta = \beta - \alpha$ . Solving for $\cos \phi$ and $\sin \phi$ and equating the sum of their squares to unity, we find the equation of the path:

$$
\frac {x ^ {2}}{a ^ {2}} + \frac {y ^ {2}}{b ^ {2}} - \frac {2 x y}{a b} \cos \delta = \sin^ {2} \delta .
$$

This is an ellipse with its centre at the origin.† When $\delta = 0$ or $\pi$ , the path degenerates to a segment of a straight line.

Original footnotes

† The fact that the path in a field with potential energy $U = \frac{1}{2}kr^{3}$ is a closed curve has already been mentioned in §14.

[Source: Mechanics, §23, Problem 3, English PDF p. 97.]

---
