## 题面

> [中文第 7 卷 · §27 · 第 4 题 · 原书 PDF 第 143 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex) / [英文第 7 卷 · §27 · 第 4 题 · 原书 PDF 第 140 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s27-problems.tex)

求各向同性介质中一条直线刃型位错周围的弹性形变。取 $z$ 轴沿位错线，位错线的定向矢量 $\boldsymbol{\tau}$ 取 $z$ 轴负方向。本题及以下各直线位错题均采用这一约定。

## 解答

### 解题思路

位移绕位错芯一周必须累积一个伯格斯矢量，因此先用极角构造具有正确跳变的位移，再加上单值的修正使介质达到平衡。修正场的方程等价于无限介质受一条集中力线作用的弹性方程，可以沿位错线积分三维格林张量。

### 位移的多值部分和平衡方程

令伯格斯矢量为 $\boldsymbol b=b\boldsymbol e_x$，泊松比为 $\nu$，剪切模量为 $\mu$。取无外加应力的无限介质。由沿 $z$ 方向的平移对称性和刃型位错的几何条件，可取 $u_z=0$，且 $u_x,u_y$ 均与 $z$ 无关。这是平面应变问题。

设 $\boldsymbol r=x\boldsymbol e_x+y\boldsymbol e_y$，$r=|\boldsymbol r|$，$\varphi$ 为从 $x$ 轴正向起算的极角。位错的平衡方程为

$$
\Delta\boldsymbol u+\frac{1}{1-2\nu}\nabla(\nabla\cdot\boldsymbol u)
=-b\boldsymbol e_y\,\delta^{(2)}(\boldsymbol r),
$$

其中右端来自 $\boldsymbol\tau\times\boldsymbol b=-b\boldsymbol e_y$。把位移写成 $\boldsymbol u=\boldsymbol u^{(0)}+\boldsymbol w$，取

$$
u_x^{(0)}=\frac{b}{2\pi}\varphi,\qquad
u_y^{(0)}=\frac{b}{2\pi}\ln\frac r{r_0},
$$

其中 $r_0$ 是任意参考长度。绕芯逆时针一周时，$\varphi$ 增加 $2\pi$，所以位移增量为 $b\boldsymbol e_x$。对于复对数 $\log(x+iy)$，极角是虚部，$\ln r$ 是实部。中文材料把两者的次序写反了。

对多值位移取各局部分支的弹性导数，有

$$
\partial_x\varphi=-\frac{y}{r^2},\qquad
\partial_y\varphi=\frac{x}{r^2},\qquad
\partial_y\ln r=\frac{y}{r^2}.
$$

故 $\nabla\cdot\boldsymbol u^{(0)}=0$。$\nabla\varphi$ 沿圆周切向，对围住原点的小圆没有法向通量，所以 $\Delta\varphi=0$。而 $\nabla\ln r$ 穿过小圆的通量为 $2\pi$，故 $\Delta\ln r=2\pi\delta^{(2)}(\boldsymbol r)$。于是单值修正满足

$$
\Delta\boldsymbol w+\frac{1}{1-2\nu}\nabla(\nabla\cdot\boldsymbol w)
=-2b\boldsymbol e_y\,\delta^{(2)}(\boldsymbol r).
$$

### 计算单值修正

在通常的静力平衡方程中，位移算符前的系数为 $\mu$，因此上式对应集中于 $z$ 轴、沿 $+y$ 方向的体力密度 $2\mu b\boldsymbol e_y\delta^{(2)}(\boldsymbol r)$。由 $E=2\mu(1+\nu)$，其系数也可写为 $Eb/(1+\nu)$。英文材料所列体力系数少了因子 $2$，而该材料下一行的格林张量积分使用的是正确系数。

对三维无限介质的点力格林张量沿 $z$ 轴积分。令 $R=\sqrt{r^2+z'^2}$，利用被积函数对 $z'$ 的偶对称性，得到

$$
\boldsymbol w=
\frac{b}{4\pi(1-\nu)}
\int_0^\infty
\left[
\frac{(3-4\nu)\boldsymbol e_y}{R}
+\frac{\boldsymbol r\,y}{R^3}
\right]\mathrm dz'.
$$

第一项含有与观察点无关的发散平移。用有限上限 $Z$ 计算并减去这一平移，有

$$
\begin{aligned}
\int_0^Z\frac{\mathrm dz'}{\sqrt{r^2+z'^2}}
&=\operatorname{arsinh}\frac Zr
=\ln\frac{2Z}{r_0}-\ln\frac r{r_0}+o(1),\\
\int_0^\infty\frac{\mathrm dz'}{(r^2+z'^2)^{3/2}}
&=\left[\frac{z'}{r^2\sqrt{r^2+z'^2}}\right]_0^\infty
=\frac1{r^2}.
\end{aligned}
$$

将 $\boldsymbol w$ 与 $\boldsymbol u^{(0)}$ 相加，并用 $y^2/r^2=1-x^2/r^2$ 吸收一个常量平移，得

$$
\begin{aligned}
u_x&=\frac{b}{2\pi}\left(\varphi+\frac{xy}{2(1-\nu)r^2}\right),\\
u_y&=-\frac{b}{2\pi}
\left(\frac{1-2\nu}{2(1-\nu)}\ln\frac r{r_0}
+\frac{x^2}{2(1-\nu)r^2}\right),\\
u_z&=0.
\end{aligned}
$$

这里的 $\varphi$ 要沿所选分支连续取值。单独使用主值 $\arctan(y/x)$ 会丢失象限信息和绕芯一周的位移增量。

### 应变和应力

