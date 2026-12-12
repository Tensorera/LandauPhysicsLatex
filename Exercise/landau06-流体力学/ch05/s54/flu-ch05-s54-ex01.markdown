## 题面

> [中文第 6 卷 · §54 · 第 1 题 · 原书 PDF 第 251 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex) / [英文第 6 卷 · §54 · 第 1 题 · 原书 PDF 第 225 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s54-problems.tex)

设普朗特数 $Pr$ 和雷诺数 $Re$ 都很大，求层流边界层中努塞尔数 $Nu$ 对 $Pr$ 的渐近依赖关系。

## 解答

### 解题思路

$Pr$ 很大时，温度变化集中在速度边界层的近壁部分。先用无滑移条件估计这一区域内的流速，再将对流与法向导热相平衡，求出温度边界层厚度和壁面热流。

### 温度边界层的厚度

取 $x$ 沿壁面、$y$ 垂直壁面，记沿壁特征长度为 $l$，边界层外的特征流速为 $U$。设 $\nu$ 为运动黏度，$\chi$ 为热扩散率，$\delta$ 和 $\delta_T$ 分别为速度边界层和温度边界层的厚度。层流速度边界层内，惯性项与黏性项的量级平衡给出

$$
Re=\frac{Ul}{\nu},\qquad
Pr=\frac{\nu}{\chi},\qquad
\frac{U^2}{l}\sim\frac{\nu U}{\delta^2},
\qquad
\delta\sim\frac{l}{Re^{1/2}}.
$$

壁面无滑移。在有非零壁面剪切的通常情形下，$y\ll\delta$ 时切向速度近似随 $y$ 线性增长，因而 $y\sim\delta_T$ 处有 $v_x\sim U\delta_T/\delta$。设壁温为 $T_0$，外流温度为 $T_1$，记 $\Delta T=T_1-T_0$。稳态温度边界层方程为

$$
v_x\frac{\partial T}{\partial x}
+v_y\frac{\partial T}{\partial y}
\simeq\chi\frac{\partial^2T}{\partial y^2}.
$$

在 $y\sim\delta_T$ 处，切向对流项的量级为 $(U\delta_T/\delta)|\Delta T|/l$。由连续性方程及壁面不可穿透条件，$v_y$ 的量级至多为 $U\delta_T^2/(l\delta)$，因此法向对流项至多与切向对流项同阶。将对流与法向热扩散相平衡，得到

$$
\frac{U\delta_T}{\delta}\frac{|\Delta T|}{l}
\sim\chi\frac{|\Delta T|}{\delta_T^2},
\qquad
\delta_T^3\sim\frac{\chi l\delta}{U}
\sim\frac{\delta^3}{Pr}.
$$

于是 $\delta_T/\delta\sim Pr^{-1/3}\ll1$，与近壁线性速度估计一致。所给英文式中厚度比的指数写成了 $-1/2$，但上面的三次方平衡和英文随后所说的立方根都给出 $-1/3$。

### 壁面热流与努塞尔数

设 $\varkappa$ 为热导率。法向热流按 $y$ 的正方向取符号，其大小满足

$$
|q_w|=\varkappa\left|\left.\frac{\partial T}{\partial y}\right|_{y=0}\right|
\sim\frac{\varkappa|\Delta T|}{\delta_T}.
$$

由努塞尔数的定义，

$$
Nu=\frac{|q_w|l}{\varkappa|\Delta T|}
\sim\frac{l}{\delta_T},
\qquad
Nu\sim C\,Re^{1/2}Pr^{1/3}.
$$

无量纲系数 $C$ 取决于具体的外流、热边界条件和所采用的局部或平均定义。相同的推导也适用于对流传质，此时用浓度代替温度、用分子扩散系数 $D$ 代替 $\chi$，相应的扩散普朗特数为 $P_D=\nu/D$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. For large P, the distance $\delta'$ over which the temperature changes is small compared with the thickness $\delta$ of the layer in which the velocity $v_{x}$ diminishes. $\delta'$ may be called the thickness of the temperature boundary layer. The order of magnitude of $\delta'$ may be obtained from an estimate of the terms in equation (54.1). Over the distance from $y = 0$ to $y \sim \delta'$ , the temperature varies by an amount of the order of the total temperature difference $T_{1} - T_{0}$ between the fluid and the solid body, while the velocity $v_{x}$ varies over this distance by an amount of the order of $U\delta'/\delta$ (since the total change, of the order of $U$ , occurs over a distance $\delta$ ). Hence, for $y \sim \delta'$ , the terms in equation (54.1) are, in order of magnitude,

$$
\chi \partial^ {2} T / \partial y ^ {2} \sim \chi (T _ {1} - T _ {0}) / \delta^ {\prime 2} \text {   and   } v _ {x} \partial T / \partial x \sim U \delta^ {\prime} (T _ {1} - T _ {0}) / l \delta .
$$

If the two expressions are comparable, we have $\delta'^3 \sim \chi l\delta / U$ . Substituting $\delta \sim l / \sqrt{R}$ , we obtain $\delta' \sim l / \mathbb{R}^{\frac{1}{2}}\mathbb{P}^{\frac{1}{2}} \sim \delta / \mathbb{P}^{\frac{1}{2}}$ . Thus, for large P, the thickness of the temperature boundary layer decreases, relative to that of the velocity boundary layer, inversely as the cube root of P.

The heat flux $q = -\kappa \partial T / \partial y \sim \kappa (T_1 - T_0) / \delta'$ , and the required limiting law of heat transfer is found to be†

$$
\mathbf {N} = \text { constant } \times \mathbf {R} ^ {\frac {1}{2}} \mathbf {P} ^ {\frac {1}{3}}.
$$

<!-- Source footnote, PDF p. 225 -->
† For the values of the thermal conductivity actually found, the Prandtl number does not reach the values for which this limiting law holds. Such laws can, however, be applied to convective diffusion; this obeys the same equations as convective heat transfer, but with the temperature replaced by the concentration of the solute, and the heat flux by the flux of solute, the "diffusion Prandtl number" being defined as $P_{D} = \nu / D$ , where D is the diffusion coefficient. For example, for solutions in water and similar liquids, $P_{D}$ reaches values of the order of $10^{3}$ , while for very viscous solvents it is $10^{6}$ or more.

---
