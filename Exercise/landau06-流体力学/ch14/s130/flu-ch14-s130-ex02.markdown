## 题面

> [中文第 6 卷 · §130 · 第 2 题 · 原书 PDF 第 572 页 · TeX](../../../../ConvertedLatex%28CN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex) / [英文第 6 卷 · §130 · 第 2 题 · 原书 PDF 第 511 页 · TeX](../../../../ConvertedLatex%28EN%29/06Fluid%20Mechanics/chapters/ch14-ex-s130-problems.tex)

爆轰波从管道的开口端出发，沿管道向初始静止的未燃气体传播。求管内气体的运动及开口处的流出速度。

## 解答

### 解题思路

爆轰波后紧邻产物的状态仍决定稀疏波中速度与声速的关系。把该稀疏波延伸到管口，在 $x/t=0$ 处用特征关系求流出速度。

### 稀疏波分布和管口流速

取管口为 $x=0$，管道内部为 $x>0$。爆轰波以查普曼–儒盖速度 $v_1$ 向管内传播，前方未燃气体静止。爆轰波相对于紧邻产物的速度 $v_2$ 等于产物当地的声速，而产物相对于管道的速度为 $v_1-v_2$。因此同第 1 题一样，设产物比热比为 $\gamma_2$，有

$$
c=c_0+\frac{\gamma_2-1}{2}u,\qquad
c_0=\frac{\gamma_2+1}{2}v_2-\frac{\gamma_2-1}{2}v_1.
$$

在题设的自由流出解中，稀疏波从爆轰波一直延伸到开口（图 133(b)）。由向右特征速度 $\xi=x/t=u+c$，可得管内产物的速度分布

$$
u(x,t)=\frac{2}{\gamma_2+1}\left(\frac{x}{t}-c_0\right),
\qquad 0\le x<v_1t.
$$

在 $x=c_0t$ 处速度过零，其左侧的产物向管口流，右侧的产物沿爆轰波传播方向流。整个产物区的密度和压强分别满足 $\rho/\rho_2=(c/v_2)^{2/(\gamma_2-1)}$ 和 $p/p_2=(c/v_2)^{2\gamma_2/(\gamma_2-1)}$，其中 $p_2,\rho_2$ 为紧邻爆轰波后的值。$x>v_1t$ 处未燃气体静止。

管口处 $\xi=0$，所以 $u(0,t)=-c(0,t)$，即气体以当地声速向外流出。其流出速度的大小为

$$
\boxed{-u(0,t)=\frac{2c_0}{\gamma_2+1}}.
$$

强爆轰时 $c_0\simeq v_1/2$，流出速度大小约为 $v_1/(\gamma_2+1)$，与紧邻爆轰波后的产物流速大小相等，方向相反。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The velocities $v_{1}$ and $v_{2}$ are determined as in the previous case, and so $c_{0}$ is the same also. The rarefaction wave, however, now extends, not to the point where $v = 0$ , but to the end of the pipe ( $x = 0$ , Fig. 133b). We see from the formula $x / t = v + c$ (99.5) that the gas leaves the open end of the pipe with a velocity $v = -c$ equal to the local velocity of sound. Putting $-v = c = c_{0} + \frac{1}{2} (\gamma_{2} - 1)v$ , we therefore find the velocity of outflow to be $[-v]_{x=0} = 2c_{0} / (\gamma_{2} + 1)$ . For a strong detonation wave this velocity is $v_{1} / (\gamma_{2} + 1)$ , equal in magnitude to that of the gas just behind it.

---
