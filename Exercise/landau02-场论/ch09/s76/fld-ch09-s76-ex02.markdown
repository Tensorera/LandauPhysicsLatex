## 题面

> [中文第 2 卷 · §76 · 第 2 题 · 原书 PDF 第 250 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s76-problems.tex) / [英文第 2 卷 · §76 · 第 2 题 · 原书 PDF 第 223 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch09-ex-s76-problems.tex)

写出相对论情形下辐射阻尼力的三维表达式。采用高斯单位制，按本节式（76.3）保留辐射反作用的一阶修正。

## 解答

### 解题思路

三维阻尼力出现在动量对坐标时间的导数中，所以应将四维阻尼力的空间分量除以洛伦兹因子。把洛伦兹四加速度沿固有时求导时，将导数分别作用于电磁场和四速度，就能逐项得到含场导数的项和含场平方的项。

### 写出四维力的各项

采用度规号差 $(+,-,-,-)$，记 $\boldsymbol\beta=\boldsymbol v/c$、$\gamma=(1-\beta^2)^{-1/2}$、$U=\gamma(1,\boldsymbol\beta)$，并令 $\tau$ 为固有时。用下列线性映射表示场张量对四矢量 $X=(X^0,\boldsymbol X)$ 的作用

$$
L X=\bigl(\boldsymbol E\cdot\boldsymbol X,\,
X^0\boldsymbol E+\boldsymbol X\times\boldsymbol H\bigr).
$$

在阻尼修正中，可以用洛伦兹方程给出的零阶四加速度 $A=(e/mc)LU$，并在求导时用 $dU/d\tau=A$。令 $\tau_e=2e^2/(3mc^3)$，式（76.3）的四维阻尼力可写成

$$
g=mc\tau_e\left(\frac{dA}{d\tau}+(A\cdot A)U\right),
\qquad
\frac{dA}{d\tau}=\frac{e}{mc}\frac{dL}{d\tau}U
+\frac{e^2}{m^2c^2}L^2U.
$$

这里 $A\cdot A$ 是闵可夫斯基内积。由于 $dt/d\tau=\gamma$，四维力中的 $\boldsymbol g=d\boldsymbol p/d\tau$ 对应三维阻尼力 $\boldsymbol f=\boldsymbol g/\gamma$。

### 取空间分量

记 $D=\partial/\partial t+\boldsymbol v\cdot\nabla$ 为沿粒子轨迹的时间导数，$\boldsymbol K=\boldsymbol E+\boldsymbol\beta\times\boldsymbol H$。由 $LU=\gamma(\boldsymbol\beta\cdot\boldsymbol E,\boldsymbol K)$ 得

$$
\begin{aligned}
\left(\frac{dL}{d\tau}U\right)_{\mathrm{sp}}
&=\gamma^2(D\boldsymbol E+\boldsymbol\beta\times D\boldsymbol H),\\
(L^2U)_{\mathrm{sp}}
&=\gamma\bigl[(\boldsymbol\beta\cdot\boldsymbol E)\boldsymbol E
+\boldsymbol K\times\boldsymbol H\bigr],\\
A\cdot A
&=-\frac{e^2\gamma^2}{m^2c^2}
\bigl[|\boldsymbol K|^2-(\boldsymbol\beta\cdot\boldsymbol E)^2\bigr].
\end{aligned}
$$

利用 $(\boldsymbol\beta\times\boldsymbol H)\times\boldsymbol H =\boldsymbol H\times(\boldsymbol H\times\boldsymbol\beta)$，代入得

$$
\boxed{
\begin{aligned}
\boldsymbol f={}&
\frac{2e^3\gamma}{3mc^3}
\left(D\boldsymbol E+\frac{\boldsymbol v}{c}\times D\boldsymbol H\right)\\
&+\frac{2e^4}{3m^2c^4}
\left[
\boldsymbol E\times\boldsymbol H
+\frac{1}{c}\boldsymbol H\times(\boldsymbol H\times\boldsymbol v)
+\frac{1}{c}\boldsymbol E(\boldsymbol v\cdot\boldsymbol E)
\right]\\
&-\frac{2e^4\gamma^2}{3m^2c^5}\boldsymbol v
\left[
\left|\boldsymbol E+\frac{\boldsymbol v}{c}\times\boldsymbol H\right|^2
-\frac{(\boldsymbol v\cdot\boldsymbol E)^2}{c^2}
\right].
\end{aligned}
}
$$

在均匀纯磁场中，场导数项消失，其余项给出 $\boldsymbol f\cdot\boldsymbol v=-2e^4\gamma^2|\boldsymbol v\times\boldsymbol H|^2/(3m^2c^5)$，符号对应粒子的机械能损失。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: Calculating the space components of the four-vector (76.3), we find

$$
\begin{array}{r l} \mathbf {f} = & \frac {2 e ^ {3}}{3 m c ^ {3}} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right) ^ {- 1 / 2} \left\{\left(\frac {\partial}{\partial t} + \mathbf {v} \cdot \nabla\right) \mathbf {E} + \frac {1}{c} \mathbf {v} \times \left(\frac {\partial}{\partial t} + \mathbf {v} \cdot \nabla\right) \mathbf {H} \right\} + \\ & + \frac {2 e ^ {4}}{3 m ^ {2} c ^ {4}} \left\{\mathbf {E} \times \mathbf {H} + \frac {1}{c} \mathbf {H} \times (\mathbf {H} \times \mathbf {v}) + \frac {1}{c} \mathbf {E} (\mathbf {v} \cdot \mathbf {E}) \right\} - \\ & - \frac {2 e ^ {4}}{3 m ^ {2} c ^ {5} \left(1 - \frac {v ^ {2}}{c ^ {2}}\right)} \mathbf {v} \left\{\left(\mathbf {E} + \frac {1}{c} \mathbf {v} \times \mathbf {H}\right) ^ {2} - \frac {1}{c ^ {2}} (\mathbf {E} \cdot \mathbf {v}) ^ {2} \right\}. \end{array}
$$

[Source: The Classical Theory of Fields, §76, Problem 2, English PDF p. 223.]

---
