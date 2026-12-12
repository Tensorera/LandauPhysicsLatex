## 题面

> [中文第 8 卷 · §95 · 第 1 题 · 原书 PDF 第 423 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s95-problems.tex) / [英文第 8 卷 · §95 · 第 1 题 · 原书 PDF 第 342 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch10-ex-s95-problems.tex)

一列平面单色波正入射到理想导电平面屏上。屏上开有一条宽 $2a$ 的长直狭缝，缝宽远大于波长。求狭缝后方远处的大角度衍射强度分布，并以入射到狭缝上的功率归一化。

按图 50 记狭缝两边为 $A,B$，缝中心为 $O$，观察点为 $P$。令 $r_1=AP$、$r_2=BP$、$r=OP$，衍射角 $\chi$ 从屏的透射侧法线量起。提示可将两个边缘的半平面衍射场独立算出后相加。当观察方向接近掠射，满足 $\pi/2-|\chi|\lesssim1/\sqrt{ka}$，其中 $k=2\pi/\lambda$，这种近似不再适用。

## 解答

### 解题思路

宽缝的大角度衍射可由两个边缘的半平面衍射波求出。两边到观察点的距离对振幅影响很小，但相位差可达许多弧度，因此要在传播指数里保留路程差。相加后再按远区圆弧上的能流归一化。

### 单个边缘的衍射振幅

取屏为 $z=0$，缝沿 $y$ 轴，$A$ 位于 $x=a$，$B$ 位于 $x=-a$。用标量 $u$ 表示沿缝的电场分量或磁场分量，并令相应的入射振幅为 1。对理想导体，沿缝电场满足 $u=0$，沿缝磁场满足 $\partial_z u=0$。

先看一条半平面边缘。记 $t$ 为到边缘的横向有符号距离，开口一侧取 $t>0$，并记 $r_e=\sqrt{t^2+z^2}$。在 $z>0$ 定义局部角 $\beta$，使 $t=r_e\sin\beta$、$z=r_e\cos\beta$。半平面解可由两项菲涅耳函数写成

$$
\begin{aligned}
F(s)&=\frac{e^{-i\pi/4}}{\sqrt{\pi}}\int_{-\infty}^{s}e^{iv^2}\,\mathrm dv,\\
s_1&=\sqrt{2kr_e}\sin(\beta/2),
\qquad
s_2=-\sqrt{2kr_e}\cos(\beta/2),\\
u_{\rm 半平面}&=e^{ikz}F(s_1)+\rho e^{-ikz}F(s_2).
\end{aligned}
$$

其中 $\rho=-1$ 对应沿缝电场，$\rho=1$ 对应沿缝磁场。这两个变量满足 $s_1^2=k(r_e-z)$、$s_2^2=k(r_e+z)$。在边缘之外，$\nabla^2s_j=0$、$|\nabla s_j|^2=k/(2r_e)$。结合 $F''=2isF'$，可验证两项都满足亥姆霍兹方程。在金属面 $z=0,\ t<0$ 上有 $s_1=s_2$，两项的值相同而法向导数相反，分别给出上述两种导体边界条件。

对 $F$ 的尾积分分部积分，得远离几何光影边界时的展开

$$
F(s)=\Theta(s)-\frac{e^{i(s^2+\pi/4)}}{2\sqrt{\pi}\,s}
+O(|s|^{-3}),
$$

其中 $\Theta$ 是阶跃函数。阶跃项是几何光学场。将尾项代入，并利用 $\pm kz+s_{1,2}^2=kr_e$，得到单个边缘的出射圆柱波

$$
u_e=-\frac{e^{i(kr_e+\pi/4)}}{2\sqrt{2\pi kr_e}}
\left[\frac{1}{\sin(\beta/2)}
-\frac{\rho}{\cos(\beta/2)}\right].
$$

### 两边叠加与角强度

取观察点的横坐标为 $r\sin\chi$。远区中，两条路程在相位内近似为

$$
r_1=r-a\sin\chi+O(a^2/r),
\qquad
r_2=r+a\sin\chi+O(a^2/r).
$$

两边的位移符号相反，这是图 50 的几何关系。取 $r\gg ka^2$ 足以保证可在相位里略去上式的余项。在缓变的振幅因子中，取 $r_1\simeq r_2\simeq r$。由于两边的开口分别朝向负 $x$ 和正 $x$ 方向，其局部角分别近似为 $-\chi$ 和 $\chi$。这样，单边振幅中含 $1/\sin(\chi/2)$ 的两项相减，含 $1/\cos(\chi/2)$ 的两项相加。令 $q=ka\sin\chi$，得到

$$
u=\frac{-i\,e^{i(kr+\pi/4)}}{\sqrt{2\pi kr}}
\left[
\frac{\sin q}{\sin(\chi/2)}
+i\rho\frac{\cos q}{\cos(\chi/2)}
\right].
$$

