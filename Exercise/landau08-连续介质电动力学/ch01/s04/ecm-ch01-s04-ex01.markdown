## 题面

> [中文第 8 卷 · §4 · 第 1 题 · 原书 PDF 第 49 页 · TeX](../../../../ConvertedLatex%28CN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex) / [英文第 8 卷 · §4 · 第 1 题 · 原书 PDF 第 39 页 · TeX](../../../../ConvertedLatex%28EN%29/08Electrodynamics%20of%20Continuous%20Media/chapters/ch01-ex-s04-problems.tex)

一个半径为 $a$ 的薄导电圆盘带有总电荷 $e$。用柱坐标表示它在空间中产生的电场，并求圆盘上的电荷分布。图 10 给出了盘缘附近的局部坐标，取 $z=\rho\sin\theta$、$r=a-\rho\cos\theta$，其中 $\rho\ll a$。采用高斯静电单位制，取无穷远电势为零。

## 解答

### 解题思路

圆盘可视为扁椭球的极限，用以圆盘为退化内层的共焦扁球面作等势面，拉普拉斯方程就化为常微分方程。求出电势后，对柱坐标求导得到场，再取上下表面的外法向极限得到两面的电荷密度。

### 共焦坐标中的电势和电场

记 $r=\sqrt{x^2+y^2}$。用参数 $t\ge0$ 标记共焦扁球面，

$$
\frac{r^2}{a^2+t}+\frac{z^2}{t}=1.
$$

令 $u=\sqrt t$、$v=z/u$，则 $z=uv$、$r^2=(a^2+u^2)(1-v^2)$，其中 $-1\le v\le1$。盘外有 $u>0$，圆盘本身是 $u=0$ 的极限。用这两个关系求坐标的尺度因子，得

$$
h_u^2=\frac{u^2+a^2v^2}{a^2+u^2},\qquad
h_v^2=\frac{u^2+a^2v^2}{1-v^2},\qquad
h_\varphi=r.
$$

故只依赖 $u$ 的电势满足

$$
\nabla^2\phi=
\frac{1}{u^2+a^2v^2}\frac{\mathrm d}{\mathrm du}
\left((a^2+u^2)\frac{\mathrm d\phi}{\mathrm du}\right)=0.
$$

在远处 $u\simeq\sqrt{r^2+z^2}$，利用 $\phi\simeq e/u$ 定出积分常数。所求电势在整个圆盘上为常数，因而满足导体的边界条件。结果为

$$
\boxed{\displaystyle
\phi(r,z)=\frac{e}{a}\arctan\frac{a}{u},\qquad
u=\sqrt{\frac{r^2+z^2-a^2+
\sqrt{(r^2+z^2-a^2)^2+4a^2z^2}}{2}}.
}
$$

在盘面上按 $u\to0$ 取值，$\phi=e\pi/(2a)$。对坐标关系求导，得到

$$
\frac{\partial u}{\partial r}=\frac{ru}{u^2+a^2v^2},
\qquad
\frac{\partial u}{\partial z}=\frac{(a^2+u^2)v}{u^2+a^2v^2}.
$$

由于 $\mathrm d\phi/\mathrm du=-e/(a^2+u^2)$，盘外电场的柱坐标分量为

$$
\boxed{\displaystyle
E_r=\frac{eru}{(a^2+u^2)(u^2+a^2v^2)},\qquad
E_z=\frac{ev}{u^2+a^2v^2},\qquad E_\varphi=0.
}
$$

### 圆盘两面的电荷及边缘场

对固定的 $r<a$ 趋近盘面，有 $u\to0$、$v\to\pm\sqrt{1-r^2/a^2}$，正负号分别对应上、下两侧。两面的外法向相反，故它们的面电荷密度相同，

$$
\boxed{\displaystyle
\sigma_{\mathrm{上}}(r)=\sigma_{\mathrm{下}}(r)
=\frac{e}{4\pi a^2\sqrt{1-r^2/a^2}},\qquad 0\le r<a.
}
$$

这个密度按单面计。每一面积元上的两面合计密度为其两倍。将上式按 $2\pi r\,\mathrm dr$ 积分，每一面的电荷均为 $e/2$。

在盘缘附近使用图 10 的坐标，取 $0\le\theta\le2\pi$，使圆盘上下两面分别对应 $\theta=0$、$2\pi$。有

$$
r^2+z^2-a^2=-2a\rho\cos\theta+O(\rho^2),
\qquad
u^2=a\rho(1-\cos\theta)+O(\rho^2).
$$

把 $\arctan(a/u)$ 展开为 $\pi/2-u/a+O((u/a)^3)$，在固定角度下得到边缘首项

$$
\phi\simeq
\frac{e}{a}\left(\frac{\pi}{2}
-\sqrt{\frac{2\rho}{a}}\sin\frac{\theta}{2}\right).
$$

因此电场的首项随 $\rho^{-1/2}$ 增长，与外部场角域开角为 $2\pi$ 的薄导体边缘解一致。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. The charge distribution is obtained by taking the limit of formula (4.16) as $c \to 0$ , $z \to 0$ , with $z / c = \sqrt{(1 - r^2 / a^2)}$ (where $r^2 = x^2 + y^2$ ), in accordance with (4.3). This gives

$$
\sigma = \frac {e}{4 \pi a ^ {2}} \left(1 - \frac {r ^ {2}}{a ^ {2}}\right) ^ {- \frac {1}{2}}
$$

The field potential is given in all space by formula (4.19), where we put $c = 0$ and express $\xi$ in terms of $r$ and $z$ by means of equation (4.1) with $c = 0$ , $u = \xi$ , $a = b$ :

$$
\phi = \frac {e}{a} \tan^ {- 1} \left[ \frac {2 a ^ {2}}{r ^ {2} + z ^ {2} - a ^ {2} + \sqrt {[ (r ^ {2} + z ^ {2} - a ^ {2}) ^ {2} + 4 a ^ {2} z ^ {2} ]}} \right] ^ {\frac {1}{2}}.
$$

Near the edge of the disc, we replace $r$ and $z$ by coordinates $\rho$ and $\theta$ such that $z = \rho \sin \theta$ , $r = a - \rho \cos \theta$ (Fig. 10, p. 26; $\rho \ll a$ ), obtaining

$$
\phi \cong \frac {e}{a} \biggl (\frac {1}{2} \pi - \sqrt {\frac {2 \rho}{a}} \sin \frac {1}{2} \theta \biggr),
$$

in agreement with the general result derived in §3, Problem 3.

<!-- Source PDF p. 40 -->

<!-- Source figure: PDF p. 40, v08_0001_0160, block 549, bbox [373, 75, 721, 277] -->
FIG. 10

---
