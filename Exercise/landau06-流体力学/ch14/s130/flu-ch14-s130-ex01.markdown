## 题面

> [中文第 6 卷 · §130 · 第 1 题 · 原书 PDF 第 571 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex) / [英文第 6 卷 · §130 · 第 1 题 · 原书 PDF 第 511 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex)

爆轰波从管道的封闭端出发，沿管道向初始静止的未燃气体传播。求管内气体的运动。

## 解答

### 解题思路

查普曼–儒盖条件给出爆轰波后紧邻产物的速度和声速，封闭端则要求气体速度为零。用向前传播的自相似稀疏波连接这两个状态，并用特征速度确定稀疏波的两条边界。

### 爆轰波及其后方的稀疏波

取封闭端为 $x=0$，爆轰波沿 $x$ 正方向传播。设 $v_1$ 为爆轰波相对于前方静止气体的速度，$v_2$ 为它相对于紧邻已燃气体的速度，$\gamma_2$ 为产物的比热比。于是爆轰波在 $x=v_1t$，紧邻波后的气体在管道参考系中的速度为 $u_2=v_1-v_2$，声速由查普曼–儒盖条件给出 $c_2=v_2$。

若要由给定的初温求波速，可令 $a=p_1V_1=(\gamma_1-1)c_{v1}T_1$，$H=q+\gamma_1a/(\gamma_1-1)$。由爆轰的动量跃变及查普曼–儒盖条件，

$$
v_2=\frac{\gamma_2}{\gamma_2+1}\left(v_1+\frac{a}{v_1}\right),
\qquad
\frac{\gamma_2+1}{2(\gamma_2-1)}v_2^2=H+\frac{v_1^2}{2}.
$$

消去 $v_2$，取对应爆轰的较大波速根，得

$$
v_1^2=W+\sqrt{W^2-\gamma_2^2a^2},\qquad
W=(\gamma_2^2-1)H-\gamma_2^2a.
$$

在爆轰波后的光滑流动中，产物等熵膨胀。记气体相对管道的速度为 $u$，声速为 $c$，自相似坐标为 $\xi=x/t$。对向右展开的稀疏波，变化发生在特征线 $\xi=u+c$ 上，同时另一族黎曼不变量 $u-2c/(\gamma_2-1)$ 保持恒定。因此

$$
c=c_0+\frac{\gamma_2-1}{2}u,\qquad
\xi=c_0+\frac{\gamma_2+1}{2}u,
$$

其中 $c_0$ 是同一等熵关系上 $u=0$ 时的声速。在波后用 $c=v_2$、$u=u_2$ 匹配，得到

$$
c_0=\frac{\gamma_2+1}{2}v_2-\frac{\gamma_2-1}{2}v_1.
$$

扇形区的前边界满足 $\xi=u_2+c_2=v_1$，恰与爆轰波相接。后边界在 $u=0$ 处，故以速度 $c_0$ 向前传播。

### 管内的速度和热力学分布

对 $t>0$，速度分布如图 133(a) 所示，即

$$
\boxed{
u(x,t)=
\begin{cases}
0, & 0\le x<c_0t \quad \text{（静止产物）},\\[2pt]
\dfrac{2}{\gamma_2+1}\left(\dfrac{x}{t}-c_0\right),
    & c_0t\le x<v_1t \quad \text{（稀疏波）},\\[6pt]
0, & x>v_1t \quad \text{（未燃气体）}.
\end{cases}}
$$

以紧邻爆轰波后的 $p_2,\rho_2$ 为基准，产物中的声速、密度和压强可由

$$
c=c_0+\frac{\gamma_2-1}{2}u,\qquad
\frac{\rho}{\rho_2}=\left(\frac{c}{v_2}\right)^{2/(\gamma_2-1)},\qquad
\frac{p}{p_2}=\left(\frac{c}{v_2}\right)^{2\gamma_2/(\gamma_2-1)}
$$

确定。静止产物区取 $c=c_0$。强爆轰极限下，$v_2\simeq\gamma_2v_1/(\gamma_2+1)$，所以 $c_0\simeq v_1/2$。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The velocity $v_{1}$ of the detonation wave relative to the gas at rest in front of it, and its velocity $v_{2}$ relative to the burnt gas just behind it, are given in terms of the temperature $T_{1}$ by formulae (129.11), (129.12); $v_{1}$ is also the velocity of the wave relative to the pipe, so that its coordinate is $x = v_{1} t$ . The velocity (relative to the pipe) of the combustion products at the detonation wave is $v_{1} - v_{2}$ . The velocity $v_{2}$ equals the local velocity of sound. Since the velocity of sound is related to the gas velocity v in a similarity rarefaction wave by $c = c_{0} + \frac{1}{2}(\gamma - 1)v$ , we have $v_{2} = c_{0} + \frac{1}{2}(\gamma_{2} - 1)(v_{1} - v_{2})$ , whence $c_{0} = \frac{1}{2}(\gamma_{2} + 1)v_{2} - \frac{1}{2}(\gamma_{2} - 1)v_{1}$ . For a strong detonation wave we have, by (129.14), simply $c_{0} = \frac{1}{2}v_{1}$ . The quantity $c_{0}$ is the velocity of the backward boundary of the rarefaction wave. The velocity varies linearly between the two boundaries (Fig. 133a).

---
