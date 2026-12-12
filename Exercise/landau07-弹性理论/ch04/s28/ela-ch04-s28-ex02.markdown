## 题面

> [中文第 7 卷 · §28 · 第 2 题 · 原书 PDF 第 149 页 · TeX](../../../../ConvertedLatex%28CN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex) / [英文第 7 卷 · §28 · 第 2 题 · 原书 PDF 第 144 页 · TeX](../../../../ConvertedLatex%28EN%29/07Theory%20of%20Elasticity/chapters/ch04-ex-s28-problems.tex)

一条直线螺型位错平行于各向同性介质的平面自由表面。求作用在位错上的力。取位错线平行于 $z$ 轴，定向矢量 $\boldsymbol\tau$ 取 $z$ 轴负方向。

## 解答

### 解题思路

自由表面要求法向面力为零。将一条镜像螺型位错放在表面另一侧，由表面条件确定它的伯格斯矢量，再用两条螺型位错的相互作用力求真实位错所受的力。

### 镜像位错与自由表面条件

取表面为 $x=0$，介质占据 $x>0$，真实位错位于 $(x_0,0)$，$x_0>0$。记真实位错的伯格斯矢量为 $b\boldsymbol e_z$。在 $(x_a,0)$ 处、伯格斯矢量为 $b_a\boldsymbol e_z$ 的螺型位错有局部位移 $u_z=b_a\arg((x-x_a)+iy)/(2\pi)$。因此

$$
\sigma_{xz}=-\frac{\mu b_a}{2\pi}\frac{y}{(x-x_a)^2+y^2},
\qquad
\sigma_{yz}=\frac{\mu b_a}{2\pi}\frac{x-x_a}{(x-x_a)^2+y^2}.
$$

在 $(-x_0,0)$ 放置镜像位错。真实位错和镜像位错到表面上任一点的横向距离相同，所以取镜像伯格斯矢量为 $-b\boldsymbol e_z$ 即可使 $\sigma_{xz}(0,y)=0$。这一位移场仅有 $z$ 分量，且与 $z$ 无关，因而 $\sigma_{xx}=\sigma_{xy}=0$。表面法向为 $-\boldsymbol e_x$，面力的三个分量至此全部为零。$\sigma_{yz}$ 即使在表面非零，也不进入这个法向上的面力。

中英文材料的两项剪应力整体相差一个负号。上式由 $u_z=b_a\arg((x-x_a)+iy)/(2\pi)$ 直接微分得到，与本文采用的伯格斯矢量符号一致。反向定义伯格斯矢量时，位移应力和受力公式的符号约定也须相应调整。

### 位错所受的表面吸引力

真实位错位置上的外应力取镜像场，得到 $\sigma_{yz}^{\mathrm{im}}=-\mu b/(4\pi x_0)$ 和 $\sigma_{xz}^{\mathrm{im}}=0$。用 $\boldsymbol f=(-\boldsymbol e_z)\times(\boldsymbol\sigma^{\mathrm{im}}\cdot b\boldsymbol e_z)$，得单位长度力

$$
\boxed{
\boldsymbol f=-\frac{\mu b^2}{4\pi x_0}\,\boldsymbol e_x.
}
$$

因此位错被拉向自由表面。这个结果也等于与一条相距 $2x_0$、伯格斯矢量反向的螺型位错之间的吸引力。

## 原始解答

> 英文版原解，按扫描识别文本保留。 公式和符号可对照上方原页链接核查。

SOLUTION. Let the yz-plane be the surface of the body, and let the dislocation be parallel to the z-axis with co-ordinates $x = x_{0}, y = 0$ .

The stress field which leaves the surface of the medium a free surface is described by the sum of the fields of the dislocation and its image in the yz-plane, considered to lie in an infinite medium:

$$
\sigma_ {x z} = \frac {\mu b}{2 \pi} \biggl [ \frac {y}{(x - x _ {0}) ^ {2} + y ^ {2}} - \frac {y}{(x + x _ {0}) ^ {2} + y ^ {2}} \biggr ],
$$

$$
\sigma_ {y z} = - \frac {\mu b}{2 \pi} \left[ \frac {x - x _ {0}}{(x - x _ {0}) ^ {2} + y ^ {2}} - \frac {x + x _ {0}}{(x + x _ {0}) ^ {2} + y ^ {2}} \right].
$$

Such a field exerts a force on the dislocation considered which is equal to the attraction exerted by its image, i.e. the dislocation is attracted to the surface of the medium by a force $f = \mu b^{2}/4\pi x_{0}$ .

---
