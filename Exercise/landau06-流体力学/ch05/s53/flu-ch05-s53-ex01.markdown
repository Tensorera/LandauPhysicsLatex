## 题面

> [中文第 6 卷 · §53 · 第 1 题 · 原书 PDF 第 247 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s53-problems.tex) / [英文第 6 卷 · §53 · 第 1 题 · 原书 PDF 第 222 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s53-problems.tex)

流体沿半径为 $R$ 的圆管作泊肃叶流动，管壁温度沿管轴按线性规律变化。求流体中形成的定常温度分布。

## 解答

### 解题思路

泊肃叶速度只依赖于半径，而壁温在每个截面的轴向斜率都相同。在温度剖面已充分发展的管段，把温度写成局部壁温加上仅依赖半径的温差，就能用径向导热来平衡轴向平流。

### 建立并求解径向方程

取 $z$ 沿流向，$r$ 为到管轴的距离，壁温为 $T_w(z)=T_*+Az$，其中 $A$ 是给定斜率。设流体物性为常量，热扩散率为 $\chi=\varkappa/(\rho c_p)$，其中 $\varkappa$ 为热导率。在忽略黏性耗散发热的热传导模型中，定常轴对称温度满足

$$
v_z(r)\frac{\partial T}{\partial z}
=\chi\left[\frac{1}{r}\frac{\partial}{\partial r}
\left(r\frac{\partial T}{\partial r}\right)
+\frac{\partial^2T}{\partial z^2}\right].
$$

泊肃叶速度为 $v_z(r)=2\bar v(1-r^2/R^2)$，其中 $\bar v$ 是截面平均速度。令 $T=T_w(z)+f(r)$，轴向二阶导数为零，故

$$
\frac{1}{r}\frac{\mathrm d}{\mathrm dr}\left(rf'(r)\right)
=\frac{2\bar v A}{\chi}\left(1-\frac{r^2}{R^2}\right).
$$

乘以 $r$ 并从轴线积分，利用轴线处的正则性，有

$$
rf'(r)=\frac{2\bar v A}{\chi}
\left(\frac{r^2}{2}-\frac{r^4}{4R^2}\right).
$$

再从 $R$ 积分到 $r$，用 $f(R)=0$，得到

$$
\boxed{
T(r,z)=T_*+Az-\frac{\bar v A R^2}{2\chi}
\left[\frac34-\left(\frac rR\right)^2
+\frac14\left(\frac rR\right)^4\right].
}
$$

当 $A>0$ 时，该管段的流体比同一截面的管壁冷。所求剖面对应壁温线性变化且温差剖面已经沿程稳定的情形。若要确定有限管道的入口段温度，还需要给出入口条件。

### 壁面热流

取壁面流入流体的方向为热流的正方向。由于 $r$ 朝向管壁增大，傅里叶定律给出

$$
q_{\mathrm{入}}
=\varkappa f'(R)
=\frac{\varkappa\bar v A R}{2\chi}
=\boxed{\frac12\rho c_p\bar v RA}.
$$

每单位管长的壁面供热为 $2\pi Rq_{\mathrm{入}}=\rho c_p\pi R^2\bar v A$，恰等于单位管长上轴向焓流的增量。因此在给定 $\bar v$ 与 $A$ 时，热导率改变的是管内维持该热流所需的径向温差，壁面热流由轴向焓收支确定。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The conditions of the flow are the same at every cross-section of the pipe, and we can look for the temperature distribution in the form $T = Az + f(r)$ , where Az is the wall temperature; we use cylindrical polar coordinates, with the z-axis along the axis of the pipe. For the velocity we have, by (17.9), $v_{z} = v = 2\bar{v} \left(1 - r^{2}/R^{2}\right)$ , where $\bar{v}$ is the mean velocity. Substituting in (53.2), we find

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} f}{\mathrm{d} r}\right) = \frac {2 \bar {v} A}{\chi} \left[ 1 - \left(\frac {r}{R}\right) ^ {2} \right].
$$

The solution of this equation which is finite for r = 0 and zero for r = R is

$$
f (r) = - \frac {\bar {v} A R ^ {2}}{2 \chi} \left[ \frac {3}{4} - \left(\frac {r}{R}\right) ^ {2} + \frac {1}{4} \left(\frac {r}{R}\right) ^ {4} \right].
$$

The heat flux density is

$$
q = \kappa [ \partial T / \partial r ] _ {R} = \frac {1}{2} \rho c _ {p} \bar {v} R A.
$$

It is independent of the thermal conductivity.

---
