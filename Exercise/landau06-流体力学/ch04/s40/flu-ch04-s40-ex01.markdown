## 题面

> [中文第 6 卷 · §40 · 第 1 题 · 原书 PDF 第 200 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch04-ex-s40-problems.tex) / [英文第 6 卷 · §40 · 第 1 题 · 原书 PDF 第 179 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch04-ex-s40-problems.tex)

基本流动的压强沿流向在距离 $\Delta x$ 内升高 $\Delta p$。求能使边界层发生分离的最小压强增量的量级。

## 解答

### 解题思路

同一压升下，越靠近壁面，流体越容易因动能不足而停滞，黏性补充动量的作用也越强。临界压升由两个条件确定：在同一法向距离 $y$ 上，压升刚好足以消耗当地的动能，逆压强梯度也刚好与黏性扩散相当。

### 临界压升的两个条件

设 $U$ 为边界层外的特征速度，$\rho$ 为流体密度，$\nu$ 为运动黏度，$l$ 为物体的特征长度。以未受局部压升显著扰动的层流边界层为基础，取其厚度 $\delta\sim\sqrt{\nu l/U}$。无滑移条件使原有近壁速度的首项随离壁距离 $y$ 线性变化，其量级为

$$
v(y)\sim \frac{U}{\delta}y.
$$

外部理想流满足伯努利关系。在该段内，压升 $\Delta p$ 使外流速度平方减少 $|\Delta(U^2)|=2\Delta p/\rho$。要使低速流体停滞，在黏性影响刚开始变得重要的尺度上，以 $v^2(y)\sim|\Delta(U^2)|$ 估计临界动能条件，得

$$
\frac{\Delta p}{\rho}\sim U^2\frac{y^2}{\delta^2}.
$$

在这个尺度上，不利压强梯度的加速度量级为 $\Delta p/(\rho\Delta x)$。速度在尺度 $y$ 上受到量级为 $v(y)$ 的改变，相应的黏性扩散量级为 $\nu v(y)/y^2$。令二者同量级，得

$$
\frac{\Delta p}{\rho\Delta x}
\sim\frac{\nu v(y)}{y^2}
\sim\frac{\nu U}{\delta y}.
$$

### 消去近壁距离

记 $\Pi=\Delta p/(\rho U^2)$。动能条件给出 $y/\delta\sim\sqrt{\Pi}$，黏性平衡则给出

$$
\Pi\sim\frac{\nu\Delta x}{U\delta^2}\frac{\delta}{y}
\sim\frac{\Delta x}{l}\Pi^{-1/2}.
$$

因此 $\Pi^{3/2}\sim\Delta x/l$，所求压升为

$$
\Delta p_{\min}\sim\rho U^2\left(\frac{\Delta x}{l}\right)^{2/3}.
$$

中英文末式的指数有冲突。$3/2$ 是消元后 $\Pi$ 的幂，解出压升时指数为 $2/3$。当 $\Delta x\ll l$ 时，$y/\delta\sim(\Delta x/l)^{1/3}\ll1$，与采用近壁线性速度估计相符。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let y be a distance from the surface of the body at which, firstly, Bernoulli's equation can be applied and, secondly, the squared velocity $v^{2}(y)$ in the boundary layer is less than the change $|\Delta U^{2}|$ in the squared velocity outside that layer. For $v(y)$ we can write, in order of magnitude, $v(y) \cong y \, dv/dy \sim U/y/\delta$ , where $\delta \sim \sqrt{(vl/U)}$ is the thickness of the boundary layer and l the dimension of the body. Equating, in order of magnitude, the two terms on the right-hand side of equation (40.6), we find

$$
(1 / \rho) \Delta p / \Delta x \sim v v (y) / y ^ {2} \sim v U / \delta y.
$$

From the condition $v^{2} = |\Delta U^{2}| = (2 / \rho)\Delta p$ we have $U^2 y^2 /\delta^2\sim \Delta p / \rho$ . Eliminating $y$ , we finally obtain

$$
\Delta p \sim \rho U ^ {2} (\Delta x / l) ^ {\frac {3}{2}}.
$$

---
