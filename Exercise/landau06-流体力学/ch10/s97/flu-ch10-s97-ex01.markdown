## 题面

> [中文第 6 卷 · §97 · 第 1 题 · 原书 PDF 第 427 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch10-ex-s97-problems.tex) / [英文第 6 卷 · §97 · 第 1 题 · 原书 PDF 第 375 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch10-ex-s97-problems.tex)

多方气体在管道中作定常流动，有少量热量输入其中一小段管道。求气体流过这段管道时的速度变化。将这小段的横截面积视为常数。

## 解答

### 解题思路

热输入直接改变能量通量。在短的等截面管段内，质量通量和动量通量给出压强变化与速度变化的关系，将它代入能量方程便可求出速度变化。

### 质量、动量和能量通量

设管段的横截面积为 $S$，单位时间输入的热量为 $Sq$，因此 $q>0$ 是按管道横截面积折算的热功率密度。取流动方向为正，记入口处的密度、速度、压强和声速为 $\rho$、$v$、$p$ 和 $c$，$\Delta$ 表示出口值减入口值。按一维流动处理，忽略这小段内壁面摩擦带来的轴向力，则两端的质量和轴向动量通量密度相等：

$$
j=\rho v=\text{常数},\qquad
p+jv=\text{常数},\qquad
\Delta p=-j\Delta v.
$$

能量通量密度为 $j(w+v^2/2)$，其中 $w$ 是比焓。对比热比为常数 $\gamma$ 的多方气体，

$$
w=\frac{\gamma p}{(\gamma-1)\rho}
=\frac{\gamma pv}{(\gamma-1)j}.
$$

能量通量密度的增量等于 $q$。将它展开到 $\Delta v$ 和 $\Delta p$ 的一阶，并用动量关系消去 $\Delta p$：

$$
\begin{aligned}
q
&=jv\,\Delta v+\frac{\gamma}{\gamma-1}
   (p\,\Delta v+v\,\Delta p)\\
&=\frac{\gamma p-jv}{\gamma-1}\Delta v
=\frac{\rho(c^2-v^2)}{\gamma-1}\Delta v,
\end{aligned}
$$

其中 $c^2=\gamma p/\rho$。所以

$$
\boxed{\Delta v=\frac{(\gamma-1)q}{\rho(c^2-v^2)}}.
$$

英文材料中能量通量的乱码应读为 $j(w+v^2/2)$，速度变化式分母中的 $v^3$ 应为 $v^2$。动能按单位质量计为 $v^2/2$，而 $c^2$ 与 $v^2$ 的量纲相同。

### 加热对流速和温度的影响

亚声速流 $v<c$ 时，加热使 $\Delta v>0$；超声速流 $v>c$ 时，加热使 $\Delta v<0$。一阶结果要求速度变化足够小，入口接近声速时须保留二阶项。在同一等截面模型中，由 $p+jv=\text{常数}$ 可将能量通量的精确增量写成

$$
q=\frac{\rho(c^2-v^2)}{\gamma-1}\Delta v
-\frac{j(\gamma+1)}{2(\gamma-1)}(\Delta v)^2.
$$

若入口恰好为声速，右边至多为零，因此在入口状态固定时，这个定常等截面模型无法承受正的热输入。

用状态方程 $T=\mu pv/(Rj)$，其中 $\mu$ 是摩尔质量、$R$ 是摩尔气体常量，可同时求出温度的一阶变化：

$$
\boxed{
\Delta T=\frac{\mu}{Rj}(p-jv)\Delta v
=\frac{\mu(\gamma-1)q}{Rj(c^2-v^2)}
\left(\frac{c^2}{\gamma}-v^2\right)
}.
$$

超声速流中，$c^2-v^2$ 和 $c^2/\gamma-v^2$ 同为负，故静温升高。亚声速流中，$v<c/\sqrt{\gamma}$ 时静温升高，$c/\sqrt{\gamma}<v<c$ 时静温降低，$v=c/\sqrt{\gamma}$ 时静温的一阶变化为零。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let Sq be the amount of heat supplied per unit time, S being the cross-sectional area of the tube at the segment concerned. The mass flux density $j = \rho v$ and the momentum flux density $p + jv$ are the same on both sides of the heated segment; hence $\Delta p = -j\Delta v$ , where $\Delta$ denotes the change in a quantity in passing through the segment. The difference in the energy flux density ( $w + i2v^{3}/j$ ) is q. Writing $w = \gamma p/(\gamma - 1)\rho = \gamma p v/(\gamma - 1)/j$ , we obtain (supposing $\Delta v$ and $\Delta p$ small) $v j \Delta v + \gamma (p \Delta v + v \Delta p)/(\gamma - 1) = q$ . Eliminating $\Delta p$ , we find $\Delta v = (\gamma - 1)q / \rho (c^{2} - v^{3})$ . We see that, in subsonic flow, the supply of heat accelerates the flow ( $\Delta v > 0$ ), while in supersonic flow it reterts it.

Writing the gas temperature as $T = \mu p / R \rho = \mu pv / R j$ (R being the gas constant), we find

$$
\Delta T = \frac {\mu}{R j} (v \Delta p + p \Delta v) = \frac {\mu (\gamma - 1) q}{R j (c ^ {2} - v ^ {2})} \left(\frac {c ^ {2}}{\gamma} - v ^ {2}\right).
$$

<!-- Source PDF p. 376 -->

For supersonic flow, this expression is always positive, and the gas temperature is increased; for subsonic flow, however, $\Delta T$ may be either positive or negative.

---
