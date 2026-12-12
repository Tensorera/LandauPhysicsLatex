## 题面

> [中文第 6 卷 · §56 · 第 4 题 · 原书 PDF 第 260 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex) / [英文第 6 卷 · §56 · 第 4 题 · 原书 PDF 第 232 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex)

一股热气体对流射流从静止的热物体自由上升。与上一题不同，这里考虑射流仍为层流、且高度远大于物体尺寸的区域。求射流速度和温度随高度的变化规律。（Я. Б. 泽尔多维奇，1937）

## 解答

### 解题思路

层流射流的宽度由横向黏性扩散决定。把浮力、惯性和黏性项写成速度、宽度和温度超量的量级，再用定常热流关系联立，就能求出三个量的高度依赖。

### 浮力、惯性与黏性的平衡

设 $z$ 为高度，$R$ 为射流的特征半径，$u$ 为特征上升速度，$T'$ 为相对环境的温度超量。取运动黏度 $\nu$、热扩散率 $\chi$ 和体膨胀系数 $\beta$ 为常量。对于细长的充分发展层流射流，轴向变化尺度为 $z$，横向变化尺度为 $R$。连续性给出的横向速度量级为 $uR/z$，所以轴向和横向平流对竖直动量的贡献均为 $u^2/z$ 量级。横向黏性项为 $\nu u/R^2$，浮力为 $g\beta T'$，于是

$$
\frac{u^2}{z}\sim\frac{\nu u}{R^2}\sim g\beta T'.
$$

在固定普朗特数 $\nu/\chi$ 的相似流动中，温度分布与速度分布的宽度之比不随 $z$ 变化，可把它计入截面系数。超额热流沿射流保持恒定，故

$$
T'uR^2\sim H,
$$

其中 $H$ 与超额热流除以 $\rho c_p$ 成正比。

### 高度规律

由惯性与黏性平衡得到 $R^2\sim\nu z/u$，由惯性与浮力平衡得到 $T'\sim u^2/(g\beta z)$。代回热流关系，

$$
H\sim
\frac{u^2}{g\beta z}\,u\,\frac{\nu z}{u}
=\frac{\nu u^2}{g\beta}.
$$

因此，在层流相似区内，

$$
\boxed{
R\propto z^{1/2},
\qquad
u=\text{常量},
\qquad
T'\propto z^{-1}.
}
$$

以射流半径和温度超量定义的局部瑞利数为

$$
Ra_R=\frac{g\beta T'R^3}{\nu\chi}\propto z^{1/2}.
$$

局部瑞利数随高度增大，射流可以在更高处转捩为湍流。上述层流标度本身不给出转捩高度。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Together with the relation $T'uR^{2}=$ constant, which expresses the constancy of the heat flux, we have $u^{2}/z\sim vu/R^{2}\sim\beta gT'$ , which follows from equation (56.6). From these relations we find the following variation of the radius, velocity and temperature with height: $R\propto\sqrt{z}$ , u=constant, $T'\propto1/z$ . It may be noticed that the number $R\propto T'R^{3}\propto\sqrt{z}$ , i.e. increases with height, and the jet must therefore become turbulent at a certain altitude.

---
