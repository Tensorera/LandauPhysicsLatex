## 题面

> [中文第 2 卷 · §100 · 第 5 题 · 原书 PDF 第 352 页 · TeX](../../../../ConvertedLatex%28CN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch12-ex-s100-problems.tex) / [英文第 2 卷 · §100 · 第 3 题 · 原书 PDF 第 312 页 · TeX](../../../../ConvertedLatex%28EN%29/02The%20Classical%20Theory%20of%20Fields/chapters/ch11-ex-s100-problems.tex)

求共动参考系中物质内部的中心对称引力场方程。物质取为理想流体，其局部静止系中的能量密度为 $\varepsilon$，各方向压强均为 $p$。允许引力场与流体随时间变化。

## 解答

### 解题思路

用径向坐标标记流体壳层，再令时间坐标与径向坐标正交，共动系中的能量动量张量便是对角的。把度规拆成时间—径向部分和面积半径随时空变化的球面部分，可以用面积半径的一阶、二阶导数组织爱因斯坦方程。

### 共动坐标与物质张量

用 $R$ 标记流体壳层，使每个流体元的 $R$ 保持不变。中心对称性使流体四速度只有时间和径向分量，在这个二维时空中可局部选择与四速度正交的时间切片，从而消去 $\mathrm dR\,\mathrm d\tau$ 项。令 $x^0=c\tau$，度规可写成

$$
\mathrm ds^2=e^\nu(\mathrm dx^0)^2-e^\lambda\mathrm dR^2
-e^\mu\left(\mathrm d\theta^2+\sin^2\theta\,\mathrm d\varphi^2\right),
$$

其中 $\nu,\lambda,\mu$ 都是 $R,\tau$ 的函数。撇号表示对 $R$ 微分，点表示对 $x^0=c\tau$ 微分。剩余的坐标自由度是分别重标 $R$ 和 $\tau$，即 $R=R(\widetilde R)$、$\tau=\tau(\widetilde\tau)$。

四速度满足 $u^iu_i=1$，在共动坐标中 $u^i=e^{-\nu/2}\delta^i_0$。由 $T^i{}_j=(\varepsilon+p)u^iu_j-p\delta^i_j$ 可得

$$
T^i{}_j=\operatorname{diag}(\varepsilon,-p,-p,-p).
$$

记 $\kappa=8\pi k/c^4$，采用 $G^i{}_j=\kappa T^i{}_j$。

### 由球面对称度规求爱因斯坦张量

记时间—径向二维度规为 $h_{ab}=\operatorname{diag}(e^\nu,-e^\lambda)$，其中 $a,b=0,1$，面积半径为 $S=e^{\mu/2}$。令 $H_{ab}=\nabla^{(h)}_a\nabla^{(h)}_b S$，$\Box_hS=h^{ab}H_{ab}$，$X=h^{ab}\partial_aS\,\partial_bS$。若 $s_{AB}$ 为单位球面度规，则联络的混合项为

$$
\Gamma^a_{AB}=S h^{ab}\partial_bS\,s_{AB},
\qquad
\Gamma^A_{aB}=\frac{\partial_a S}{S}\delta^A_B.
$$

第一项与第二项共同给时间—径向里奇张量贡献 $-2H_{ab}/S$，其中 2 来自两个角方向。角向里奇张量还含单位球面曲率。合并得到

$$
R_{ab}=R_{ab}[h]-\frac{2H_{ab}}S,
\qquad
R^A{}_B=-\frac{1+S\Box_hS+X}{S^2}\delta^A_B.
$$

对这两部分取迹，再用二维恒等式 $R_{ab}[h]=\tfrac12 h_{ab}\mathcal R[h]$，得到

$$
\begin{aligned}
G^a{}_b&=-\frac{2H^a{}_b}{S}
+\delta^a_b\left(\frac{2\Box_hS}{S}+\frac{1+X}{S^2}\right),\\
G^\theta{}_\theta&=G^\varphi{}_\varphi
=\frac{\Box_h S}{S}-\frac{\mathcal R[h]}2.
\end{aligned}
$$

这里 $\mathcal R[h]$ 是二维度规 $h$ 的曲率标量。用 $h$ 的联络计算 $H_{ab}$，有

$$
\begin{aligned}
H_{00}&=\ddot S-\frac{\dot\nu}{2}\dot S
-\frac12 e^{\nu-\lambda}\nu' S',\\
H_{11}&=S''-\frac{\lambda'}2 S'
-\frac12 e^{\lambda-\nu}\dot\lambda\,\dot S,\\
H_{01}&=\dot S'-\frac{\nu'}2\dot S-\frac{\dot\lambda}2 S'.
\end{aligned}
$$

