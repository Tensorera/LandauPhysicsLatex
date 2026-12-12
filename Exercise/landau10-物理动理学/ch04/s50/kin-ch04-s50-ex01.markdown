## 题面

> [中文第 10 卷 · §50 · 第 1 题 · 原书 PDF 第 205 页 · TeX](../../../../ConvertedLatex%28CN%29/10Physical%20Kinetics/chapters/ch04-ex-s50-problems.tex) / [英文第 10 卷 · §50 · 第 1 题 · 原书 PDF 第 217 页 · TeX](../../../../ConvertedLatex%28EN%29/10Physical%20Kinetics/chapters/ch04-ex-s50-problems.tex)

电子温度满足 $T_{\mathrm e}\gg mc^2$，离子温度满足 $T_{\mathrm i}\ll Mc^2$，其中 $m$ 和 $M$ 分别为电子和离子的质量。求电子向离子传递能量的速率。采用高斯单位制，温度以能量为单位。

## 解答

### 解题思路

极端相对论性电子的速率可取 $c$，因此可以直接用小角库仑冲量求慢离子的动量扩散系数。把离子碰撞方程的扩散项和由详细平衡确定的漂移项一起取能量矩，就能保留完整的温度依赖。

### 离子的动量扩散与能量增益

设电子电荷为 $-e$，离子电荷为 $ze$，两者数密度分别为 $N_{\mathrm e}$ 和 $N_{\mathrm i}$。在库仑对数近似下，冲量参数为 $b$ 的碰撞传递的横向动量大小为

$$
q_\perp=\int_{-\infty}^{\infty}
\frac{ze^2 b}{(b^2+c^2t^2)^{3/2}}\,dt
=\frac{2ze^2}{bc}.
$$

离子热速远小于 $c$，电子入射方向各向同性。记 $\mathsf B$ 为离子的动量扩散张量，定义为单位时间动量增量协方差的一半。对入射方向平均后，$\mathsf B$ 为各向同性张量，其迹为

$$
\operatorname{tr}\mathsf B
=\frac12N_{\mathrm e}c\int 2\pi b\,db\,q_\perp^2
=\frac{4\pi z^2e^4N_{\mathrm e}L}{c},
$$

其中 $L=\int db/b$ 是库仑对数。这个标量是张量的迹，每个对角分量等于迹的三分之一。

对离子分布 $f_{\mathrm i}(\boldsymbol P)$，详细平衡要求温度为 $T_{\mathrm e}$ 的离子麦克斯韦分布使碰撞通量为零。因此，以 $\boldsymbol V=\boldsymbol P/M$ 记离子速度，碰撞方程为

$$
\frac{\partial f_{\mathrm i}}{\partial t}
=\frac{\partial}{\partial P_\alpha}
\left[
\mathsf B_{\alpha\beta}
\left(\frac{\partial f_{\mathrm i}}{\partial P_\beta}
     +\frac{V_\beta}{T_{\mathrm e}}f_{\mathrm i}\right)
\right].
$$

乘以 $P^2/(2M)$ 并分部积分，再代入离子实际温度 $T_{\mathrm i}$ 下的麦克斯韦分布，得到

$$
\begin{aligned}
\frac{dE_{\mathrm i}}{dt}
&=\left(\frac1{T_{\mathrm i}}-\frac1{T_{\mathrm e}}\right)
   \int V_\alpha\mathsf B_{\alpha\beta}V_\beta f_{\mathrm i}\,d^3P\\
&=\frac{N_{\mathrm i}}{M}
  \left(1-\frac{T_{\mathrm i}}{T_{\mathrm e}}\right)\operatorname{tr}\mathsf B,
\end{aligned}
$$

第二步用了 $\langle V_\alpha V_\beta\rangle=(T_{\mathrm i}/M)\delta_{\alpha\beta}$。因此单位体积的能量传递率为

$$
\boxed{
\frac{dE_{\mathrm i}}{dt}
=-\frac{dE_{\mathrm e}}{dt}
=\left(1-\frac{T_{\mathrm i}}{T_{\mathrm e}}\right)
 \frac{4\pi z^2e^4N_{\mathrm i}N_{\mathrm e}L}{Mc}
}.
$$

结果只用了两组分的相对论性和非相对论性温度条件以及小角碰撞近似，无需对温差作线性展开。

### 电子温度的变化率

极端相对论性电子的能量近似为 $pc$。经典平衡分布的径向权重为 $p^2e^{-pc/T_{\mathrm e}}\,dp$，所以平均能量为 $3T_{\mathrm e}$。在电子数密度固定时，$E_{\mathrm e}=3N_{\mathrm e}T_{\mathrm e}$，从而

$$
\frac{dT_{\mathrm e}}{dt}
=-\frac{4\pi z^2e^4N_{\mathrm i}L}{3McT_{\mathrm e}}
  (T_{\mathrm e}-T_{\mathrm i}).
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The calculations in §42 remain valid as far as (42.3). We take the $B_{\alpha \beta}^{(n)}$ from (50.4) and (50.6) with $v' = c$ :

$$
B _ {\alpha \beta} ^ {(n)} = 4 \pi e ^ {4} z ^ {2} L / c.
$$

The result is

$$
\frac {d E _ {i}}{d t} = - \frac {d E _ {e}}{d t} = \left(1 - \frac {T _ {i}}{T _ {e}}\right) \frac {4 \pi z ^ {2} e ^ {4} N _ {i} N _ {e} L}{M c}.
$$

Expressing the energy of ultra-relativistic electrons in terms of their temperature by $E_{e} = 3T_{e}N_{e}$ (see SP I, §44, Problem), we obtain

$$
\frac {d T _ {e}}{d t} = - (T _ {e} - T _ {i}) \frac {4 \pi 2 ^ {2} e ^ {4} N _ {i} L}{3 M c T _ {e}},
$$

---
