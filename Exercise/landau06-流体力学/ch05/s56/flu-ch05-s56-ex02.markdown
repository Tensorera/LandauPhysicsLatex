## 题面

> [中文第 6 卷 · §56 · 第 2 题 · 原书 PDF 第 259 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex) / [英文第 6 卷 · §56 · 第 2 题 · 原书 PDF 第 232 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex)

一股热气体湍流射流从出口喷入周围气体，在重力场中发生弯曲。求射流轴线的形状。（Г. Н. 阿布拉莫维奇，1938）

## 解答

### 解题思路

射流轴线的切线方向由动量流的水平、竖直分量之比决定。水平动量流守恒，竖直动量流随浮力增加。先用热流守恒把浮力写成平均速度的函数，再求切线角随弧长的变化。

### 热流和动量流

取 $z$ 轴竖直向上，$x$ 轴沿射流出口速度的水平分量。设 $l$ 是沿轴线从出口量起的弧长，$\theta$ 是切线与 $x$ 轴的夹角，$u$、$T'$ 分别是截面上的特征速度和相对环境的温度超量。考虑 $l$ 远大于出口尺寸的区域，采用充分发展湍流射流的扩展规律 $R\propto l$，其中 $R$ 是射流半径。

在物性近似恒定、密度差主要影响浮力的近似下，射流输运的超额热流 $Q$ 守恒。取 $\rho$ 为参考密度，$c_p$ 为定压比热，$\beta$ 为体膨胀系数，则

$$
Q\sim \rho c_p T' u R^2,
\qquad
T' u l^2\sim \frac{Q}{\rho c_p}.
$$

截面动量流 $\boldsymbol M$ 沿射流切线，大小与 $\rho u^2R^2$ 成正比。记它的恒定水平分量为 $M_x>0$，并用正的截面系数 $C_M$ 写出

$$
M_x=C_M\rho u^2 l^2\cos\theta,
\qquad
M_z=M_x\tan\theta.
$$

单位弧长上的向上浮力与 $\rho g\beta T'R^2$ 成正比。用热流关系代去 $T'R^2$，得到

$$
\frac{\mathrm d M_z}{\mathrm d l}
=C_B\frac{g\beta Q}{c_pu},
$$

其中 $C_B>0$ 吸收了速度与温度截面分布的系数。右端的量纲是力除以长度，与左端一致。

### 轴线方程及小偏转极限

由水平动量流守恒，

$$
\frac{1}{u}
=l\left(\frac{C_M\rho}{M_x}\right)^{1/2}\cos^{1/2}\theta.
$$

把它代入竖直动量方程，有

$$
\frac{\mathrm d \tan\theta}{\mathrm d l}
=K l\cos^{1/2}\theta,
\qquad
K=\frac{C_Bg\beta Q}{c_p M_x}
\left(\frac{C_M\rho}{M_x}\right)^{1/2}.
$$

利用 $\mathrm d(\tan\theta)=\mathrm d\theta/\cos^2\theta$，积分得到

$$
\int_{\theta_*}^{\theta(l)}
\frac{\mathrm d\vartheta}{\cos^{5/2}\vartheta}
=\frac K2(l^2-l_*^2).
$$

这里 $\theta_*$ 是匹配截面 $l=l_*$ 的方向。把远场模型外推到出口时，可取 $l_*=0$、$\theta_*=\theta_0$，其中 $\theta_0$ 是出口方向。轴线由上式与下列参数方程给出

$$
x(l)=x(l_*)+\int_{l_*}^{l}\cos\theta(s)\,\mathrm ds,
\qquad
z(l)=z(l_*)+\int_{l_*}^{l}\sin\theta(s)\,\mathrm ds.
$$

对热射流，$K>0$，所以切线向上转动。若出口恰好竖直，$M_x=0$，轴线由对称性保持竖直，上述用 $M_x$ 作除数的参数式用于有水平动量流的情形。

若切线角相对 $\theta_0$ 的变化很小，且 $\cos\theta$ 可在积分中近似取 $\cos\theta_0$，则

$$
\theta(l)-\theta_0\simeq \frac K2\cos^{5/2}\theta_0\,l^2.
$$

从出口直线沿向上的法线量取轴线偏移 $d$，有 $\mathrm d d/\mathrm d l=\sin(\theta-\theta_0)$。因此

$$
d(l)\simeq \frac K6\cos^{5/2}\theta_0\,l^3.
$$

沿出口直线的投影距离在这一近似下等于 $l$，所以弱弯曲的轴线呈三次抛物线。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let $T'$ be some mean value (over the cross-section of the jet) of the temperature difference between the jet and the surrounding gas, $u$ some mean velocity of the gas in the jet, and $l$ the distance along the jet from its point of entry; $l$ is supposed large compared with the dimensions of the aperture by which the jet enters. The condition of constant heat flux $Q$ along the jet is $Q \sim \rho c_p T'u R^2 = \text{constant and}$ , since the radius of a turbulent jet is proportional to $l$ (cf. §36), we have

$$
T ^ {\prime} u l ^ {2} = \text { constant } \sim Q / \rho c _ {p};\tag{1}
$$

we notice that, in the absence of the gravitational field, $u \propto 1 / l$ (see (36.3)) and it then follows from (1) that $T' \propto 1 / l$ .

The momentum flux vector through the cross-section of the jet is proportional to $\rho u^{2} R^{2} n \sim \rho u^{2} l^{2} n$ , where n is a unit vector along the jet. Its horizontal component is constant along the jet:

$$
u ^ {2} l ^ {2} \cos \theta = \text { constant },\tag{2}
$$

where $\theta$ is the angle between n and the horizontal, while the change in the vertical component is due to the “lift force” on the jet. This force is proportional to

$$
\rho \beta g T ^ {\prime} R ^ {2} \sim \rho \beta g T ^ {\prime} l ^ {2} \sim \beta g Q / c _ {p} u.
$$

Hence we have

$$
\mathrm{d} (l ^ {2} u ^ {2} \sin \theta) / \mathrm{d} l \sim \beta g Q / \rho c _ {p} u.\tag{3}
$$

It then follows from (2) that $\mathrm{d}(\tan \theta) / \mathrm{d}l = \text{constant} \times l \cos^{\frac{1}{2}}\theta$ , whence we obtain finally

$$
\int_ {\theta_ {0}} ^ {\theta} \frac {\mathrm{d} \theta}{\cos^ {5 / 2} \theta} = \text { constant } \times l ^ {2},\tag{4}
$$

where $\theta_0$ gives the direction of the emergent jet.

In particular, if $\theta$ does not vary appreciably along the jet, (4) gives $\theta - \theta_0 = \text{constant} \times l^2$ . This means that the jet is a cubical parabola, in which the deviation $d$ from a straight line is $d = \text{constant} \times l^3$ .

---