同一二维联络给出

$$
\frac{\mathcal R[h]}2
=\frac14 e^{-\lambda}\left(2\nu''+\nu'^2-\nu'\lambda'\right)
-\frac14 e^{-\nu}\left(2\ddot\lambda+\dot\lambda^2-\dot\nu\dot\lambda\right).
$$

### 压强、能量密度与零径向通量方程

用 $\dot S/S=\dot\mu/2$、$S'/S=\mu'/2$ 展开。径向压强来自 $-G^1{}_1=\kappa p$，即 $-2e^{-\nu}H_{00}/S-(1+X)/S^2=\kappa p$，所以

$$
\boxed{
\kappa p=
\frac12e^{-\lambda}\left(\frac{\mu'^2}{2}+\mu'\nu'\right)
-e^{-\nu}\left(\ddot\mu-\frac12\dot\mu\dot\nu+\frac34\dot\mu^2\right)
-e^{-\mu}.
}
$$

角向压强来自 $-G^\theta{}_\theta=\kappa p$。用 $\Box_hS=e^{-\nu}H_{00}-e^{-\lambda}H_{11}$，得到

$$
\boxed{
\begin{aligned}
\kappa p={}&
\frac14e^{-\lambda}
\left(2\nu''+\nu'^2+2\mu''+\mu'^2-\mu'\lambda'
-\nu'\lambda'+\mu'\nu'\right)\\
&+\frac14e^{-\nu}
\left(\dot\lambda\dot\nu+\dot\mu\dot\nu-\dot\lambda\dot\mu
-2\ddot\lambda-\dot\lambda^2-2\ddot\mu-\dot\mu^2\right).
\end{aligned}
}
$$

由 $G^0{}_0=\kappa\varepsilon$，即 $-2e^{-\lambda}H_{11}/S+(1+X)/S^2=\kappa\varepsilon$，得到

$$
\boxed{
\kappa\varepsilon=
-e^{-\lambda}\left(\mu''+\frac34\mu'^2-\frac12\mu'\lambda'\right)
+\frac12e^{-\nu}\left(\dot\lambda\dot\mu+\frac{\dot\mu^2}{2}\right)
+e^{-\mu}.
}
$$

共动系中的径向能量通量为零，故 $G^1{}_0=2e^{-\lambda}H_{01}/S=0$，也就是

$$
\boxed{
0=\frac12e^{-\lambda}
\left(2\dot\mu'+\dot\mu\,\mu'-\dot\lambda\,\mu'-\nu'\dot\mu\right).
}
$$

能量密度式的时间项中是 $\dot\lambda\dot\mu$。两因子都必须带点，才能与同一括号内的 $\dot\mu^2$ 有相同量纲。取平直时空的球坐标形式 $e^\nu=e^\lambda=1$、$e^\mu=R^2$，以上各式右端均为零。

### 流体守恒与状态方程

对共动系中的对角张量计算 $\nabla_i T^i{}_j=0$。时间分量中的空间联络之和为 $\Gamma^1_{10}+\Gamma^2_{20}+\Gamma^3_{30}=(\dot\lambda+2\dot\mu)/2$，给出能量守恒。径向分量中各向同性压强使空间联络项相消，剩下 $\Gamma^0_{01}=\nu'/2$ 乘以 $\varepsilon+p$。得到

$$
\boxed{
\dot\varepsilon+\frac{\varepsilon+p}{2}(\dot\lambda+2\dot\mu)=0,
\qquad
p'+\frac{\varepsilon+p}{2}\nu'=0.
}
$$

若 $p=p(\varepsilon)$ 且 $\varepsilon+p\ne0$，固定 $R$ 积分第一式，固定 $\tau$ 积分第二式，得到

$$
\boxed{
\lambda+2\mu=-2\int\frac{\mathrm d\varepsilon}{\varepsilon+p(\varepsilon)}+f_1(R),
\qquad
\nu=-2\int\frac{\mathrm dp}{\varepsilon+p}+f_2(\tau).
}
$$

第二个积分沿状态方程取值。局部重标 $R$ 会给 $\lambda$ 加上 $2\ln|\mathrm dR/\mathrm d\widetilde R|$，重标 $\tau$ 会给 $\nu$ 加上 $2\ln|\mathrm d\tau/\mathrm d\widetilde\tau|$，故可利用这两项坐标自由度局部指定相应的积分函数。在 $\varepsilon+p=0$ 的区域应使用未除以 $\varepsilon+p$ 的守恒式。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

Solution: We make use of the two possible transformations of the coordinates $r, t$ in the element of interval (97.1) in order to, first, make the coefficient $a(r, t)$ of drdt vanish, and second, to make the radial velocity of the matter vanish at each point (because of the central symmetry, other components of the velocity are not present). After this is done, $r$ and $t$ can still be subjected to an arbitrary transformation of the form $r = r(r')$ and $t = t(t')$ .

We denote the radial coordinate and time selected in this way by $R$ and $\tau$ , and the coefficients $h, k, l$ , by $-e^{\lambda}, -e^{\mu}, e^{\nu}$ , respectively (where $\lambda, \mu$ and $\nu$ are functions of $R$ and $\tau$ ). We then have for the line element:

$$
d s ^ {2} = c ^ {2} e ^ {\nu} d \tau^ {2} - e ^ {\lambda} d R ^ {2} - e ^ {\mu} (d \theta^ {2} + \sin^ {2} \theta d \varphi^ {2}).\tag{1}
$$

In the comoving reference system the components of the energy-momentum tensor are:

$$
T _ {0} ^ {0} = \varepsilon , \quad T _ {1} ^ {1} = T _ {2} ^ {2} = T _ {3} ^ {3} = - p.
$$

A quite lengthy calculation leads to the following field equations:

$$
- \frac {8 \pi k}{c ^ {4}} T _ {1} ^ {1} = \frac {8 \pi k}{c ^ {4}} p = \frac {1}{2} e ^ {- \lambda} \left(\frac {\mu^ {\prime 2}}{2} + \mu^ {\prime} v ^ {\prime}\right) - e ^ {- v} \left(\ddot {\mu} - \frac {1}{2} \dot {\mu} \dot {v} + \frac {3}{4} \dot {\mu} ^ {2}\right) - e ^ {- \mu},\tag{2}
$$

$$
- \frac {8 \pi k}{c ^ {4}} T _ {2} ^ {2} = \frac {8 \pi k}{c ^ {4}} p = \frac {1}{4} e ^ {- \lambda (2 v ^ {\prime \prime} + v ^ {\prime 2} + 2 \mu^ {\prime \prime} + \mu^ {\prime 2} - \mu^ {\prime} \lambda^ {\prime} - v ^ {\prime} \lambda^ {\prime} + \mu^ {\prime} v ^ {\prime}) +}
$$

$$
+ \frac {1}{4} e ^ {- v} (\dot {\lambda} \dot {v} + \dot {\mu} \dot {v} - \dot {\lambda} \dot {\mu} - 2 \ddot {\lambda} - \dot {\lambda} ^ {2} - 2 \ddot {\mu} - \dot {\mu} ^ {2}),\tag{3}
$$

$$
\frac {8 \pi k}{c ^ {4}} T _ {0} ^ {0} = \frac {8 \pi k}{c ^ {4}} \varepsilon = - e ^ {- \lambda} \left(\mu^ {\prime \prime} + \frac {3}{4} \mu^ {\prime 2} - \frac {\mu^ {\prime} \lambda^ {\prime}}{2}\right) + \frac {1}{2} e ^ {- \nu} \left(\lambda \dot {\mu} + \frac {\dot {\mu} ^ {2}}{2}\right) + e ^ {- \mu},\tag{4}
$$

$$
\frac {8 \pi k}{c ^ {4}} T _ {0} ^ {1} = 0 = \frac {1}{2} e ^ {- \lambda} (2 \dot {\mu} ^ {\prime} + \dot {\mu} \mu^ {\prime} - \dot {\lambda} \mu^ {\prime} - \nu^ {\prime} \dot {\mu})\tag{5}
$$

(where the prime denotes differentiation with respect to $R$ , and the dot with respect to $c\tau$ ).

General relations for the $\lambda,\mu,\nu$ can be easily found if we start from the equations $T_{i;k}^{k}=0$, which are contained in the field equations. Using formula (86.11) we get the following two equations:

$$
\dot {\lambda} + 2 \dot {\mu} = - \frac {2 \dot {\varepsilon}}{p + \varepsilon}, \quad v ^ {\prime} = - \frac {2 p ^ {\prime}}{p + \varepsilon}.\tag{6}
$$

If $p$ is known as a function of $\varepsilon$ , equation (6) is integrated in the form:

$$
\lambda + 2 \mu = - 2 \int \frac {d \varepsilon}{p + \varepsilon} + f _ {1} (R), \quad \nu = - 2 \int \frac {d p}{p + \varepsilon} + f _ {2} (\tau),\tag{7}
$$

where the functions $f_{1}(R)$ and $f_{2}(\tau)$ can be chosen arbitrarily in view of the possibility of making arbitrary transformations of the type $R = R(R')$ and $\tau = \tau (\tau')$ .

[Source: The Classical Theory of Fields, §100, Problem 3, English PDF pp. 312–313.]

---
