## 题面

> [中文第 6 卷 · §55 · 第 1 题 · 原书 PDF 第 254 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch05-ex-s55-problems.tex) / [英文第 6 卷 · §55 · 第 1 题 · 原书 PDF 第 228 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch05-ex-s55-problems.tex)

流体在一根圆管中作泊肃叶流动，管壁保持在恒定温度 $T_0$。求稳态、充分发展管段中的流体温度分布。

## 解答

### 解题思路

抛物线速度剖面在管内产生黏性耗散，其强度由径向速度梯度决定。充分发展时温度只随半径变化，用径向导热平衡黏性生热，再施加轴线正则性和给定壁温。

### 黏性生热与径向导热

取管轴为 $z$ 轴，记管半径为 $R$，离轴距离为 $r$，截面平均流速为 $\bar v$。泊肃叶速度及其梯度为

$$
v_z(r)=2\bar v\left[1-\left(\frac rR\right)^2\right],
\qquad
\frac{\mathrm dv_z}{\mathrm dr}=-\frac{4\bar v}{R^2}r.
$$

充分发展的温度场 $T=T(r)$ 满足 $\boldsymbol v\cdot\nabla T=v_z\partial_zT=0$。记动力黏度为 $\eta=\rho\nu$，热导率为 $\varkappa=\rho c_p\chi$。这种单向剪切流的单位体积黏性生热率为 $\eta(\mathrm dv_z/\mathrm dr)^2$，稳态热平衡给出

$$
\varkappa\frac1r\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm dT}{\mathrm dr}\right)
+\eta\left(\frac{\mathrm dv_z}{\mathrm dr}\right)^2=0,
$$

即

$$
\frac1r\frac{\mathrm d}{\mathrm dr}
\left(r\frac{\mathrm dT}{\mathrm dr}\right)
=-\frac{16\bar v^2Pr}{c_pR^4}r^2,
\qquad Pr=\frac{\nu}{\chi}.
$$

### 积分与边界条件

乘以 $r$ 后积分，得到

$$
r\frac{\mathrm dT}{\mathrm dr}
=-\frac{4\bar v^2Pr}{c_pR^4}r^4+C_1.
$$

若 $C_1\ne0$，温度会含有在轴线发散的 $\ln r$ 项，故 $C_1=0$。再积分并代入 $T(R)=T_0$，得到

$$
\boxed{T(r)-T_0=\frac{\bar v^2Pr}{c_p}
\left[1-\left(\frac rR\right)^4\right].}
$$

管心温度最高，温度沿半径下降，热量经管壁流出。所给英文末式将四次方放在整个差式外，代入径向方程即得不到与 $r^2$ 成正比的热源。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. In cylindrical polar coordinates, with the z-axis along the axis of the pipe, we have $v_{z}=v=2\bar{v}[1-(r/R)^{2}]$ , where $\bar{v}$ is the mean velocity of the flow. Substitution in (55.3) gives the equation

$$
\frac {1}{r} \frac {\mathrm{d}}{\mathrm{d} r} \left(r \frac {\mathrm{d} T}{\mathrm{d} r}\right) = - \frac {1 6 \bar {v} ^ {2}}{R ^ {4}} \frac {v}{\chi c _ {p}} r ^ {2}.
$$

The solution finite at $r = 0$ and equal to $T_0$ for $r = R$ is

$$
T - T _ {0} = \bar {v} ^ {2} \frac {\mathbf {P}}{c _ {p}} \left[ 1 - \left(\frac {r}{R}\right) \right] ^ {4}.
$$

---
