## 题面

> [中文第 7 卷 · §38 · 第 3 题 · 原书 PDF 第 190 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch06-ex-s38-problems.tex)

向列相介质充满两平行平面之间的空间。边界条件要求指向矢在一个平面上垂直于该平面，在另一个平面上平行于该平面。求平衡指向矢场 $\boldsymbol n(\boldsymbol r)$。

## 解答

### 解题思路

取垂直于两平面的坐标为 $z$，分别用倾角和方位角表示指向矢。先判断随 $z$ 改变方位角是否能降低能量，再利用能量被积式不显含 $z$ 的性质，求出倾角随 $z$ 的变化。

### 平面位形和对应的弹性能

令两平面为 $z=0,h$。考虑与边界平移对称性相符的一维平衡场，用 $\chi(z)$ 表示指向矢与 $z$ 轴的夹角，用 $\psi(z)$ 表示其面内方位角。以撇号表示对 $z$ 求导，弗朗克自由能密度为

$$
F_{\mathrm d}=\frac12\left[
(K_1\sin^2\chi+K_3\cos^2\chi)(\chi')^2+
(K_2\sin^4\chi+K_3\sin^2\chi\cos^2\chi)(\psi')^2
\right].
$$

法向端 $\chi=0$ 时方位角无意义，平面端也没有要求方位角随厚度变化。因此可取常方位角，使第二项为零。选取这一方位为 $x$ 方向，就有 $\boldsymbol n=(\sin\chi,0,\cos\chi)$，边界条件为 $\chi(0)=0$、$\chi(h)=\pi/2$。此时

$$
\nabla\cdot\boldsymbol n=-\sin\chi\,\chi',\qquad
\nabla\times\boldsymbol n=(0,\cos\chi\,\chi',0).
$$

旋度垂直于指向矢，所以 $\boldsymbol n\cdot\nabla\times\boldsymbol n=0$，而弯曲量平方为 $\cos^2\chi\,(\chi')^2$。因此倾角能量中的第二个常数是弯曲常数 $K_3$。给定解答写成扭曲常数 $K_2$，与这里的指向矢及弗朗克弹性常数的定义不符。

### 积分求倾角分布

令 $A(\chi)=K_1\sin^2\chi+K_3\cos^2\chi$。单位面积自由能为 $\tfrac12\int_0^h A(\chi)(\chi')^2\,\mathrm dz$。被积式不显含 $z$，所以第一积分为 $A(\chi)(\chi')^2=\text{常量}$。取连接两端的正根并用 $\chi(h)=\pi/2$ 消去常量，得到

$$
\boxed{
\frac zh=
\frac{\int_0^{\chi(z)}\sqrt{K_1\sin^2 u+K_3\cos^2u}\,\mathrm du}
{\int_0^{\pi/2}\sqrt{K_1\sin^2 u+K_3\cos^2u}\,\mathrm du}.}
$$

积分对上限严格递增，故对每个 $z$ 唯一确定倾角。若将第二类不完全椭圆积分写成 $\mathrm E(\chi,k)=\int_0^\chi\sqrt{1-k^2\sin^2u}\,\mathrm du$，则

$$
\frac zh=\frac{\mathrm E(\chi(z),k)}{\mathrm E(\pi/2,k)},
\qquad k^2=1-\frac{K_1}{K_3}.
$$

当 $K_1>K_3$ 时可直接用前面的实积分表示。当 $K_1=K_3$ 时，倾角沿厚度均匀变化，$\chi(z)=\pi z/(2h)$。

## 原始解答

> 本题按中文版收录，以下为中文原解的扫描识别文本。 公式和符号可对照上方原页链接核查。

解: 显然平衡位形将是平面型的, 将此平面选为 $xz$ 平面, 其中 $z$ 轴垂直于边界面 ( $z=0$ 和 $z=h$ 的平面). 令

$$
n _ {x} = \sin \chi (z), n _ {z} = \cos \chi (z).
$$

形变自由能为

$$
\int F _ {\mathrm{d}} \mathrm{d} z = \frac {1}{2} \int \left\{K _ {1} \sin^ {2} \chi + K _ {2} \cos^ {2} \chi \right\} \chi^ {\prime 2} \mathrm{d} z.
$$

平衡方程的第一积分为

$$
\left(K _ {1} \sin^ {2} \chi + K _ {2} \cos^ {2} \chi\right) \chi^ {\prime 2} = \text { const },
$$

考虑到边界条件,由此得到

$$
\int_ {0} ^ {\chi} \left(K _ {1} \sin^ {2} \chi + K _ {2} \cos^ {2} \chi\right) ^ {1 / 2} d \chi = \frac {z}{h} \int_ {0} ^ {\pi / 2} \left(K _ {1} \sin^ {2} \chi + K _ {2} \cos^ {2} \chi\right) ^ {1 / 2} d \chi ,
$$

或

$$
z = h \frac {E (\chi , k)}{E (\pi / 2 , k)}, \quad k ^ {2} = \frac {K _ {2} - K _ {1}}{K _ {1}},
$$

其中 $E(\chi,k)$ 为第二类椭圆积分.

---
