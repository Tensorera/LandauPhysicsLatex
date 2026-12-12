## 题面

> [中文第 6 卷 · §56 · 第 3 题 · 原书 PDF 第 260 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex) / [英文第 6 卷 · §56 · 第 3 题 · 原书 PDF 第 232 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s56-problems.tex)

一股热气体湍流射流从静止的热物体上升，瑞利数很大。求距物体的高度远大于物体尺寸时，射流速度和温度随高度的变化规律。（Я. Б. 泽尔多维奇，1937）

## 解答

### 解题思路

远离物体后，湍流羽流的宽度与高度成正比。用热流守恒消去温度超量，再把竖直动量流作为未知量，浮力与动量流增长率的关系便可直接积分。

### 热流与竖直动量平衡

设 $z$ 是离开物体的高度，$R$ 是射流半径，$u$ 是特征上升速度，$T'$ 是相对周围气体的特征温度超量。在充分发展的湍流区，采用 $R\propto z$。近似取密度 $\rho$ 和定压比热 $c_p$ 为常量，截面超额热流 $Q\sim \rho c_p T'uR^2$ 与高度无关，于是

$$
T'u z^2=H,
$$

其中 $H>0$ 为常量。竖直动量流与 $\rho z^2u^2$ 成正比，其单位高度的增量由浮力给出。令 $g$ 为重力加速度，$\beta$ 为体膨胀系数，吸收固定的截面系数后可写成

$$
\frac{\mathrm d}{\mathrm dz}(z^2u^2)=\frac{B}{u},
\qquad B>0,
$$

其中 $B$ 与 $g\beta H$ 成正比。

### 积分求远场幂律

令 $Y=z^2u^2$，则 $u=\sqrt Y/z$，因此

$$
Y^{1/2}\frac{\mathrm dY}{\mathrm dz}=Bz,
\qquad
Y^{3/2}=\frac{3B}{4}z^2+C.
$$

积分常量 $C$ 由近源流动决定。进入远场后，$z^2$ 项占主导，故

$$
\boxed{
u\propto z^{-1/3},
\qquad
T'=\frac{H}{uz^2}\propto z^{-5/3}.
}
$$

气体温度等于当地环境温度加上 $T'$。英文材料把速度指数写成了 $-3$。由动量方程得到的是 $(zu)^3\propto z^2$，所以速度指数为 $-1/3$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. As in the preceding case, the radius of the jet is proportional to the distance from its source, and we have, analogously to (1) of Problem 2, $T'uz^2 = \text{constant}$ , and instead of (3) $\mathrm{d}(z^2 u^2)/\mathrm{d}z = \text{constant}/u$ , where $z$ is the height above the body, supposed large compared with the dimension of the body. Integrating, we find $u \propto z^{-3}$ , and for the temperature $T' \propto z^{-5/3}$ .

---