用 $\varepsilon_{ij}=(\partial_i u_j+\partial_j u_i)/2$ 求应变，再用 $\sigma_{ij}=2\mu\varepsilon_{ij}+\lambda\varepsilon_{kk}\delta_{ij}$ 求应力，其中 $\lambda=2\mu\nu/(1-2\nu)$。例如，位移的散度和剪切应变为

$$
\begin{aligned}
\varepsilon_{kk}
&=-\frac{b(1-2\nu)}{2\pi(1-\nu)}\frac{y}{r^2},\\
2\varepsilon_{xy}
&=\frac{b}{2\pi(1-\nu)}\frac{x(x^2-y^2)}{r^4}.
\end{aligned}
$$

对两个正应变作同样的微分并代入本构关系，令 $B=\mu/[2\pi(1-\nu)]$，得到

$$
\begin{aligned}
\sigma_{xx}&=-bB\,\frac{y(3x^2+y^2)}{r^4},&
\sigma_{yy}&=bB\,\frac{y(x^2-y^2)}{r^4},\\
\sigma_{xy}&=bB\,\frac{x(x^2-y^2)}{r^4},&
\sigma_{zz}&=\nu(\sigma_{xx}+\sigma_{yy})
=-2\nu bB\,\frac{y}{r^2},\\
\sigma_{xz}&=0,&\sigma_{yz}&=0.
\end{aligned}
$$

其中 $\varepsilon_{zz}=0$，轴向应力来自平面应变条件。用 $\boldsymbol e_r=(\cos\varphi,\sin\varphi,0)$ 和 $\boldsymbol e_\varphi=(-\sin\varphi,\cos\varphi,0)$ 投影，平面内应力分量为

$$
\sigma_{rr}=\sigma_{\varphi\varphi}=-\frac{bB}{r}\sin\varphi,
\qquad
\sigma_{r\varphi}=\frac{bB}{r}\cos\varphi.
$$

这些应力按 $1/r$ 衰减，连续弹性解适用于位错芯外。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the z-axis be along the dislocation line, and the Burgers vector be $b_{x} = b$ , $b_{y} = b_{z} = 0$ . It is evident from the symmetry of the problem that the displacement vector lies in the xy-plane and is independent of z, so that the problem is a two-dimensional one. In the rest of this solution all vectors and vector operations are two-dimensional in the xy-plane.

We shall seek a solution of the equation

$$
\triangle \mathbf {u} + \frac {1}{1 - 2 \sigma} \operatorname{grad} \operatorname{div} \mathbf {u} = - b \mathbf {j} \delta (\mathbf {r})
$$

(see Problem 1; j is a unit vector along the y-axis) in the form $\mathbf{u} = \mathbf{u}^{(0)} + \mathbf{w}$ , where $\mathbf{u}^{(0)}$ is a vector with components $u^{(0)}_{x} = b\phi/2\pi$ , $u^{(0)}_{y} = (b/2\pi)\log r$ ; these are the imaginary and real parts of $(b/2\pi)\log(x+iy)$ , r and $\phi$ being polar co-ordinates in the xy-plane. This vector satisfies the condition (27.1). The problem therefore reduces to finding the single-valued function w. Since, as is easily verified, div $\mathbf{u}^{(0)} = 0$ , $\triangle\mathbf{u}^{(0)} = bj\delta(\mathbf{r})$ , it follows that w satisfies the equation

$$
\triangle \mathbf {w} + \frac {1}{1 - 2 \sigma} \operatorname{grad} \operatorname{div} \mathbf {w} = - 2 b \mathbf {j} \delta (\mathbf {r}).
$$

This is the equation of equilibrium under forces concentrated along the $z$ -axis with volume density $Ebj\delta(\mathbf{r})/2(1+\sigma)$ ; cf. §8, Problem, equation (1). By means of the GREEN's tensor found in that problem for an infinite medium, the calculation of $\mathbf{w}$ is reduced to that of the integral

$$
\mathbf {w} = \frac {b}{8 \pi (1 - \sigma)}. 2 \int_ {\mathbf {0}} ^ {\infty} \left[ \frac {(3 - 4 \sigma) \mathbf {j}}{R} + \frac {\mathbf {r y}}{R ^ {3}} \right] d z ^ {\prime},
$$

$$
R = \sqrt {(r ^ {2} + z ^ {\prime 2})}.
$$

The result is

$$
u _ {x} = \frac {b}{2 \pi} \left\{\tan^ {- 1} \frac {y}{x} + \frac {1}{2 (1 - \sigma)} \frac {x y}{x ^ {2} + y ^ {2}} \right\},
$$

$$
u _ {y} = - \frac {b}{2 \pi} \left\{\frac {1 - 2 \sigma}{2 (1 - \sigma)} \log \sqrt {\left(x ^ {2} + y ^ {2}\right)} + \frac {1}{2 (1 - \sigma)} \frac {x ^ {2}}{x ^ {2} + y ^ {2}} \right\}.
$$

The stress tensor calculated from this has Cartesian components

$$
\sigma_ {x x} = - b D \frac {y (3 x ^ {2} + y ^ {2})}{(x ^ {2} + y ^ {2}) ^ {2}},
$$

$$
\sigma_ {y y} = b D \frac {y (x ^ {2} - y ^ {2})}{(x ^ {2} + y ^ {2}) ^ {2}},
$$

$$
\sigma_ {x y} = b D \frac {x (x ^ {2} - y ^ {2})}{(x ^ {2} + y ^ {2}) ^ {2}},
$$

and polar components

$$
\begin{array}{c} \sigma_ {r r} = \sigma_ {\phi \phi} = - (b D / r) \sin \phi , \\ \sigma_ {r \phi} = (b D / r) \cos \phi , \end{array}
$$

where $D \equiv \mu / 2\pi (1 - \sigma)$ .

---