整体相位可随入射振幅的相位约定改变。方括号内的两项相差 $\pi/2$，所以两种偏振给出相同的领先阶强度分布。沿狭缝取单位长度，远区角元对应圆弧长度 $r\,\mathrm d\chi$，截获入射波的宽度为 $2a$。故归一化功率为 $\mathrm d I=r|u|^2\,\mathrm d\chi/(2a)$，即

$$
\boxed{\frac{\mathrm d I}{\mathrm d\chi}
=\frac{1}{4\pi ak}
\left[
\frac{\sin^2(ka\sin\chi)}{\sin^2(\chi/2)}
+\frac{\cos^2(ka\sin\chi)}{\cos^2(\chi/2)}
\right].}
$$

用 $\cos^2q=1-\sin^2q$ 和 $\sin^2\chi=4\sin^2(\chi/2)\cos^2(\chi/2)$，也可写成

$$
\frac{\mathrm d I}{\mathrm d\chi}
=\frac{ak}{\pi}
\left[
\cos\chi\left(\frac{\sin(ka\sin\chi)}{ka\sin\chi}\right)^2
+\frac{1}{[2ka\cos(\chi/2)]^2}
\right].
$$

### 小角度的夫琅禾费极限

在中央主瓣的角尺度 $|\chi|\sim1/(ka)$ 上，取 $\sin\chi\simeq\chi$、$\cos\chi\simeq1$，保留小角分布的领先阶，即有

$$
\boxed{\mathrm d I\simeq \frac{1}{\pi ak}
\frac{\sin^2(ka\chi)}{\chi^2}\,\mathrm d\chi.}
$$

同一结果也可直接由小角远场的孔径积分得到。宽缝内的场在领先阶近似为均匀入射场，横向相位积分为 $\int_{-a}^a e^{-ikx\chi}\,\mathrm dx=2\sin(ka\chi)/(k\chi)$。其模平方乘以归一化因子 $k/(4\pi a)$，给出上式，并在 $\chi=0$ 取连续极限 $ka/\pi$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For $a \gg \lambda$ , the diffraction field beyond the slit can be regarded as a superposition of fields arising from independent diffraction at each of the two edges of the slit and determined by means of the asymptotic formula (95.2)† When the distances $AP = r_1$ and $BP = r_2$ from the edges of the slit to the point of observation (Fig. 50) are large compared with $a$ , we can put, in the factors $e^{ab}$ , and $e^{ab'}$ , $r_1 = r - a \sin \chi$ , $r_2 = r + a \sin \chi$ , and elsewhere $r_1 \cong r_2 \cong r$ ; the angles between the z-axis and $AP$ , $OP$ , $BP$ can all be taken as the angle of diffraction $\chi$ .

The result is

$$
u = \frac {e ^ {i (k r + \frac {1}{4} \pi)}}{\sqrt {(2 \pi k r)}} \left\{\frac {\sin (k a \sin \chi)}{\sin \frac {1}{2} \chi} \pm i \frac {\cos (k a \sin \chi)}{\cos \frac {1}{2} \chi} \right\}.
$$

<!-- Source PDF p. 343 -->

<!-- Source figure: PDF p. 343, v08_0321_0474, block 428, bbox [277, 56, 631, 281] -->
FIG. 50

Hence the intensity of light diffracted into an angle $\mathrm{d}\chi$ is (relative to the total intensity of light incident on the slit)

$$
\begin{array}{l} \mathrm{d} I = \frac {1}{4 \pi k a} \left\{\left[ \frac {\sin (k a \sin \chi)}{\sin \frac {1}{2} \chi} \right] ^ {2} + \left[ \frac {\cos (k a \sin \chi)}{\cos \frac {1}{2} \chi} \right] ^ {2} \right\} \mathrm{d} \chi \\ = \frac {k a}{\pi} \left\{\left[ \frac {\sin (k a \sin \chi)}{k a \sin \chi} \right] ^ {2} \cos \chi + \frac {1}{[ 2 k a \cos \frac {1}{2} \chi ] ^ {2}} \right\} \mathrm{d} \chi . \end{array}
$$

For small $\chi$ this expression becomes the formula for Fraunhofer diffraction by the slit:

$$
\mathrm{d} I = \frac {1}{\pi k a} \frac {\sin^ {2} k a \chi}{\chi^ {2}} \mathrm{d} \chi .
$$

<!-- Source footnote, PDF p. 342 -->
† This assumption becomes invalid, however, for diffraction angles sufficiently close to $\frac{1}{2}\pi$ (when $\frac{1}{2}\pi - \gamma \lesssim 1/\sqrt{(ka)}$ ).

---
