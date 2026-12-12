## 题面

> [中文第 6 卷 · §129 · 第 1 题 · 原书 PDF 第 565 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s129-problems.tex) / [英文第 6 卷 · §129 · 第 1 题 · 原书 PDF 第 506 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s129-problems.tex)

设强爆轰波对应于查普曼–儒盖点，其前阵面是激波。求紧邻该激波后方的气体的各热力学量。

## 解答

### 解题思路

紧邻前导激波之后，气体已受压缩，但尚未反应，因此该状态由未燃气体的普通激波绝热线和爆轰波的动量守恒直线共同确定。先用查普曼–儒盖条件求质量通量，再用这个通量计算前导激波后的状态。

### 查普曼–儒盖爆轰的质量通量

以 1 表示波前未燃气体，$1'$ 表示刚过前导激波的未燃气体，2 表示反应完成后的产物。$V=1/\rho$ 为比体积，$v$ 为相对于波阵面的流速大小。用定比热理想气体模型，$\gamma_i=c_{pi}/c_{vi}$，$p_iV_i=(\gamma_i-1)c_{vi}T_i$，记 $q>0$ 为单位质量气体的反应放热。则整个爆轰波满足

$$
j=\frac{v_1}{V_1}=\frac{v_2}{V_2},\qquad
p_2-p_1=j^2(V_1-V_2),\qquad
h_2+\frac{v_2^2}{2}=h_1+\frac{v_1^2}{2}+q,
$$

其中 $h_i=\gamma_i p_iV_i/(\gamma_i-1)$ 是显热焓。查普曼–儒盖条件是产物相对波阵面的速度等于当地声速，即 $v_2^2=\gamma_2p_2V_2$。因此 $j^2V_2=\gamma_2p_2$，代入动量方程得

$$
p_2=\frac{p_1+j^2V_1}{\gamma_2+1},\qquad
v_2=\frac{\gamma_2}{\gamma_2+1}
\left(v_1+\frac{p_1V_1}{v_1}\right).
$$

在强爆轰极限，取 $p_1V_1\ll v_1^2$、$h_1\ll q$。这时 $v_2\simeq\gamma_2v_1/(\gamma_2+1)$，且 $h_2=v_2^2/(\gamma_2-1)$。能量方程化为

$$
q\simeq
\frac{\gamma_2+1}{2(\gamma_2-1)}v_2^2-\frac{v_1^2}{2}
\simeq\frac{v_1^2}{2(\gamma_2^2-1)}.
$$

于是 $v_1^2\simeq 2(\gamma_2^2-1)q$，以及 $p_2\simeq v_1^2/[(\gamma_2+1)V_1]$。

### 紧邻前导激波之后的状态

在图 132 的 $p$–$V$ 平面上，状态 $1'$ 对应点 $e$，即查普曼–儒盖切线 $aO$ 的延长线与未燃气体激波绝热线（虚线）在压缩侧的交点。前导激波内尚未发生反应，所以它的能量跃变条件为 $h'_1-h_1=(p'_1-p_1)(V_1+V'_1)/2$。代入未燃气体的焓，整理得

$$
\frac{V'_1}{V_1}
=\frac{(\gamma_1+1)p_1+(\gamma_1-1)p'_1}
       {(\gamma_1-1)p_1+(\gamma_1+1)p'_1},
\qquad
p'_1-p_1=j^2(V_1-V'_1).
$$

强爆轰的前导激波满足 $p'_1\gg p_1$，故 $V'_1/V_1\simeq(\gamma_1-1)/(\gamma_1+1)$。再用动量方程和状态方程，有

$$
p'_1\simeq\frac{2v_1^2}{(\gamma_1+1)V_1},\qquad
T'_1=\frac{p'_1V'_1}{(\gamma_1-1)c_{v1}}
\simeq\frac{2v_1^2}{(\gamma_1+1)^2c_{v1}}.
$$

代入 $v_1^2$，得到所求的压强、比体积和温度的强波近似，密度为 $\rho'_1=1/V'_1$。

$$
\boxed{
\frac{p'_1}{p_1}\simeq
\frac{4(\gamma_2^2-1)q}{(\gamma_1^2-1)c_{v1}T_1},\qquad
\frac{V'_1}{V_1}\simeq\frac{\gamma_1-1}{\gamma_1+1},\qquad
T'_1\simeq\frac{4(\gamma_2^2-1)q}{(\gamma_1+1)^2c_{v1}}
}.
$$

与反应完成后的压强 $p_2$ 相比，前导激波后的压强为

$$
\boxed{\frac{p'_1}{p_2}\simeq\frac{2(\gamma_2+1)}{\gamma_1+1}}.
$$

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Immediately behind the shock wave we have unburnt gas, and its state is represented by the point e where the tangent aO produced (Fig. 132) intersects the shock adiabatic of gas 1, shown dashed. Denoting the coordinates of this point by $(p_{1}^{\prime}, V_{1}^{\prime})$ , we have, firstly, by equation (89.1) for the shock adiabatic of gas 1,

$$
\frac {V _ {1} ^ {\prime}}{V _ {1}} = \frac {(\gamma_ {1} + 1) p _ {1} + (\gamma_ {1} - 1) p _ {1} ^ {\prime}}{(\gamma_ {1} - 1) p _ {1} + (\gamma_ {1} + 1) p _ {1} ^ {\prime}}
$$

and, secondly, $(p_1' - p_1) / (V_1 - V_1') = j^2 = v_1^2 / V_1^2$ . Taking $v_1$ from (129.14), we obtain

$$
p _ {1} ^ {\prime} = p _ {1} \frac {4 (\gamma_ {2} ^ {2} - 1)}{\gamma_ {1} ^ {2} - 1} \frac {q}{c _ {r 1} T _ {1}}, \quad V _ {1} ^ {\prime} = V _ {1} \frac {\gamma_ {1} - 1}{\gamma_ {1} + 1},
$$

$$
T _ {1} ^ {\prime} = \frac {q}{c _ {r 1}} \frac {4 (\gamma_ {2} ^ {2} - 1)}{(\gamma_ {1} + 1) ^ {2}}.
$$

The ratio of the pressure $p_{1}$ to the pressure $p_{2}$ behind the detonation wave is

$$
p _ {1} ^ {\prime} / p _ {2} = 2 (\gamma_ {2} + 1) / (\gamma_ {1} + 1).
$$

---
