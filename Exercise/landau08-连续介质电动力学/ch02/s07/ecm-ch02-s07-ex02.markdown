## 题面

> [中文第 8 卷 · §7 · 第 2 题 · 原书 PDF 第 67 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex) / [英文第 8 卷 · §7 · 第 2 题 · 原书 PDF 第 51 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch02-ex-s07-problems.tex)

一根带电的无限长直导线位于介电常量为 $\varepsilon_1$ 的均匀介质中，平行于它与介电常量为 $\varepsilon_2$ 的均匀介质的平面分界面，距界面为 $h$。求两种介质中的电场。将导线视为线电荷，界面上没有自由面电荷，采用高斯单位制。

## 解答

### 解题思路

在垂直于导线的截面内，用镜像点构造线电荷的对数势。界面上真实导线和镜像导线的距离相同，利用电势和法向电位移的连续性即可求出镜像线电荷的大小。

### 两侧电势与电场

设界面为 $z=0$，介质 1 在 $z>0$，导线平行于 $y$ 轴，单位长度带电荷 $e$。导线在 $xz$ 截面上的位置为 $O=(0,h)$，镜像为 $O'=(0,-h)$。记从这两点到观察点的横向位移为 $\mathbf R,\mathbf R'$，长度为 $r,r'$。

对均匀介质中的线电荷使用圆柱形高斯面，得 $E_r=2e/(\varepsilon r)$，相应的势为 $-(2e/\varepsilon)\ln(r/r_0)$，其中 $r_0$ 是任取的参考长度。设

$$
\varphi_1=-\frac{2}{\varepsilon_1}
\left[e\ln\frac r{r_0}+e'\ln\frac{r'}{r_0}\right],
\qquad
\varphi_2=-\frac{2e''}{\varepsilon_2}\ln\frac r{r_0}.
$$

在界面上 $r=r'$，电势连续要求 $(e+e')/\varepsilon_1=e''/\varepsilon_2$。此时 $\partial_z\ln r=-h/r^2$、$\partial_z\ln r'=h/r^2$，故法向电位移连续要求 $e-e'=e''$。求得

$$
e'=e\frac{\varepsilon_1-\varepsilon_2}{\varepsilon_1+\varepsilon_2},
\qquad
e''=\frac{2\varepsilon_2e}{\varepsilon_1+\varepsilon_2}.
$$

取电势的负梯度，得到

$$
\boxed{
\mathbf E_1=\frac{2}{\varepsilon_1}
\left(e\frac{\mathbf R}{r^2}+e'\frac{\mathbf R'}{r'^2}\right),
\qquad
\mathbf E_2=\frac{2e''}{\varepsilon_2}\frac{\mathbf R}{r^2}
}.
$$

### 导线单位长度所受的力

镜像导线距实际导线 $2h$，在实际导线处产生的法向场为 $2e'/(\varepsilon_1\,2h)$。以远离界面为正方向，单位长度上的力为

$$
\boxed{F_z=\frac{ee'}{\varepsilon_1 h}
=\frac{e^2(\varepsilon_1-\varepsilon_2)}
{h\varepsilon_1(\varepsilon_1+\varepsilon_2)}}.
$$

力随距离按 $1/h$ 衰减，与线电荷电场的径向衰减规律一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in Problem 1, except that the field potentials in the two media are $\phi_1 = -(2e/\varepsilon_1)\log r - (2e'/\varepsilon_1)\log r'$ , $\phi_2 = -(2e''/\varepsilon_2)\log r$ , where $e, e', e''$ are the charges per unit length of the wire and of its images, and $r, r'$ are the distances in a plane perpendicular to the wire. The same expressions (1) are obtained for $e', e''$ , and the force on unit length of the wire is $F = 2e e'/2h\varepsilon_1 = e^2 (\varepsilon_1 - \varepsilon_2)/h\varepsilon_1 (\varepsilon_1 + \varepsilon_2)$ .

---
